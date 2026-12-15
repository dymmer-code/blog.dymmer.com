id: motor-checkout-idempotente-dominios
title: Compras de dominios sin cobros fantasma: cómo diseñamos un motor de checkout idempotente frente a fallos de registradores
subtitle: Reservas de saldo con bloqueo en PostgreSQL, ejecución durable en Oban y reconciliación de llamadas inciertas para que nunca pagues dos veces ni pierdas un dominio.
date: 2026-12-15
author: manuel
category: Domains & DNS
tags: Domains, Checkout, Idempotency, Elixir, Oban, PostgreSQL, Payments, Architecture
language: es
alternate: idempotent-domain-checkout-engine
summary: Cómo funciona por dentro el motor de checkout de Dymmer para compras, renovaciones, restauraciones y transferencias de dominios: reservas de fondos antes de llamar al registrador, verificación de llamadas inciertas sin reintentos a ciegas y pagos seguros con saldo, PayPal o Stripe.

Comprar, renovar o transferir un dominio parece una operación instantánea desde el navegador: haces clic en confirmar, pagas y en dos segundos aparece en tu panel. Pero debajo de ese botón hay un problema clásico de sistemas distribuidos.

Cada operación de dominio coordina **tres sistemas independientes** que no comparten ninguna transacción entre sí:

1. **La pasarela de pago o tu saldo** (saldo en cuenta, PayPal o Stripe).
2. **La base de datos de Dymmer** (pedidos, facturas, dominio y estado del carrito).
3. **Un registrador externo** (Netim, ResellBiz, etc.), que a su vez negocia con el registro del TLD por EPP.

Ahora imagina el escenario incómodo pero inevitable en Internet: envías una solicitud de registro o renovación al registrador y, tres segundos después, **la conexión se corta por timeout** o el servidor se reinicia antes de recibir la respuesta.

¿Llegó a crearse el dominio en el registrador o la petición murió por el camino?

Si un sistema responde con un **reintento a ciegas**, puede acabar renovando un dominio dos veces o generando un doble cobro. Y si simplemente da la operación por fallida y devuelve el dinero sin comprobar qué ocurrió, el dominio puede quedar registrado fuera de sincronización con tu cuenta.

En **Dymmer** construimos nuestro motor de checkout alrededor de una regla innegociable:

> **Una llamada externa con resultado incierto exige reconciliación, nunca un reintento a ciegas.**

A continuación te contamos cómo está diseñado por dentro este motor en Elixir, PostgreSQL y Oban, y qué garantías concretas ofrece tanto si pagas con saldo como con Stripe o PayPal.

---

## 1. El ciclo de vida de una operación durable

En lugar de ejecutar la llamada al registrador dentro de una petición HTTP frágil que muere si cierras la pestaña o hay un microcorte, toda compra, renovación, restauración y transferencia en Dymmer pasa por el mismo motor durable (`Dymmer.Carts.Checkout`) respaldado por colas de **Oban**.

Además, el sistema impone una restricción sencilla pero decisiva: **solo puede existir una orden abierta por dominio y acción**. Si recargas la página, haces doble clic o intentas lanzar una segunda renovación mientras la primera sigue en curso, la interfaz te muestra el estado activo y bloquea el duplicado.

```mermaid
stateDiagram-v2
    [*] --> Encolada: Pago autorizado o saldo reservado
    Encolada --> LlamandoRegistrador: Worker de checkout toma el ítem
    LlamandoRegistrador --> Confirmada: Respuesta OK del registrador
    LlamandoRegistrador --> Rechazada: Rechazo definitivo del registrador
    LlamandoRegistrador --> Encolada: Rate limit local (espera creciente)
    LlamandoRegistrador --> Seguimiento: Registrador devuelve ID asíncrono
    LlamandoRegistrador --> Incierta: Timeout o corte de red

    Seguimiento --> Confirmada: Provider.track confirma éxito
    Seguimiento --> Rechazada: Provider.track confirma fallo

    Incierta --> Confirmada: Provider.verify prueba éxito
    Incierta --> Encolada: Provider.verify prueba que no ocurrió
    Incierta --> RevisionAdmin: Sin prueba tras 24h o 3 intentos

    Confirmada --> [*]: Captura fondos, registra dominio y factura
    Rechazada --> [*]: Libera reserva o autorización y avisa
    RevisionAdmin --> [*]
```

---

## 2. Reservas de saldo con bloqueo: nunca gastar dos veces lo mismo

Uno de los fallos más sutiles en sistemas con saldo en cuenta ocurre por concurrencia: tienes 20 € de saldo, lanzas dos compras simultáneas de 15 € y ambas comprueban el saldo en el mismo milisegundo antes de que ninguna haya descontado el importe.

En Dymmer separamos el **saldo contable** del **saldo disponible** mediante un mecanismo de **reservas idempotentes**:

1. **Bloqueo pesimista del perfil:** antes de reservar fondos, la transacción en PostgreSQL bloquea la fila del perfil con `SELECT ... FOR UPDATE`. Dos operaciones concurrentes no pueden pasar esta comprobación a la vez.
2. **Clave única por ítem (`cart:<id>`):** cada ítem del carrito solo puede tener una reserva. Si un proceso se reintenta antes de llegar al registrador, reutiliza su propia reserva y nunca retiene el importe dos veces.
3. **Saldo disponible real:** cualquier operación que intente gastar saldo comprueba siempre `saldo_contable - reservas_activas`. El saldo contable real **no se toca** hasta que el registrador confirma el resultado.
4. **Captura atómica o liberación limpia:**
   * Si el registrador **confirma** la operación, la reserva se **captura** dentro de la misma transacción SQL que guarda el dominio y genera la factura.
   * Si el registrador **rechaza** definitivamente la petición, la reserva se **libera** al instante y el dinero vuelve a estar disponible.
   * Si el resultado es **incierto**, la reserva permanece **retenida** hasta que la reconciliación pruebe qué pasó.

### ¿Y cuando pagas directamente con PayPal o Stripe?
El mismo motor de checkout gestiona los pagos directos con pasarela usando **autorizaciones de fondos** (*holds*): el importe queda autorizado al iniciar la orden, pero solo se consolida si la operación tiene éxito. Y como medida adicional de seguridad, en las transferencias el código **Auth Code** se elimina en cuanto el ítem termina su ciclo de vida.

---

## 3. Distinguir cuatro resultados distintos del registrador

El error habitual al hablar con APIs externas es tratar cualquier error como un booleano (`ok` vs `error`). En producción con registradores de dominios existen **cuatro escenarios completamente distintos**, y cada uno exige una reacción diferente:

| Escenario | Qué ocurrió realmente | Cómo reacciona Dymmer | Qué pasa con el dinero |
| --- | --- | --- | --- |
| **Rate limit / Throttling local** | La petición **nunca llegó a salir** hacia el registrador | El job se pospone (*snooze*) con espera creciente; no se marca como fallido | Reserva intacta hasta ejecutar |
| **Rechazo definitivo** | El registrador respondió con un fallo claro (ej. dominio ya ocupado o error de validación) | Se cierra el ítem sin reconciliación y se avisa al cliente | Reserva liberada / autorización anulada de inmediato |
| **Operación asíncrona abierta** | El registrador aceptó la petición y devolvió un ID de operación pendiente (habitual en Netim) | El ítem pasa a fase `provider_tracking` y se consulta `Provider.track` periódicamente | Reserva retenida hasta el veredicto final |
| **Llamada incierta** | Timeout, corte TCP o reinicio justo después de enviar la llamada | **Nunca se reenvía a ciegas.** Entra en reconciliación con `Provider.verify` | Reserva retenida hasta obtener prueba |

Además, el motor protege a los registradores frente a avalanchas limitando cuántas operaciones simultáneas puede tener un mismo cliente esperando en un mismo proveedor, y respeta los proveedores en modo solo observación sin operar nunca sobre ellos por accidente.

---

## 4. Reconciliación automática de llamadas inciertas (`CartUncertainWorker`)

Cuando una llamada queda sin respuesta, el motor ya dejó registrado en base de datos el instante exacto en que se inició la petición antes de salir a la red.

Cada **2 minutos**, un worker dedicado de Oban (`CartUncertainWorker`) revisa las operaciones inciertas y las que están en seguimiento asíncrono aplicando una espera progresiva:

1. **Pregunta al registrador (`Provider.verify`):** comprueba directamente en Netim o ResellBiz si el dominio fue creado o si la fecha de caducidad cambió respecto a la renovación solicitada.
2. **Solo actúa con pruebas:**
   * **Prueba de que se realizó:** consolida el dominio o la nueva fecha de caducidad con los datos reales devueltos por el registrador y captura la reserva.
   * **Prueba de que NO ocurrió:** devuelve el ítem de forma segura a la cola para intentarlo de nuevo.
   * **Sigue pendiente o desconocido:** espera al siguiente ciclo con un intervalo mayor.
3. **Red de seguridad humana:** si una operación incierta supera las **24 horas** sin resolución o el registrador devuelve tres respuestas inconcluyentes seguidas, Dymmer notifica automáticamente a los administradores (`CartUncertain`) y la expone en un panel dedicado de reconciliación para resolverla con total trazabilidad.

---

## 5. Qué significa todo esto para ti como usuario

Toda esta maquinaria interna existe para que, desde fuera, comprar o renovar un dominio sea aburrido y predecible:

* **Sin cobros fantasma:** nunca pierdes saldo ni pagas un dominio que el registrador rechazó.
* **Sin renovaciones duplicadas:** ni un doble clic ni un corte de red a mitad de una llamada EPP renovarán tu dominio dos veces por error.
* **Transparencia en cada paso:** sabes en todo momento si una operación está en curso, recibes correo al completarse y te avisamos explícitamente si el registrador no pudo llevarla a cabo.
* **Higiene de credenciales:** los códigos de autorización de transferencias (*Auth Code*) no se conservan una vez concluido el trámite.

Si estás pensando en mover tus dominios a una plataforma diseñada para no fallar cuando las APIs externas lo hacen, puedes empezar revisando nuestra [guía para transferir un dominio sin cortes de web ni correo](/es/posts/transferir-un-dominio-sin-cortes/).

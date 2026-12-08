id: transferir-un-dominio-sin-cortes
title: Transferir un dominio sin caídas de web ni correo: Auth Code, TLDs especiales y preparación DNS
subtitle: Cómo mover tu dominio a otro registrador paso a paso sin interrumpir ningún servicio, qué exige cada extensión y qué comprobar antes y después del traspaso.
date: 2026-12-08
author: manuel
category: Domains & DNS
tags: Domains, DNS, Transfer, Auth Code, EPP, Email, Dymmer
language: es
alternate: transfer-a-domain-without-downtime
summary: Guía práctica para transferir un dominio sin perder tráfico web ni correos: desbloqueo, código Auth/EPP (incluidos .es y .se), preparación previa de la zona DNS, separación de titular y facturación, y comprobaciones finales con dig.

Cambiar un dominio de registrador suele generar el mismo temor en cualquier equipo: *«¿Se va a caer la web durante días? ¿Vamos a perder correos de clientes mientras dura el trámite?»*.

La respuesta corta es **no, si se prepara bien**. Una transferencia de dominio cambia únicamente **qué registrador gestiona administrativamente el nombre** (renovaciones, contactos y delegación); **no borra tu alojamiento web ni tu servidor de correo**, ni tiene por qué interrumpir la resolución DNS ni un solo segundo.

Las caídas durante una migración casi nunca ocurren por la transferencia en sí, sino por dos errores evitables: cambiar los servidores DNS sin haber replicado antes todos los registros (especialmente los de correo) o iniciar el traspaso con el dominio bloqueado o caducando en 48 horas.

En esta guía recorremos paso a paso cómo preparar y completar una transferencia limpia hacia **Dymmer**, incluyendo las particularidades de extensiones como `.es` o `.se` y las comprobaciones técnicas con `dig` para verificar que todo sigue en pie.

---

## 1. Qué ocurre realmente al transferir un dominio

Conviene separar dos operaciones que a menudo se confunden:

1. **Transferir el registrador:** trasladar la gestión contractual del dominio del registrador saliente al registrador entrante (por ejemplo, Dymmer). Durante este proceso, los **nameservers actuales se conservan**, por lo que la web y el correo siguen resolviendo con normalidad.
2. **Migrar la zona DNS:** cambiar los servidores de nombres (*nameservers*) para gestionar los registros (`A`, `AAAA`, `CNAME`, `MX`, `TXT`) en el nuevo proveedor. Esto puedes hacerlo **antes** o **después** de la transferencia, pero nunca a ciegas.

```mermaid
sequenceDiagram
    autonumber
    actor Titular as Titular del dominio
    participant Origen as Registrador saliente
    participant Dymmer as Dymmer (entrante)
    participant Registro as Registro del TLD (ICANN / Red.es)

    Titular->>Origen: Desbloquea dominio y pide Auth Code
    Origen-->>Titular: Entrega Auth Code (panel o email)
    Titular->>Dymmer: Inicia transferencia con Auth Code y contactos
    Dymmer->>Registro: Solicitud EPP de transferencia
    Registro->>Origen: Notifica petición de transferencia saliente
    Origen->>Titular: Envía email para aprobar o rechazar
    Titular->>Origen: Aprueba la transferencia
    Registro-->>Dymmer: Confirma traspaso completado
    Note over Titular,Dymmer: Los nameservers siguen activos: 0 segundos de corte
```

---

## 2. Checklist previo antes de iniciar la transferencia

Antes de pulsar *Transferir*, dedica diez minutos a comprobar estos cinco puntos en tu registrador actual. Evitarán rechazos automáticos y esperas innecesarias:

### 1. Desactiva el bloqueo de transferencia
La mayoría de dominios genéricos (`.com`, `.net`, `.org`, `.dev`, etc.) tienen activo el estado `clientTransferProhibited` por seguridad. Entra en tu registrador actual y desactiva el **bloqueo de transferencia** (*Transfer Lock* o *Registrar Lock*).

Puedes verificar el estado público con `whois`:

```bash
whois tudominio.tld | grep -i "Domain Status"
```

Si sigue apareciendo `clientTransferProhibited`, la petición será rechazada automáticamente en cuanto llegue al registro.

### 2. Comprueba el periodo de bloqueo de 60 días (ICANN)
En los dominios gTLD regulados por ICANN, no es posible transferir un dominio si:
* Fue registrado hace menos de **60 días**.
* Ya fue transferido hace menos de **60 días**.
* En algunos registradores, si acabas de modificar datos clave del titular sin desactivar el bloqueo por cambio de propietario.

### 3. Revisa la fecha de caducidad con margen
No esperes a la última semana antes de que venza el dominio. Una transferencia puede tardar entre unas horas (si se aprueba manualmente) y **5 a 7 días naturales**. Inicia el trámite al menos **15 días antes de la caducidad** para no caer en periodos de gracia o redención.

### 4. Comprueba el correo del titular y la privacidad WHOIS
El registrador saliente enviará un correo de confirmación para aprobar (o acelerar) la transferencia. Asegúrate de que el email de contacto del titular esté activo y sea una dirección a la que tienes acceso real. Si usas un servicio de privacidad WHOIS que no reenvía correos administrativos, desactívalo temporalmente durante el traspaso.

### 5. Consigue el código de autorización (Auth Code / EPP)
El **Auth Code** (también llamado *Auth ID*, *EPP code* o *clave de transferencia*) es la contraseña criptográfica que demuestra que autorizas el movimiento.

Dos detalles importantes que ahorran muchos quebraderos de cabeza:
* **Todas las extensiones piden Auth Code hoy en día**, incluidos los dominios **`.es`** (Red.es incorporó el Auth Code obligatorio en 2024) y **`.se`**.
* **No todos los registradores muestran el código en pantalla.** Algunos permiten leerlo directamente en el panel, mientras que otros —por política de seguridad del proveedor o del registro— solo permiten solicitar que se **envíe por correo electrónico al titular**. En Dymmer, cuando un dominio está gestionado por un registrador con esta restricción, la ficha del dominio ofrece directamente la acción para pedirle al proveedor que lo envíe por email.

---

## 3. Particularidades según la extensión (TLD)

Aunque el flujo general es el mismo, cada registro aplica sus propias reglas sobre documentación adicional y fecha de caducidad:

| Extensión (TLD) | ¿Requiere Auth Code? | Datos adicionales del titular | Qué pasa con la fecha de caducidad |
| --- | --- | --- | --- |
| **gTLDs (`.com`, `.net`, `.org`, `.io`, `.dev`)** | Sí, obligatorio | Datos estándar ICANN (nombre, email, teléfono, dirección) | Suele sumar **+1 año** adicional (hasta el máximo de 10 años) |
| **`.es`, `.com.es`, `.org.es`** | Sí, obligatorio (desde 2024) | **Tipo y número de identificación** (NIF, NIE, CIF o pasaporte) | **Conserva** la fecha de caducidad actual (la transferencia no renueva) |
| **`.se`** | Sí, obligatorio | **Número de identificación** del titular o empresa | Depende del estado y reglas del registro; revisa el resumen antes de confirmar |
| **`.eu`** | Sí, obligatorio | Residencia o ciudadanía dentro de la UE / EEE | Suele renovar por un año adicional desde la transferencia |

*(Antes de confirmar el pago en Dymmer, la pantalla de selección de proveedor indica claramente el coste de transferencia y si la fecha de caducidad se mantiene intacta).*

---

## 4. Cómo evitar cualquier corte de web o correo (preparación DNS)

Aquí está la clave de una migración sin incidencias. Tienes dos estrategias limpias:

### Estrategia A: Mantener tus DNS actuales durante la transferencia (la más sencilla)
Si tu DNS actual funciona bien (por ejemplo, en Cloudflare o en otro proveedor que no vas a cerrar todavía), **no cambies los nameservers durante la transferencia**. El traspaso se completa en segundo plano y tus registros siguen respondiendo exactamente igual. Una vez completado el dominio en Dymmer, decides con calma si migras el DNS.

### Estrategia B: Migrar también la zona DNS a Dymmer (cero cortes)
Si tu registrador actual desactiva su DNS en cuanto el dominio sale de su cuenta, **prepara la nueva zona DNS antes de cambiar la delegación**:

1. **Exporta o inventaría todos los registros actuales** en tu proveedor de origen:
   * Web: `A`, `AAAA`, `CNAME` (`@`, `www` y subdominios).
   * Correo: `MX`, `TXT` de **SPF**, claves **DKIM** (`*._domainkey`), política **DMARC** (`_dmarc`) y registros de verificación (`google-site-verification`, etc.).
2. **Baja el TTL a `300` segundos** (5 minutos) en el proveedor antiguo con 24–48 horas de antelación si vas a cambiar direcciones IP durante el proceso, así las cachés expirarán rápido.
3. **Crea la zona en Dymmer y carga los registros** antes de cambiar los nameservers. En el formulario de **Nueva zona** de Dymmer verás los nameservers exactos que tendrás que asignar al dominio.
4. **Verifica que la nueva zona responde exactamente lo mismo** consultando directamente a uno de los nameservers de Dymmer antes de tocar la delegación:

```bash
# Compara lo que responde tu DNS actual frente al nameserver de Dymmer
dig +short A tudominio.tld
dig +short MX tudominio.tld
dig +short TXT tudominio.tld

# Consulta directa al nameserver nuevo antes de delegar
dig @ns1.dymmer.com +short A tudominio.tld
dig @ns1.dymmer.com +short MX tudominio.tld
dig @ns1.dymmer.com +short TXT _dmarc.tudominio.tld
```

Solo cuando las respuestas coincidan al 100%, actualiza los nameservers en el dominio. Durante el periodo de propagación, tanto los servidores antiguos como los nuevos devolverán los mismos registros: **cero minutos de caída**.

Si después quieres afinar tu configuración DNS o conectar tu alojamiento desde cero, puedes consultar nuestra guía [He comprado un dominio, ¿y ahora qué?](/es/posts/he-comprado-un-dominio-y-ahora-que/).

---

## 5. Paso a paso de la transferencia en Dymmer

Con el dominio desbloqueado y el Auth Code a mano, el asistente de **Dominios → Transferir dominio** en Dymmer te guía en cinco pasos claros:

1. **Buscar:** introduce el nombre completo de tu dominio (por ejemplo, `miempresa.es` o `miempresa.com`).
2. **Seleccionar proveedor:** Dymmer muestra las opciones disponibles para esa extensión, el precio (o si la transferencia es gratuita) y cómo afecta a la fecha de caducidad.
3. **Contactos y Auth ID:**
   * Introduce el **Auth ID** facilitado por tu registrador actual.
   * Revisa los datos del **titular** (pre-rellenados desde tu perfil), incluyendo los campos obligatorios del TLD (como el NIF/CIF en `.es` o el identificador en `.se`).
   * **Titular frente a facturación:** en este mismo paso puedes elegir si los datos del titular se utilizan también como **datos de facturación**, o introducir unos datos fiscales distintos —muy útil cuando una agencia o un departamento técnico gestiona dominios para un cliente o una sociedad diferente.
4. **Pago:** si tu saldo en Dymmer cubre la operación se utiliza directamente; si no, puedes pagar al momento con **PayPal** o **Stripe**. Si la transferencia llegara a cancelarse o rechazarse, el importe se devuelve a tu cuenta.
5. **Confirmación:** revisa el resumen y confirma la solicitud. A partir de ese instante, permanece atento a tu bandeja de entrada para aprobar el correo del registrador saliente.

---

## 6. Comprobaciones finales cuando termine el traspaso

Cuando Dymmer te notifique que el dominio ya está activo en tu cuenta, ejecuta una comprobación rápida de dos minutos:

```bash
# 1. Confirmar nameservers delegados
dig +short NS tudominio.tld

# 2. Confirmar web (IPv4/IPv6) y correo (MX + SPF + DMARC)
dig +short A tudominio.tld
dig +short MX tudominio.tld
dig +short TXT tudominio.tld
dig +short TXT _dmarc.tudominio.tld
```

Y dos ajustes de higiene en la ficha del dominio en Dymmer:
* **Vuelve a activar el bloqueo de transferencia** para proteger el dominio frente a movimientos no autorizados.
* **Revisa la pestaña de Seguridad de Correo** si alojas o gestionas tu email con nosotros; si necesitas auditar tu entregabilidad tras un cambio de DNS, repasa nuestra guía sobre [SPF, DKIM y DMARC](/es/posts/como-evitar-que-el-correo-caiga-en-spam/).

Con una zona preparada de antemano y el Auth Code listo, transferir un dominio deja de ser una operación de riesgo y pasa a ser un trámite rutinario, limpio y completamente invisible para tus usuarios.

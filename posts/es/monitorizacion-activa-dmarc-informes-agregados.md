id: monitorizacion-activa-dmarc-informes-agregados
title: Monitorización activa de DMARC: qué hacer cuando los informes agregados dejan de llegar
subtitle: Por qué configurar una política DMARC estricta no es suficiente si tu recolector RUA se queda en silencio, y cómo auditar la telemetría de tu dominio en Dymmer.
date: 2026-12-01
author: manuel
category: Email & DNS
tags: Email, DMARC, Deliverability, DNS, RUA, Monitoring, Dymmer
language: es
alternate: active-dmarc-monitoring-when-reports-stop
summary: Descubre por qué los informes agregados DMARC (RUA) pueden dejar de llegar repentinamente, cómo funciona la nueva comprobación de recolector silencioso en Dymmer y qué pasos seguir para recuperar la visibilidad sobre la reputación de tu correo electrónico.

En nuestro artículo sobre [cómo evitar que el correo caiga en spam](/es/posts/como-evitar-que-el-correo-caiga-en-spam/), desglosamos la importancia vital de la tríada de autenticación: **SPF**, **DKIM** y **DMARC**. Para muchas organizaciones, el camino hacia la protección total concluye cuando consiguen fijar la política en `p=reject` y publican la directiva de reporte:

```text
v=DMARC1; p=reject; rua=mailto:dmarc-reports@tudominio.com; pct=100;
```

Con este registro, los servidores de correo de todo el mundo (Google, Microsoft, Yahoo, Apple, Comcast, etc.) rechazan cualquier mensaje que suplante tu identidad y envían diariamente resúmenes en formato XML comprimido (*gzip*) con la actividad observada.

Sin embargo, aquí surge el gran **punto ciego de DMARC**: **DMARC no es una configuración estática; es un sistema continuo de telemetría**.

¿Qué ocurre si, de repente, dejas de recibir esos informes? Si tu recolector pasa días o semanas en silencio, ¿significa que nadie está intentando suplantar tu dominio... o que tu sistema de recolección está roto y estás operando completamente a ciegas?

En esta guía analizamos las causas técnicas por las que un recolector DMARC deja de recibir datos, cómo auditar la cadena de recepción y cómo la nueva monitorización automática de **Dymmer** detecta y alerta sobre recolectores silenciosos antes de que una degradación de reputación afecte a tu negocio.

---

## 1. La anatomía del flujo de reportes RUA

Para comprender por qué los informes pueden detenerse, es necesario repasar cómo viajan los datos desde el receptor hasta tu panel de control:

```mermaid
sequenceDiagram
    autonumber
    actor Emisor as Servidor Remitente
    participant DNS as DNS del Remitente
    actor Receptor as Servidor Receptor (Google / Microsoft)
    participant Recolector as Recolector DMARC de Dymmer
    actor Admin as Administrador de Dymmer

    Emisor->>Receptor: Transacción SMTP (Envío de correo)
    Receptor->>DNS: Consulta TXT _dmarc.tudominio.com
    DNS-->>Receptor: v=DMARC1; p=reject; rua=mailto:dmarc@...
    Note over Receptor: Procesa validaciones SPF y DKIM.<br/>Almacena estadísticas en ventana de 24h.
    Receptor->>Recolector: Envío diario de email con XML adjunto (.gz)
    Recolector->>Recolector: Parser XML: extrae IPs, volumen y alineación
    Note over Recolector,Admin: Si pasan 3 días sin depósitos:<br/>¡Alerta automática de recolector silencioso!
    Recolector-->>Admin: Notificación en Dymmer: DMARC Collector Silent
```

1. **La ventana de agregación:** Los proveedores agrupan el tráfico recibido durante periodos de 24 horas (habitualmente de 00:00 UTC a 23:59 UTC).
2. **El empaquetado XML:** Generan un archivo XML con el esquema estándar del [RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489), que incluye cada IP emisora, el resultado de SPF, la validez de la firma DKIM y el veredicto final.
3. **El envío por correo:** Comprimen el archivo en `.gz` o `.zip` y lo envían como archivo adjunto en un correo electrónico dirigido a las direcciones especificadas en `rua=`.
4. **El procesamiento y depósito:** Tu recolector o procesador DMARC recibe el mensaje, descomprime el XML, parsea los registros y actualiza las métricas de alineación.

---

## 2. ¿Por qué se queda en silencio un recolector DMARC?

Si tu recolector no ha registrado ningún informe en los últimos días, las causas más habituales se dividen en tres categorías:

### A. Errores de verificación cruzada externa (External Domain Verification)
Si la dirección de reporte está en un dominio diferente al que envía el correo (por ejemplo, tu web es `acme-shop.com`, pero la dirección en `rua` es `mailto:reports@dymmer.com`), el [RFC 7489 (Sección 7.1)](https://datatracker.ietf.org/doc/html/rfc7489#section-7.1) exige un registro de autorización en el dominio receptor:

```text
acme-shop.com._report._dmarc.dymmer.com. IN TXT "v=DMARC1;"
```

Si ese registro no existe o se elimina por error, los servidores de Google y Microsoft **descartarán el informe de forma silenciosa** para evitar ataques de denegación de servicio (*mailbombing*) contra terceros.

### B. Fallos en la recepción y filtros antispam del buzón
Los correos que transportan los reportes RUA contienen archivos binarios adjuntos (`.xml.gz`). Si tu servidor de correo entrante o tu software antispam (SpamAssassin, Rspamd):
* Rechaza correos con adjuntos comprimidos por política de seguridad.
* Sufre problemas de cuota en el buzón de destino.
* Bloquea la conexión SMTP por políticas agresivas de *greylisting* con tiempos de reintento incompatibles.

El emisor (por ejemplo, los servidores automáticos de Yahoo o Google) intentará la entrega durante 48 horas y, si falla, abandonará el informe.

### C. Alteraciones sintácticas en el registro DNS
Un simple error al editar la zona DNS puede invalidar la directiva `rua`:
* Olvidar el prefijo `mailto:` en la dirección (`rua=dmarc@midominio.com` es inválido; debe ser `rua=mailto:dmarc@midominio.com`).
* Espacios o comillas tipográficas curvadas introducidas por copiar y pegar desde procesadores de texto.
* Superar el tamaño máximo de paquete UDP en consultas DNS sin soporte TCP/EDNS.

---

## 3. La comprobación automática de Dymmer: DMARC Collector Silent

Uno de los mayores peligros del correo empresarial es la falsa sensación de seguridad: creer que todo funciona correctamente simplemente porque no hay quejas de clientes, mientras los atacantes explotan debilidades invisibles.

Para resolver este problema, **Dymmer** incorpora un monitor de fondo dedicado (`DmarcCollectorWatchWorker`) que audita diariamente a las 08:00 UTC la actividad de todos los recolectores de correo configurados en la plataforma:

* **Ventana de tolerancia controlada:** Si un servidor de correo tiene configurada la recolección de DMARC y transcurren **3 días consecutivos** sin que se deposite ningún reporte XML válido (`dmarc_collector_silent_days`), Dymmer genera de inmediato una tarjeta de aviso prioritaria para los administradores.
* **Control anti-fatiga:** La tarjeta de notificación se mantiene visible mientras no sea leída, pero no se duplica innecesariamente. Si el silencio persiste al día siguiente, el sistema vuelve a advertir al equipo técnico.

```text
Aviso del sistema:
"El recolector DMARC para mail.tudominio.com no ha recibido ni procesado
ningún informe agregado durante los últimos 3 días. Comprueba la validez de
tu registro DNS _dmarc y el enrutamiento de correo hacia el buzón de reportes."
```

---

## 4. Checklist paso a paso para depurar un recolector silencioso

Si recibes una alerta de silencio o sospechas que tus informes DMARC no están llegando, sigue esta lista de verificación técnica:

### 1. Verifica la sintaxis del registro DMARC en DNS
Comprueba el registro publicado actualmente con `dig`:

```bash
dig _dmarc.tudominio.com TXT +short
```

Asegúrate de que:
* Comienza exactamente por `v=DMARC1;`.
* La directiva de reporte incluye el prefijo obligatorio: `rua=mailto:...`.
* Si tienes múltiples destinos, están separados por comas: `rua=mailto:d1@ejemplo.com,mailto:d2@ejemplo.com`.

### 2. Comprueba la resolución MX del dominio de reporte
Si tu dirección es `rua=mailto:dmarc@reports.tudominio.com`, verifica que el subdominio `reports.tudominio.com` tenga sus propios registros MX y resuelva a servidores activos:

```bash
dig reports.tudominio.com MX +short
```

### 3. Inspecciona los logs de entrega en el servidor receptor
Si administras tu propio servidor de correo (por ejemplo, con Postfix en FreeBSD o Linux), busca conexiones de los remitentes habituales de reportes (`google.com`, `yahoodns.net`, `protection.outlook.com`):

```bash
grep -i "dmarc" /var/log/maillog | grep -i "status=sent"
```

Si observas rebotes con códigos `550`, `552` (buzón lleno) o `554` (rechazo de políticas), ajusta los límites de tamaño de mensaje en tu configuración (`message_size_limit` en Postfix debe ser al menos de 10 MB para admitir informes voluminosos).

---

## 5. Conclusión: La observabilidad completa cierra el círculo

Tener una política DMARC estricta (`p=reject`) es la mejor defensa que existe contra el fraude por suplantación de identidad en Internet. Pero la autenticación sin observabilidad es vulnerable al cambio.

Con la monitorización activa de **Dymmer**, la infraestructura de tu dominio no solo está protegida frente a atacantes externos, sino también monitorizada ante fallos silenciosos de configuración. Cuando los números cambian o los informes se detienen, Dymmer te lo hace saber antes de que tus correos legítimos sufran las consecuencias.

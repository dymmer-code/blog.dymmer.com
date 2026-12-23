id: content-security-policy-y-fuentes-autoalojadas-woff2
title: Content-Security-Policy (CSP): qué es, de qué ataques te salva y por qué eliminamos Google Fonts con fuentes woff2 locales
subtitle: Cómo funciona la lista blanca de seguridad del navegador, cómo desplegarla sin romper tu web y el caso práctico de autoalojar Inter y JetBrains Mono en Dymmer.
date: 2026-12-23
author: manuel
category: Web & Security
tags: Security, CSP, Privacy, GDPR, Fonts, WOFF2, HTTP, Dymmer
language: es
alternate: content-security-policy-and-self-hosted-woff2-fonts
summary: Guía práctica sobre Content-Security-Policy (CSP): qué es, cómo te protege frente a XSS, exfiltración de datos y fugas de terceros, cómo se evalúa en el navegador y cómo en Dymmer endurecimos nuestra CSP y mejoramos la privacidad eliminando Google Fonts con fuentes variables woff2 locales.

Cuando abres una página web moderna, tu navegador no descarga solo un documento HTML: solicita hojas de estilo, tipografías, imágenes, scripts, conexiones WebSocket y a menudo recursos repartidos por media docena de dominios de terceros. Por defecto, el navegador confía en todo lo que aparece referenciado en el HTML.

El problema es obvio: si alguien consigue colar una etiqueta maliciosa en tu página —o si una dependencia externa se ve comprometida—, el navegador ejecutará ese código con los mismos privilegios que tu propia aplicación.

Para cortar de raíz esa confianza ciega nació **`Content-Security-Policy` (CSP)**. En este artículo explicamos qué es, por qué se creó, de qué amenazas reales te protege, cómo funciona por dentro y cómo aplicamos ese mismo principio en **Dymmer** al eliminar Google Fonts para servir **Inter** y **JetBrains Mono** en formato `woff2` desde nuestra propia infraestructura.

---

## 1. ¿Qué es Content-Security-Policy (CSP)?

**`Content-Security-Policy`** es una cabecera HTTP de respuesta que tu servidor envía junto al HTML para entregar al navegador una **lista blanca estricta** de qué recursos está permitido cargar y ejecutar, y desde qué orígenes exactos.

Dicho de otro modo: en lugar de intentar adivinar qué ataques bloquear (lista negra), declaras explícitamente qué es legítimo. **Todo lo que no figure en la política queda bloqueado automáticamente por el navegador**, antes siquiera de ejecutarse o salir a la red.

Un ejemplo minimalista en una respuesta HTTP tiene este aspecto:

```http
HTTP/2 200 OK
content-type: text/html; charset=utf-8
content-security-policy: default-src 'self'; font-src 'self' data:; img-src 'self' data:; object-src 'none'; frame-ancestors 'none';
```

---

## 2. Por qué se creó y de qué ataques nos salva

La Web nació con un modelo de seguridad basado en el *Same-Origin Policy* (SOP), que aísla unas pestañas de otras, pero **no impide que una página cargue y ejecute recursos de cualquier origen** si aparecen en su DOM. CSP cubre precisamente ese hueco y actúa como segunda línea de defensa (*defense in depth*) frente a cuatro grandes familias de ataques:

1. **XSS (*Cross-Site Scripting*):** si un fallo en tu aplicación permite a un atacante inyectar `<script src="https://atacante.example/robo.js"></script>` o código malicioso en la página de otro usuario, una CSP estricta impide que el navegador descargue o ejecute ese script.
2. **Exfiltración silenciosa de datos (*Magecart* / *web skimmers*):** incluso si un script indeseado llegara a correr en una página de pago o login, restringir `connect-src` y `form-action` impide que envíe credenciales, cookies o formularios a servidores externos no autorizados.
3. **Clickjacking y secuestro visual:** la directiva `frame-ancestors 'none'` (o `'self'`) impide que un sitio malicioso incruste tu panel de control dentro de un `iframe` invisible para engañar al usuario y hacerle pulsar botones sin saberlo.
4. **Fugas de privacidad y riesgos de terceros (*Supply Chain*):** cada dominio externo que abres en tu CSP representa un tercero al que el navegador enviará peticiones con la IP del visitante, su `User-Agent` y contexto de navegación —y cuyo compromiso impactaría directamente en tu sitio.

---

## 3. Cómo funciona CSP en el navegador

El cumplimiento de CSP no ocurre en tu servidor, sino en el **navegador del visitante** cada vez que procesa un recurso de la página:

```mermaid
sequenceDiagram
    autonumber
    actor Navegador as Navegador del usuario
    participant Servidor as Tu servidor web (Dymmer)
    participant Tercero as Dominio externo no autorizado

    Navegador->>Servidor: GET /dashboard
    Servidor-->>Navegador: 200 OK + cabecera Content-Security-Policy
    Note over Navegador: Registra la lista blanca de orígenes permitidos
    Navegador->>Servidor: GET /fonts/inter-latin.woff2 ('self')
    Servidor-->>Navegador: 200 OK (fuente permitida y aplicada)
    Note over Navegador: Encuentra un recurso hacia un origen fuera de la lista blanca
    Navegador--xTercero: Petición bloqueada por CSP antes de ejecutarse
    Note over Navegador: Registra la violación en consola o reporte CSP
```

### Directivas más importantes

| Directiva | Qué controla | Valor habitual recomendado |
| --- | --- | --- |
| **`default-src`** | Regla por defecto para cualquier recurso que no tenga directiva específica | `'self'` |
| **`script-src`** | De dónde puede descargarse y ejecutarse JavaScript | `'self'` (idealmente con *nonces* o hashes en lugar de `'unsafe-inline'`) |
| **`style-src`** | Orígenes permitidos para hojas de estilo CSS | `'self'` (y solo los orígenes estrictamente necesarios) |
| **`font-src`** | De dónde pueden cargarse archivos de tipografía (`woff2`, etc.) | `'self' data:` |
| **`img-src`** | Orígenes válidos para imágenes y favicons | `'self' blob: data:` |
| **`connect-src`** | Destinos permitidos para `fetch`, `XMLHttpRequest` y WebSockets (`wss://`) | `'self'` y tus endpoints propios |
| **`frame-src`** | Qué dominios puedes incrustar en un `<iframe>` dentro de tu web | `'self'` (o `'none'` si no incrustas nada externo) |
| **`frame-ancestors`** | Qué sitios externos pueden incrustar tu web en un `<iframe>` | `'none'` o `'self'` |

> **Consejo para desplegarla sin romper producción:** antes de activar `Content-Security-Policy` en modo bloqueo, publícala durante unos días como **`Content-Security-Policy-Report-Only`**. El navegador aplicará todas las reglas en modo auditoría y registrará en la consola (o en tu endpoint de reportes) cualquier recurso legítimo que habría bloqueado, permitiéndote ajustar la política sin afectar a ningún usuario.

---

## 4. El caso práctico en Dymmer: adiós a Google Fonts, hola fuentes `woff2` locales

Durante mucho tiempo, casi cualquier aplicación web incluía el clásico bloque de Google Fonts en su `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap"
/>
```

Ese enfoque tan común tenía **tres inconvenientes reales** que chocan con nuestra filosofía en Dymmer:

1. **Abre dos huecos innecesarios en la CSP:** te obliga a autorizar `https://fonts.googleapis.com` en `style-src` y `https://fonts.gstatic.com` en `font-src`.
2. **Privacidad y RGPD en Europa:** cada vez que un usuario carga una página, su navegador contacta directamente con servidores de Google exponiendo su dirección IP sin consentimiento previo —un punto que ya ha motivado sanciones y sentencias en tribunales europeos (como el conocido fallo de Múnich de 2022).
3. **El mito obsoleto de la caché compartida:** durante años se justificó usar CDNs externos diciendo que el usuario «ya tendría la fuente en caché de otra web». Hoy todos los navegadores modernos usan **caché particionada por sitio** (*cache partitioning*), de modo que cada dominio descarga su propia copia igualmente. Usar un CDN externo ya no ahorra la descarga, pero sí añade dos resoluciones DNS y dos negociaciones TLS extra.

### Qué hicimos en su lugar

Descargamos los subconjuntos variables en formato **`woff2`** (alta compresión nativa en todos los navegadores modernos) para nuestras dos tipografías —**Inter** y **JetBrains Mono**— divididos por rango Unicode (`latin` y `latin-ext`):

* `inter-latin.woff2` (~48 KB) e `inter-latin-ext.woff2` (~85 KB)
* `jetbrains-mono-latin.woff2` (~31 KB) y `jetbrains-mono-latin-ext.woff2` (~11 KB)

Gracias a la propiedad `unicode-range`, un navegador que muestra texto en español o inglés **solo descarga el archivo `latin`** (~48 KB para todo el rango de pesos `100` a `900` al ser una fuente variable) y lo sirve reutilizando la misma conexión HTTP/2 o HTTP/3 que ya tiene abierta con `dymmer.com`:

```css
@font-face {
  font-family: "Inter";
  font-style: normal;
  font-weight: 100 900;
  font-display: swap;
  src: url("/fonts/inter-latin.woff2") format("woff2");
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02BB-02BC, U+02C6, U+02DA,
    U+02DC, U+0304, U+0308, U+0329, U+2000-206F, U+20AC, U+2122, U+2191,
    U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}

@font-face {
  font-family: "JetBrains Mono";
  font-style: normal;
  font-weight: 100 800;
  font-display: swap;
  src: url("/fonts/jetbrains-mono-latin.woff2") format("woff2");
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02BB-02BC, U+02C6, U+02DA,
    U+02DC, U+0304, U+0308, U+0329, U+2000-206F, U+20AC, U+2122, U+2191,
    U+2193, U+2212, U+2215, U+FEFF, U+FFFD;
}
```

### El antes y el después en nuestra cabecera CSP

Al eliminar las etiquetas externas del layout, nuestra política CSP pasó de depender de dos dominios de Google a cerrarse completamente sobre nuestro propio origen para las tipografías:

```diff
- style-src 'self' 'unsafe-inline' https://hcaptcha.com https://*.hcaptcha.com https://fonts.googleapis.com;
- font-src 'self' data: https://fonts.gstatic.com;
+ style-src 'self' 'unsafe-inline' https://hcaptcha.com https://*.hcaptcha.com;
+ font-src 'self' data:;
```

El resultado: **cero peticiones externas de fuentes**, menos latencia inicial, cumplimiento limpio de privacidad y una política CSP más corta y más difícil de abusar.

---

## 5. Cómo comprobar la CSP de tu propia web en un minuto

Puedes auditar hoy mismo qué política está enviando tu servidor con un simple `curl`:

```bash
curl -sI https://tu-dominio.tld | grep -i content-security-policy
```

Si la salida está vacía, tu aplicación todavía no tiene CSP activa. Para empezar con seguridad:

1. Abre la pestaña **Network** de las DevTools de tu navegador y anota todos los dominios de terceros a los que tu página llama al cargar.
2. Pregúntate cuáles son realmente imprescindibles (¿puedes autoalojar tus fuentes `woff2`, iconos o librerías estáticas?).
3. Publica una primera política con `Content-Security-Policy-Report-Only`, navega por tus flujos críticos y revisa la consola del navegador para cazar bloqueos falsos.
4. Cuando la consola quede limpia, cambia la cabecera a `Content-Security-Policy` definitiva.

Endurecer la seguridad de una aplicación web casi nunca consiste en añadir más capas pesadas, sino en **quitar dependencias innecesarias**. Autoalojar tus tipografías `woff2` y cerrar tu CSP es una de esas mejoras de media hora que mejoran seguridad, privacidad y velocidad a la vez.

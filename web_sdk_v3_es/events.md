# Eventos

Eventos del navegador para los dos componentes embebibles. Cada evento abajo es un `CustomEvent` con `bubbles: true` y `composed: true`.

La página alojada no está en esta lista. No da a tu aplicación estos eventos. En ese producto el navegador sigue `redirectUrl`, documentado en [hosted-web.md](hosted-web.md).

Los eventos le cuentan a tu página qué ocurre en el navegador mientras el SDK se ejecuta. No entregan los resultados de la transacción. Tu servidor recibe la [notificación por webhook](integration-guide.md#notificacion-por-webhook) y obtiene los resultados con la API: [Obtener los resultados de la transacción](integration-guide.md#obtener-los-resultados-de-la-transaccion).

Un resumen de cada evento junto a los atributos y métodos está en la [referencia de API](api.md#eventos).

## Dónde escuchar

| Producto | Escuchar aquí | Eventos |
|----------|---------------|---------|
| `<become-kyc-sdk>` | El custom element, o `document` en la misma página | `become-kyc:ready`, `become-kyc:event`, `become-kyc:error`, `become-kyc:warning` |
| `<become-button>` | El elemento botón | `become:ready`, `become:result`, `become:ocr`, `become:userFinishedSdk`, `become:exitedSdk`, `become:errorSdk`, `become:stepLifecycleEvent`, `become:documentCaptured`, `become:livenessResult` |

```javascript
const sdk = document.querySelector('become-kyc-sdk');

sdk.addEventListener('become-kyc:event', (event) => {
  const { action, payload } = event.detail;
});
```

Ese listener aplica solo a una página que incluye `<become-kyc-sdk>`. No recibe nada de la URL de verificación alojada, incluyendo cuando esa URL se muestra en un iframe.

## Eventos de `<become-kyc-sdk>`

### Nombres de Eventos

| Nombre | Cuándo |
|------|-------|
| `become-kyc:ready` | SDK montado exitosamente |
| `become-kyc:event` | Eventos de lógica de negocio (ver acciones abajo) |
| `become-kyc:error` | Errores fatales o de token |
| `become-kyc:warning` | Warnings de inicialización no críticos |

---

### `become-kyc:ready`

Emitido después de que el SDK ha resuelto configuración y montado.

```typescript
{
  version: string;
  contractId: string;
  flow: 'onboarding' | 'reverification' | 'ocr';
}
```

---

### `become-kyc:event`

Emitido para eventos de lógica de negocio. El campo `action` identifica el tipo de evento.

#### Acciones

| Acción | Cuándo se emite |
|--------|-----------------|
| `stepLifecycleEvent` | Transición de ciclo de vida de paso |
| `documentCaptured` | Se capturó un lado del documento |
| `livenessResult` | Terminó un intento de validación de liveness |
| `stepChange` | Paso actual cambió |
| `result` | La API aceptó el envío de la verificación |
| `ocr` | La API de verificación aceptó la petición OCR (HTTP 200) |
| `atdpDeclined` | Usuario declinó términos de tratamiento de datos |
| `exitedSdk` | SDK salió/cerró |
| `userFinished` | La persona cerró la pantalla de resultado, tras `result` o tras un error final |

#### Payload de `stepLifecycleEvent`

```typescript
{
  action: 'stepLifecycleEvent';
  payload: {
    step: string;
    userId?: string;
    contractId: string;
    status: 'initiated' | 'completed' | 'retried' | 'error';
    timestamp?: string; // ISO 8601
  };
}
```

**Valores de status:**
- `initiated` — Paso iniciado (componente montado)
- `completed` — Paso finalizado exitosamente
- `retried` — Paso se está reintentando (usuario clicó retry)
- `error` — Paso falló con error no reintentable

**Pasos que emiten eventos de ciclo de vida:**
`intro`, `atdp`, `contactValidation`, `documentType`, `countrySelection`, `capture`, `liveness` (reintentado en error de liveness, retry de validación de selfie), `result` (reintentado en error 5xx, error en no reintentable).

#### Payload de `documentCaptured`

Se emite una vez por lado del documento, en el momento en que ese lado se captura. No espera a que termine el paso de captura. La captura automática y la manual lo emiten igual. Un documento de un solo lado o un pasaporte emite solo `front`. Capturar de nuevo tras un reintento lo emite otra vez.

```typescript
{
  action: 'documentCaptured';
  payload: {
    side: 'front' | 'back';
    userId?: string;
    contractId: string;
    timestamp: string; // ISO 8601
  };
}
```

#### Payload de `livenessResult`

Se emite en cada intento de liveness automático, con el resultado de la validación. `livenessType` indica el método de liveness de tu contrato; trátalo como informativo. Es independiente de `stepLifecycleEvent` para `liveness`, que solo informa que el paso empezó o terminó. La captura manual de selfie no lo emite.

```typescript
{
  action: 'livenessResult';
  payload: {
    status: 'success' | 'failed';
    livenessType: 'active' | 'active-redirect';
    userId?: string;
    contractId: string;
    timestamp: string; // ISO 8601
  };
}
```

#### Payload de `stepChange`

`stepId` está en `event.detail` directamente. Esta acción no tiene `payload`.

```typescript
{
  action: 'stepChange';
  stepId: string;
}
```

#### Payload de `result`

Se emite cuando la API acepta el envío de la verificación. `data` es la respuesta a ese envío. No es el resultado de la transacción: obtenlo con la API. Ver [Obtener los resultados de la transacción](integration-guide.md#obtener-los-resultados-de-la-transaccion).

```typescript
{
  action: 'result';
  payload: {
    flow: 'onboarding' | 'reverification';
    userId: string;
    contractId: string;
    data: unknown; // Respuesta al envío de la verificación
  };
}
```

<a id="payload-de-ocr"></a>
#### Payload de `ocr`

Se emite una vez, después de que la API de verificación acepta la petición OCR (HTTP 200). No se emite con el reconocimiento solo, ni cuando la API responde otro estado o la petición falla. `document` omite los campos que el reconocedor no devolvió. `mrz` y `barcode` se omiten cuando esa fuente no se leyó. `fullName` une `firstName` y `lastName` con un espacio y no forma parte de la petición enviada a la API. Las fechas son `YYYY-MM-DD` solo cuando el día, el mes y el año se leyeron del documento. `mrz.verified` es el resultado de los dígitos de control del MRZ, no una verificación de identidad. Las imágenes son JPEG en base64 sin prefijo `data:`, o `null`. `faceImage` es el retrato impreso en el documento.

```typescript
{
  action: 'ocr';
  payload: {
    flow: 'ocr';
    contractId: string;
    userId: string;
    document: {
      documentNumber?: string;
      firstName?: string;
      lastName?: string;
      fullName?: string;
      personalIdNumber?: string;
      placeOfBirth?: string;
      issuingAuthority?: string;
      dateOfBirth?: string;
      dateOfIssue?: string;
      dateOfExpiry?: string;
      country?: string;
      countryCode?: string;
      sex?: string;
      address?: string;
      maritalStatus?: string;
      nationality?: string;
      documentType?: string;
      mrz?: Record<string, string | boolean>;
      barcode?: {
        barcodeType?: string;
        parsed?: boolean;
        uncertain?: boolean;
        stringData?: string;
        fields?: Record<string, string>;
      };
    };
    images: {
      frontImage: string | null;
      backImage: string | null;
      faceImage: string | null;
    };
  };
}
```

#### Payload de `atdpDeclined`

Cuando tu contrato exige que la persona confirme los términos (la casilla de ese paso), el paso no tiene botón de declinar y este evento no se emite.

```typescript
{
  action: 'atdpDeclined';
  payload: {
    contractId: string;
    userId: string;
    declinedAt: string; // ISO 8601
  };
}
```

#### Payload de `exitedSdk`

Se emite cuando la persona cierra el flujo (el control de cierre en modo `overlay`), cierra la pantalla del código QR, y tras `atdpDeclined`. `data` es la respuesta del backend cuando la persona cierra tras un resultado exitoso, y `null` en otro caso.

```typescript
{
  action: 'exitedSdk';
  payload: {
    data: unknown | null;
  };
}
```

#### Payload de `userFinished`

Se emite cuando la persona cierra la pantalla de resultado, tras `result` u `ocr`, o cierra la pantalla de error final, tras `become-kyc:error` con `RESULT_FAILED`. Cuando tu contrato cierra la pantalla de resultado automáticamente, se emite sin click. Si `redirect-url` está configurado, el navegador lo abre justo después de este evento. `userFinished` por sí solo no significa éxito: comprueba si `result` u `ocr` llegó antes. Tras OCR, `data` es `null`. El documento y las imágenes quedan en el evento `ocr` anterior.

```typescript
{
  action: 'userFinished';
  payload: {
    flow: 'onboarding' | 'reverification' | 'ocr';
    userId?: string;
    contractId: string;
    data: unknown; // Respuesta de la verificación, o null tras OCR y tras un error final
    executionMode: 'local' | 'qr';
  };
}
```
`executionMode` es dónde corrió el flujo. `local`: en este dispositivo, también cuando la persona eligió **Continuar en este dispositivo** en la pantalla del QR. `qr`: en el celular que escaneó el código QR. Si lo ignoras, el evento queda como antes.

---

### `become-kyc:error`

Emitido para errores fatales o de bloqueo. Despachado como `CustomEvent` separado (no dentro de `become-kyc:event`).

```typescript
{
  code: string | number;
  message?: string;
  status?: number;
  retryable?: boolean;
  data?: unknown;
  flow?: string;
}
```

<a id="codigos-de-error"></a>

#### Códigos de error

- `CONFIG_FETCH_FAILED` — Startup falló. Incluye falla HTTP de private-config y startup check rechazado (falta `contractId`, falta o malformado `accessToken`, o falta `userId` para reverificación). `message` es el diagnóstico (`HTTP 401`, `Missing contractId`, `Missing accessToken`, `Invalid or malformed accessToken`, `Request timeout`, etc). `status` es el status HTTP cuando la falla fue respuesta HTTP. `retryable` es true para timeouts, fallas de red, HTTP 429, y HTTP 5xx.
- `USER_ALREADY_EXISTS` — Onboarding con un `userId` que tu compañía ya tiene como identidad activa. El flujo no inicia. `retryable` es false.
- `USER_NOT_FOUND` — Reverificación con un `userId` que tu compañía no tiene como identidad activa. El flujo no inicia. `retryable` es false.
- `FLOW_UNAVAILABLE` — El contrato desactiva un paso que el flujo solicitado necesita para terminar: `reverification` sin liveness, o un flujo que requiere la foto del documento con la captura desactivada. Se comprueba al iniciar, antes de que la persona haga nada; el flujo no inicia. La persona ve que el proceso no está disponible; `message` indica el flujo y el paso. `retryable` es false. La configuración del contrato la gestiona Become: pide a soporte que active el paso para tu contrato.
- `KYC_BLOCKED` — Onboarding en un contrato que comprueba si el usuario puede iniciar, y la comprobación rechazó este `userId` por ahora (por ejemplo, tras demasiados intentos fallidos). El flujo no inicia. La persona ve el motivo y, cuando la restricción tiene fin, desde cuándo puede volver a intentarlo. `retryable` es false. En esos contratos `userId` es obligatorio, y la compañía se lee de tu token de acceso; sin alguno de los dos, el inicio falla con `CONFIG_FETCH_FAILED`. Si la comprobación no puede completarse (el servicio no responde, rechaza el token o responde algo inesperado), el inicio también falla con `CONFIG_FETCH_FAILED` y el flujo nunca inicia sin una decisión. Un token rechazado (`status` 401 o 403) no se reintenta: emite un token nuevo.
- `PUBLIC_CONFIG_FETCH_FAILED` — Falló fetch de public config
- `FRAME_UNAVAILABLE` — El frame de la verificación no arrancó en 15 segundos, normalmente porque el `Content-Security-Policy` de tu página no permite `https://websdk.svi.becomedigital.net` en `frame-src`, o la red lo bloqueó. `retryable` es true. Ver [Troubleshooting](troubleshooting.md#problemas-comunes).
- `CONTAINER_TOO_SMALL` — El elemento es más pequeño de lo que el flujo necesita para mostrarse. El evento trae también `size`, `minimum` y `recommended`, cada uno `{ width, height }` en píxeles. Se emite una vez cada vez que el elemento se vuelve demasiado pequeño, y el flujo continúa solo cuando es lo bastante grande. Ver [Layout](web-sdk.md#layout).
- `401` — El envío de la verificación no fue autorizado (HTTP 401). La API valida el access token en esta etapa, así que un token expirado o inválido se reporta aquí. Esto no significa por sí solo que el usuario final escribió una credencial errónea. `data` es el cuerpo de respuesta cuando el transport lo proveyó. Ver [Validación del token y seguridad](integration-guide.md#validacion-del-token-y-seguridad).
- `RESULT_FAILED` — El flujo terminó en un error. Se emite cuando la persona cierra la pantalla de error final, justo antes de `userFinished`.
- `QR_SESSION_INVALID` — El servicio de intentos QR rechazó el access token. `status` 401: la petición no llevaba un token Bearer válido. `status` 403: el token es inválido, expiró o se emitió para otro entorno (revisa que `environment` coincida con el token). No se reintenta. Ver [Verificación por QR](#verificación-por-qr).
- `QR_EXPIRED` — El código QR venció antes de que terminara la verificación, o ya no existe (`status` 404).
- `QR_FAILED` — La verificación en el celular falló. `failureReason` es el motivo que reportó el celular; `retryable` indica si un intento nuevo puede tener éxito.
- `QR_CANCELLED` — El intento QR se canceló. `retryable` es true cuando la persona invalidó el código en el computador: se puede generar un código nuevo.
- `QR_STATUS_UNAVAILABLE` — El computador no pudo confirmar cómo terminó la verificación del celular, y la persona eligió cancelar. No significa que la verificación falló: consulta los resultados con la API.
- `QR_CREATE_FAILED` — No se pudo crear el código QR. `retryable` es true cuando el servicio no estaba disponible.

La frase de usuario final no es este payload. `<become-kyc-sdk>` muestra la frase del catálogo (`errors.startup`). HTTP 401 y HTTP 403 usan la frase de autorización. El número de status y cuerpo de respuesta se quedan en este evento. Override la frase con `setConfig({ texts })` antes de que el elemento empiece.

---

### `become-kyc:warning`

Emitido para warnings de inicialización no críticos.

```typescript
{
  warnings: string[];
}
```

---

<a id="verificacion-por-qr"></a>
## Verificación por QR

La verificación por QR permite que una persona que abre la verificación en un computador la complete en su celular. Es opcional y está desactivada salvo que tu contrato la habilite. Es útil cuando las personas empiezan en un computador que puede no tener cámara, o tener una peor que la de su celular.

**Cómo se activa.** QR es una configuración del contrato que administra Become; ningún atributo ni valor de `setConfig()` lo activa o desactiva. Pide a soporte que lo habilite en tu contrato. Tu integración no cambia: `<become-kyc-sdk>`, `<become-button>` y la página alojada muestran el código cuando el contrato lo tiene activo.

**Quién ve el código.** Un computador, un dispositivo con mouse o trackpad, muestra un código QR en lugar de iniciar la verificación. Un celular o tablet que abre la misma página hace la verificación directamente, sin código.

**El paso al celular.** La persona escanea el código con la cámara del celular. El celular abre la página alojada con los valores de tu integración (`contract-id`, `access-token`, `user-id`, `flow`, `locale`, `country`, `doc-type`, `redirect-url` y el resto, excepto `customer-id`: ver las limitaciones más abajo) y hace la verificación allí. Cuando el celular termina, le pide a la persona volver a su computador (texto `result.qr.successMessage`) y abre `redirect-url` si lo configuraste. Mientras tanto, el computador espera y reporta cómo terminó la verificación del celular.

QR solo está disponible para `onboarding`: sus resultados te llegan por webhook o la API, no por los eventos del celular. `reverification` y `ocr` entregan su resultado en eventos del dispositivo que los ejecutó, así que siempre empiezan en el dispositivo que los abrió, sin código.

Por defecto el computador también ofrece **Continuar en este dispositivo**, para que la persona se verifique en el computador. El contrato puede desactivarlo: el computador muestra entonces solo el código, y la verificación nunca empieza ahí.

Cada código es un intento. El celular que lo abre primero lo conserva: recargar en ese celular continúa la misma verificación. Otro dispositivo que abre el mismo código ve que ya se abrió en otro dispositivo. Un código que terminó no se puede volver a abrir.

Bajo el código, dos botones de ícono ayudan: uno muestra el código más grande (**Ampliar código QR**), el otro copia el enlace que contiene el código (**Copiar enlace**), por ejemplo para abrirlo en el celular de otra forma. Ese enlace lleva el access token, igual que el código.

Qué muestra y emite el computador:

| Celular | Computador | Evento |
|---------|------------|--------|
| Aún no lo abre | El código | – |
| Lo abrió, verificando | Una pantalla de espera; el código desaparece | – |
| Terminó | La pantalla de éxito del resultado, como tras una verificación local | `become-kyc:event` `result` (`become:result`) y luego, cuando la persona presiona el botón de finalizar (o `result.autoClose` la cierra), `userFinished` con `executionMode: 'qr'` (`become:userFinishedSdk`). Luego `redirect-url`, si existe, y el elemento se retira |
| Falló | Una pantalla final | `become-kyc:error` `QR_FAILED` |
| El código venció | Una pantalla final | `become-kyc:error` `QR_EXPIRED` |
| El código se canceló | Una pantalla final | `become-kyc:error` `QR_CANCELLED` |
| El código se invalidó en el computador | Una pantalla final | `become-kyc:error` `QR_CANCELLED` con `retryable: true` |
| Token rechazado | Una pantalla final | `become-kyc:error` `QR_SESSION_INVALID` |

Cada resultado se emite una vez por código, en cuanto el computador lo conoce. Cerrar una pantalla final emite `exitedSdk`.

**Código nuevo.** Tras `QR_EXPIRED`, `QR_CANCELLED`, o un `QR_FAILED` con `retryable: true`, la pantalla final ofrece **Generar nuevo código**. Un código nuevo es un intento nuevo con su propio resultado; un código que terminó nunca se reutiliza. Por eso el mismo elemento puede emitir un error `QR_*` y después `result` y `userFinished` del siguiente código. Trata un error `QR_*` como el fin de ese código. La sesión termina con `userFinished` o `exitedSdk`.

**Invalidar código.** Cuando un código lleva sin abrirse el tiempo que define tu contrato (5 minutos por defecto), el computador ofrece **Invalidar código**. Primero revisa el código. Si nadie lo abrió, el código se cancela y el computador emite `QR_CANCELLED` con `retryable: true`. Si un celular lo abrió mientras tanto, no se cancela nada y el computador muestra la pantalla de espera. El computador nunca cancela un código que un celular abrió.

El cierre es el mismo que tras un onboarding local: `result` y `userFinished` traen los mismos campos, y su `data` es la respuesta de `newIdentity` (`code`, `message`, `url_resource`, `user_id`) de la identidad que creó o usó el celular. Solo `executionMode` los distingue. Luego espera el [webhook](integration-guide.md#notificacion-por-webhook) o [consulta los resultados de la transacción](integration-guide.md#obtener-los-resultados-de-la-transaccion) con ese `userId`.

El computador revisa el código cada pocos segundos. Si el servicio no responde tras varios reintentos, la persona ve **Volver a consultar** y **Cancelar**. Volver a consultar revisa el mismo código. Cancelar termina el código y emite el resultado que pudo confirmar (`QR_CANCELLED`, `QR_FAILED`, o `userFinished` si el celular ya había terminado); si no pudo confirmar ninguno, `QR_STATUS_UNAVAILABLE`. Luego `exitedSdk`.

Cuando el contrato lo permite, se ofrece **Continuar en este dispositivo**. Al elegirlo se revisa primero la cámara del computador. Sin cámara, o sin permiso, la persona ve qué hacer, **Reintentar** y **Volver al código QR**; mientras tanto el código sigue válido y se vuelve a mostrar el mismo. Cuando una cámara funciona, el código se cancela para que el celular ya no pueda usarlo, y la verificación empieza en el computador. Si un celular ya abrió el código, lo conserva: el computador muestra entonces la pantalla de espera.

Mientras un código está vigente, recargar o cerrar la página pide confirmación, cuando el navegador lo permite. Recargar no es cancelar: con los mismos atributos se vuelve a mostrar el mismo código mientras siga sirviendo, o uno nuevo si terminó. Cerrar el SDK (su control de cierre, o retirar el elemento) cancela un código que nadie abrió todavía, en la medida en que el navegador deje salir la petición. Cerrar la pestaña no lo cancela: ese código sigue válido hasta que el servicio lo vence.

**Limitaciones.** El computador y el celular no se comunican entre sí. Cerrar la página del computador, o que su pantalla de espera se rinda, no detiene una verificación que ya empezó en el celular; esa verificación puede terminar y llegar a tu webhook. El servicio, no el SDK, decide cuánto tiempo es válido un código. Que un solo dispositivo use un código lo garantiza el servicio; las comprobaciones del navegador por sí solas no lo garantizan. El celular no recibe `customer-id`, así que una verificación completada con el código se envía sin él. El computador se reconoce por su puntero, no por el tamaño de pantalla: un computador con solo pantalla táctil hace la verificación directamente.

El celular usa el mismo access token, así que debe seguir vigente hasta que el celular envíe la verificación, y estar emitido para el entorno en que corre el SDK.

`userId` es la identidad del onboarding, incluida la que creó el backend cuando no pasaste `user-id`.
## Eventos del Become Button

Estos eventos los emite el propio elemento `<become-button>`. Tienen diferentes nombres y payloads de los eventos del KYC Web Component.

| Evento | Cuándo |
|--------|-------|
| `become:ready` | SDK montado exitosamente |
| `become:result` | La API aceptó el envío de la verificación |
| `become:ocr` | La API de verificación aceptó la petición OCR (HTTP 200). El mismo payload que `ocr` en `<become-kyc-sdk>` |
| `become:userFinishedSdk` | La persona cerró la pantalla de resultado, tras éxito o un error final |
| `become:exitedSdk` | Usuario cerró el SDK |
| `become:errorSdk` | Errores fatales o de token |
| `become:stepLifecycleEvent` | Un paso empezó, terminó, se reintentó o falló |
| `become:documentCaptured` | Se capturó un lado del documento |
| `become:livenessResult` | Terminó un intento de validación de liveness |

### Payload de `become:ready`

El payload de `become-kyc:ready` de `<become-kyc-sdk>`. Se emite cada vez que el flujo se abre, después de que el SDK ha resuelto configuración y montado.

```typescript
{
  version: string;
  contractId: string;
  flow: 'onboarding' | 'reverification' | 'ocr';
}
```

### Payload de `become:result`

El payload de `result` de `<become-kyc-sdk>`. `data` es la respuesta al envío de la verificación, no el resultado de la transacción.

```typescript
{
  flow: 'onboarding' | 'reverification';
  userId: string;
  contractId: string;
  data: unknown; // Respuesta al envío de la verificación
}
```

### Payload de `become:userFinishedSdk`

`data` es la respuesta de `become:result`, o `null` cuando no hubo. Tras OCR es `null` aunque `become:ocr` ya haya entregado el documento.

```typescript
{
  flow: 'onboarding' | 'reverification' | 'ocr';
  data: unknown;
  userId?: string; // Igual que en userFinished
  executionMode: 'local' | 'qr'; // Igual que en userFinished
}
```

### Payload de `become:exitedSdk`

El payload de `exitedSdk` de `<become-kyc-sdk>`.

```typescript
{
  data: unknown | null;
}
```

### Payload de `become:stepLifecycleEvent`

El payload de `stepLifecycleEvent` de `<become-kyc-sdk>`. Los pasos y los valores de estado son los mismos: ver [Payload de `stepLifecycleEvent`](#payload-de-steplifecycleevent).

```typescript
{
  step: string;
  userId?: string;
  contractId: string;
  status: 'initiated' | 'completed' | 'retried' | 'error';
  timestamp?: string; // ISO 8601
}
```

### Payload de `become:documentCaptured`

El payload de `documentCaptured` de `<become-kyc-sdk>`.

```typescript
{
  side: 'front' | 'back';
  userId?: string;
  contractId: string;
  timestamp: string; // ISO 8601
}
```

### Payload de `become:livenessResult`

El payload de `livenessResult` de `<become-kyc-sdk>`.

```typescript
{
  status: 'success' | 'failed';
  livenessType: 'active' | 'active-redirect';
  userId?: string;
  contractId: string;
  timestamp: string; // ISO 8601
}
```

### Payload de `become:errorSdk`

```typescript
{
  code: string | number;
  message?: string;
  status?: number;
  retryable?: boolean;
  data?: unknown;
  flow?: string;
}
```

Las fallas de startup incluyen `code` (`CONFIG_FETCH_FAILED` o `FRAME_UNAVAILABLE`), el `message` diagnóstico, `status` cuando la falla fue HTTP, y `retryable`. El botón no pinta un segundo mensaje para un error que ocurre después de que el SDK ha abierto.

---

## Escuchando Eventos

### `<become-kyc-sdk>`

Usa estos listeners en la página que contiene el custom element. No aplican a la URL de verificación alojada.

```javascript
// Todos los eventos de lógica de negocio
document.addEventListener('become-kyc:event', (event) => {
  const { action, payload } = event.detail;
  
  switch (action) {
    case 'stepLifecycleEvent':
      console.log('Paso:', payload.step, 'Status:', payload.status);
      break;
    case 'result':
      console.log('Verificación enviada:', payload.flow);
      break;
    case 'atdpDeclined':
      console.log('Usuario declinó ATDP');
      break;
    case 'exitedSdk':
      console.log('Usuario salió del SDK');
      break;
    case 'userFinished':
      console.log('Usuario terminó:', payload.flow);
      break;
    case 'stepChange':
      console.log('Paso cambió a:', event.detail.stepId);
      break;
  }
});

// Errores
document.addEventListener('become-kyc:error', (event) => {
  console.error('SDK error:', event.detail);
});

// Ready
document.addEventListener('become-kyc:ready', (event) => {
  console.log('SDK ready:', event.detail);
});

// Warnings
document.addEventListener('become-kyc:warning', (event) => {
  console.warn('SDK warnings:', event.detail.warnings);
});
```

### Become Button

```javascript
const button = document.querySelector('become-button');

button.addEventListener('become:result', (event) => {
  console.log('Verificación enviada:', event.detail.flow);
});

button.addEventListener('become:errorSdk', (event) => {
  console.error('Error de verificación:', event.detail);
});

button.addEventListener('become:userFinishedSdk', (event) => {
  console.log('Usuario terminó:', event.detail);
});

button.addEventListener('become:exitedSdk', (event) => {
  console.log('Usuario salió:', event.detail);
});
```

---

## Resumen de Flujo de Eventos

Estas secuencias son para `<become-kyc-sdk>`. El botón usa los nombres `become:*` en la tabla arriba. La página alojada no expone esta secuencia a tu aplicación.

### Flujo de Onboarding Exitoso

1. `become-kyc:ready` — SDK montado
2. `become-kyc:event` (stepLifecycleEvent: `intro`, `initiated`)
3. `become-kyc:event` (stepLifecycleEvent: `intro`, `completed`)
4. `become-kyc:event` (stepLifecycleEvent: `atdp`, `initiated`)
5. `become-kyc:event` (stepLifecycleEvent: `atdp`, `completed`)
6. `become-kyc:event` (stepLifecycleEvent: `contactValidation`, `initiated`)
7. `become-kyc:event` (stepLifecycleEvent: `contactValidation`, `completed`)
8. `become-kyc:event` (stepLifecycleEvent: `documentType`, `initiated`)
9. `become-kyc:event` (stepLifecycleEvent: `documentType`, `completed`)
10. `become-kyc:event` (stepLifecycleEvent: `countrySelection`, `initiated`)
11. `become-kyc:event` (stepLifecycleEvent: `countrySelection`, `completed`)
12. `become-kyc:event` (stepLifecycleEvent: `capture`, `initiated`)
13. `become-kyc:event` (stepLifecycleEvent: `capture`, `completed`)
14. `become-kyc:event` (stepLifecycleEvent: `liveness`, `initiated`)
15. `become-kyc:event` (stepLifecycleEvent: `liveness`, `completed`)
16. `become-kyc:event` (stepLifecycleEvent: `result`, `initiated`)
17. `become-kyc:event` (stepLifecycleEvent: `result`, `completed`)
18. `become-kyc:event` (action: `result`, payload con datos del flujo)
19. `become-kyc:event` (action: `userFinished`)

### Usuario Sale Temprano

1. `become-kyc:event` (action: `exitedSdk`)
2. Componente se auto-elimina del DOM

### Usuario Declina ATDP

1. `become-kyc:event` (action: `atdpDeclined`)
2. `become-kyc:event` (action: `exitedSdk`)
3. Componente se auto-elimina del DOM

### Token Rechazado / Error Final

1. `become-kyc:error` (code: `401`) — solo cuando la API rechazó el token en el envío
2. La persona cierra la pantalla de error
3. `become-kyc:error` (code: `RESULT_FAILED`)
4. `become-kyc:event` (action: `userFinished`)
5. El navegador abre `redirect-url`, si está configurado. Componente se auto-elimina del DOM

---

## Distinguiendo Envío, Cancelación y Falla

Estos finales describen cómo terminó el SDK, no el resultado de la transacción. Tras cualquiera de ellos la responsabilidad del SDK está completa. Obtén los resultados de la transacción con la API: [Obtener los resultados de la transacción](integration-guide.md#obtener-los-resultados-de-la-transaccion).

| Resultado | Eventos |
|-----------|---------|
| **Enviada** | `become-kyc:event` con `action: 'result'` → `action: 'userFinished'` |
| **Usuario canceló** | `become-kyc:event` con `action: 'exitedSdk'` |
| **ATDP declinado** | `become-kyc:event` con `action: 'atdpDeclined'`, luego `action: 'exitedSdk'` |
| **Error final** | `become-kyc:error` con `code: 'RESULT_FAILED'` → `become-kyc:event` con `action: 'userFinished'` |
| **Falla de startup** | `become-kyc:error` con `code: 'CONFIG_FETCH_FAILED'` (verificar `retryable`) |

Un ATDP declinado también termina con `exitedSdk`, así que verifica `atdpDeclined` antes de tratar `exitedSdk` como una cancelación. Un error final también termina con `userFinished`, así que verifica `result` antes de tratar `userFinished` como una verificación enviada.

Para el Become Button, verificar `become:result` (enviada), `become:userFinishedSdk` (terminado, tras un envío o un error final), `become:exitedSdk` (cancelado o declinado), `become:errorSdk` (error).

Para ver qué ve la persona cuando el startup falla, consulta [Troubleshooting](troubleshooting.md).
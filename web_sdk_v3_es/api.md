# Referencia de API

Todo lo que una integración puede usar: los dos custom elements, la URL de la página alojada, el objeto de configuración y los eventos. Para ver cómo combinarlos, empieza por la [guía para integradores](README.md).

| Producto | Script | Tag | Guía |
|----------|--------|-----|------|
| Web SDK | `https://websdk.svi.becomedigital.net/sdk/become-kyc-sdk.js` | `<become-kyc-sdk>` | [web-sdk.md](web-sdk.md) |
| Become Button | `https://websdk.svi.becomedigital.net/sdk/become-web-button.js` | `<become-button>` | [button.md](button.md) |
| Página alojada | Ninguno. Una URL en `https://websdk.svi.becomedigital.net/` | Ninguno | [hosted-web.md](hosted-web.md) |

Cada script registra su tag una sola vez. Los dos scripts son independientes: el botón no necesita `become-kyc-sdk.js`.

La verificación se ejecuta en un frame servido desde `https://websdk.svi.becomedigital.net`, ubicado donde el elemento muestra el flujo. La cámara, la captura de documento y el liveness se ejecutan en ese frame, así que tu página no carga su código. Si tu página envía estos headers, permite ese origen en ellos:

| Header | Qué permitir |
|--------|--------------|
| `Content-Security-Policy` | `https://websdk.svi.becomedigital.net` en `script-src` (los scripts de los elementos) y en `frame-src` (el frame de la verificación) |
| `Permissions-Policy` | `camera`, `microphone` y `geolocation` para `https://websdk.svi.becomedigital.net`, por ejemplo `camera=(self "https://websdk.svi.becomedigital.net")` |

Una página que bloquea el frame muestra un error de inicio con reintento. Una página que niega la cámara al frame muestra el error de cámara.

Contenido:

- [`<become-kyc-sdk>`](#become-kyc-sdk)
- [`<become-button>`](#become-button)
- [URL alojada](#url-alojada)
- [Valores de runtime](#valores-de-runtime)
- [`PublicConfig`](#publicconfig)
- [Eventos](#eventos)
- [Tipos](#tipos)

---

## `<become-kyc-sdk>`

### Atributos

Configúralos como atributos HTML, o con `setAttribute()` antes o después de añadir el elemento a la página.

| Atributo | Requerido | Default | Valores |
|----------|-----------|---------|---------|
| `contract-id` | Sí | | Identificador del contrato |
| `access-token` | Sí | | Token de acceso JWT, generado por tu backend. Ver [Generar el access token](integration-guide.md#generar-el-access-token) |
| `user-id` | En `reverification` | | Identificador de usuario |
| `customer-id` | | | Identificador de cliente. Si está presente, se envía como `customer_id` con la verificación |
| `flow` | | `onboarding` | `onboarding`, `reverification`, `ocr` |
| `locale` | | `es` | Locale de los textos. Ver [Textos y locales](customization.md#textos-y-locales) |
| `country` | | | Código ISO 3166 alpha-2, o una lista separada por comas. Ver [Valores de runtime](#valores-de-runtime) |
| `state` | | | Código de estado de EE. UU. Solo se usa cuando el país es `US` |
| `doc-type` | | | `national-id`, `passport`, `driving-license`, o una lista separada por comas |
| `national-id-type` | | | Subtipo de ID nacional, por ejemplo `CC`, `CE`, `TI` |
| `national-id-type-choices` | | | Subtipos ofrecidos en el paso de documento, separados por comas |
| `document-number` | | | Número de documento |
| `phone-number-enc` | | | Número de teléfono cifrado, enviado con la verificación |
| `redirect-url` | | | Página que abre el navegador tras `userFinished`. Ver [Valores de runtime](#valores-de-runtime) |
| `webhook-url` | | | Alternativa temporal al webhook configurado en el backend. No recomendado. Ver [Valores de runtime](#valores-de-runtime) |
| `mode` | | `embed` | `embed`, `overlay`, `fullscreen`. `overlay` y `fullscreen` se pintan en su propia capa en la parte superior de la página, no donde está el tag. Ver [web-sdk.md](web-sdk.md) |
| `theme-mode` | | `light` | `light`, `dark`, `system`. Un valor inválido usa `light` |
| `qr` | | | `desktop` o `handoff`. Solo para `onboarding`: `reverification` y `ocr` lo ignoran, empiezan en este dispositivo y emiten un `become-kyc:warning`. Si se omite, o con cualquier otro valor, la verificación empieza en este dispositivo. `desktop` muestra un código QR en un computador, con un botón para continuar en este dispositivo; un teléfono empieza de inmediato. `handoff` muestra solo el código QR y no empieza la verificación aquí. Preview lo ignora. El código abre esta página alojada con los mismos parámetros, incluido el access token, sin `qr`, y con un intento de un solo uso: sirve en un celular, una vez. La verificación corre en el celular; este dispositivo espera y reporta el resultado (`userFinished` o un error `QR_*`, ver [Verificación por QR](events.md#verificación-por-qr)). En `embed` y `overlay` la pantalla muestra el mismo control de cierre que el flujo, en `desktop` y en `handoff`. Cerrarla emite `exitedSdk`. `fullscreen` no tiene control de cierre |
| `loading-text` | | `Cargando...` | Texto bajo el spinner mientras carga la configuración |

**Alias.** Cada atributo también se lee con su nombre camelCase: `contractId`, `accessToken`, `userId`, `customerId`, `flowType`, `locale`, `redirectUrl`, `webhookUrl`, `phoneNumberEnc`, `country`, `state`, `docType`, `nationalIdType`, `nationalIdTypeChoices`, `documentNumber`, `mode`, `themeMode`, `qr`. Los nombres de atributos HTML no distinguen mayúsculas, así que `themeMode` y `thememode` son el mismo atributo. Cuando el atributo kebab-case está presente, tiene precedencia.

**Cambiar atributos después del inicio.** `theme-mode` cambia la paleta en el lugar. Cambiar cualquier otro atributo de la tabla reinicia el elemento: se cierra el flujo abierto y la verificación empieza de nuevo desde el primer paso con los nuevos valores. Quitar el elemento de la página y volver a añadirlo también empieza de nuevo.

El elemento no tiene propiedades de JavaScript para estos valores. Usa atributos.

### Métodos

| Método | Devuelve | Descripción |
|--------|----------|-------------|
| `setConfig(config: Partial<PublicConfig>)` | `void` | Aplica overrides de presentación. Llámalo antes o después de que el elemento inicie. Las llamadas se acumulan: cada una cambia solo los campos que envía. Ver [`PublicConfig`](#publicconfig) |
| `getConfig()` | `PublicConfig \| null` | La configuración resuelta en uso: defaults, tu contrato, y luego `setConfig()`. `null` hasta que el elemento ha iniciado |
| `getResolvedSteps()` | `ResolvedStepId[]` | Los pasos del flujo activo, en orden, tras aplicar tu contrato y los valores de runtime. Vacío hasta que el elemento ha iniciado |

La configuración de tu contrato se gestiona en el Dashboard. Usa `setConfig()` para valores que tu página decide en runtime.

### Ciclo de vida

1. **Inicio.** Al añadir el elemento a la página muestra un spinner con `loading-text`, carga la configuración del contrato y renderiza el flujo. Sigue `become-kyc:ready`.
2. **Falla de startup.** Si el startup falla, el elemento muestra la falla él mismo y emite `become-kyc:error`. Ver [Troubleshooting](troubleshooting.md#fallas-de-startup).
3. **Flujo.** La persona avanza por los pasos de `getResolvedSteps()`. Cada transición emite `become-kyc:event`.
4. **Fin.** Cuando la API acepta el envío de la verificación, el elemento emite `result`, y luego `userFinished` cuando la persona cierra la pantalla de resultado. En un error final, cerrar la pantalla de error emite `become-kyc:error` con `RESULT_FAILED`, y luego `userFinished`. Si `redirect-url` está configurado, el navegador lo abre tras `userFinished`.
5. **Eliminación.** El elemento se elimina de la página tras `userFinished` o `exitedSdk`. Declinar los términos de tratamiento de datos emite `atdpDeclined` seguido de `exitedSdk`, así que también se elimina.

Los eventos se despachan en el elemento y burbujean hasta `document`. Estos eventos no entregan los resultados de la transacción. Ver [Obtener los resultados de la transacción](integration-guide.md#obtener-los-resultados-de-la-transaccion).

### Ejemplo

```html
<script src="https://websdk.svi.becomedigital.net/sdk/become-kyc-sdk.js"></script>

<div style="height: 640px">
  <become-kyc-sdk
    contract-id="contract_123"
    access-token="eyJhbGciOiJIUzI1NiIs..."
    flow="onboarding"
    locale="es"
    theme-mode="light"
  ></become-kyc-sdk>
</div>

<script>
  const sdk = document.querySelector('become-kyc-sdk');
  sdk.setConfig({ ui: { showStatusIcons: true } });

  sdk.addEventListener('become-kyc:event', (event) => {
    if (event.detail.action === 'result') {
      console.log('Verificación enviada para', event.detail.payload.userId);
    }
  });
</script>
```

---

## `<become-button>`

Renderiza un botón y abre el flujo cuando se hace click. Ejecuta el mismo flujo que `<become-kyc-sdk>`, incluida la reverificación. Para elegir entre ellos, ver [Elige un producto](README.md#elige-un-producto).

### Atributos

El botón lee los mismos atributos de runtime que `<become-kyc-sdk>` (`contract-id`, `access-token`, `user-id`, `customer-id`, `flow`, `locale`, `country`, `state`, `doc-type`, `national-id-type`, `national-id-type-choices`, `document-number`, `phone-number-enc`, `redirect-url`, `webhook-url`, `theme-mode`, `qr`), con estas diferencias y añadidos:

| Atributo | Default | Descripción |
|----------|---------|-------------|
| `mode` | `overlay` | `overlay`, `embed` o `fullscreen`. Todos los modos abren el flujo sobre la página, no dentro del contenedor del botón. Ver [Modos de visualización](button.md#modos-de-visualización) |
| `button-text` | `Iniciar verificación` | Etiqueta del botón |
| `loading-text` | `Cargando...` | Etiqueta del botón mientras se abre el flujo |
| `hide-icon` | | Atributo booleano. Oculta el icono de escudo por defecto |

Los valores se leen al hacer click en el botón, así que cambiar un atributo tiene efecto en la siguiente apertura.

**Alias.** Cada atributo de runtime también se lee con sus nombres camelCase y en minúsculas (`contractId`, `contractid`, etc.). El botón también acepta estos nombres:

| Alias | Igual que |
|-------|-----------|
| `token`, `data-access-token` | `access-token` |
| `data-user-id` | `user-id` |
| `data-customer-id` | `customer-id` |
| `flowId` | `flow` |
| `theme` | `theme-mode` |
| `language` | `locale` |

Cuando hay varios nombres presentes, el atributo kebab-case tiene precedencia. Los valores vacíos se ignoran.

### Propiedades

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `contractId` | `string \| null` | Refleja `contract-id` |
| `accessToken` | `string \| null` | Refleja `access-token` |
| `userId` | `string \| null` | Refleja `user-id` |
| `customerId` | `string \| null` | Refleja `customer-id`. También se lee de `customerid` y `data-customer-id` |
| `flow` | `string \| null` | Refleja `flow` |
| `mode` | `string` | Refleja `mode`. Devuelve `overlay` si no está configurado |
| `redirectUrl` | `string \| null` | Refleja `redirect-url` |
| `webhookUrl` | `string \| null` | Refleja `webhook-url` |
| `icon` | `string \| null` | Markup SVG para el icono del botón. No se refleja como atributo. Usa solo markup que controlas |

Establecer una propiedad escribe el atributo. Leer una propiedad devuelve el valor que usará el botón, incluyendo alias.

### Métodos

| Método | Devuelve | Descripción |
|--------|----------|-------------|
| `setConfig(config: Partial<PublicConfig>)` | `void` | Igual que en `<become-kyc-sdk>`. Los valores configurados antes del click se aplican al abrir el flujo. Los configurados mientras está abierto se aplican de inmediato |
| `getConfig()` | `PublicConfig \| null` | La configuración resuelta mientras el flujo está abierto. `null` en otro caso |
| `click()` | `void` | Abre el flujo, como lo hace un click del usuario |

El botón no tiene `getResolvedSteps()`.

### Ciclo de vida

1. **Click.** La etiqueta cambia a `loading-text` y el botón carga la configuración del contrato.
2. **Apertura.** El flujo se abre en su propia capa sobre el contenido de tu página, un hijo directo de `<body>`. La página no hace scroll detrás.
3. **Fin o salida.** Con `userFinished` o `exitedSdk` el contenedor se cierra. El botón permanece en la página y puede abrir el flujo de nuevo.
4. **Falla de startup.** Ver [Troubleshooting](troubleshooting.md#become-button).

Los eventos se despachan en el botón y usan los nombres `become:*`. Ver [Eventos](#eventos).

### Ejemplo

```html
<script src="https://websdk.svi.becomedigital.net/sdk/become-web-button.js"></script>

<become-button
  contract-id="contract_123"
  access-token="eyJhbGciOiJIUzI1NiIs..."
  flow="onboarding"
  button-text="Verificar mi identidad"
></become-button>

<script>
  const button = document.querySelector('become-button');
  button.addEventListener('become:result', (event) => {
    console.log('Verificación enviada para', event.detail.userId);
  });
</script>
```

---

## URL alojada

```
https://websdk.svi.becomedigital.net/?contractId=…&accessToken=…
```

La página alojada lee los mismos valores de runtime como query parameters. Usa los nombres camelCase de abajo. Los nombres de atributo kebab-case (`contract-id`, `theme-mode`, etc.) también se aceptan.

| Parámetro | Requerido | Igual que el atributo |
|-----------|-----------|-----------------------|
| `contractId` | Sí | `contract-id` |
| `accessToken` | Sí | `access-token` |
| `userId` | En `reverification` | `user-id` |
| `customerId` | | `customer-id` |
| `flow` | | `flow` |
| `locale` | | `locale` |
| `country` | | `country` |
| `state` | | `state` |
| `docType` | | `doc-type` |
| `nationalIdType` | | `national-id-type` |
| `nationalIdTypeChoices` | | `national-id-type-choices` |
| `documentNumber` | | `document-number` |
| `phoneNumberEnc` | | `phone-number-enc` |
| `redirectUrl` | | `redirect-url` |
| `webhookUrl` | | `webhook-url` |
| `themeMode` | | `theme-mode` |
| `qr` | | `qr` |
| `externaltxid` | | Solo página alojada. ID de transacción externa, para trazabilidad |

`mode` es siempre `fullscreen` en la página alojada. La página no emite eventos del navegador a tu aplicación. El navegador sigue `redirectUrl`, y tu servidor se entera de la finalización por la [notificación por webhook](integration-guide.md#notificacion-por-webhook). Ver [hosted-web.md](hosted-web.md).

---

## Valores de runtime

Reglas que aplican a los atributos y a los parámetros de la página alojada.

| Valor | Regla |
|-------|-------|
| `flow` | `reverification` y `ocr` se reconocen. Cualquier otro valor ejecuta `onboarding`. `ocr` solo corre si el contrato lo habilita. Si el contrato no lo habilita, el inicio falla y no corre onboarding |
| `user-id` | Opcional en `onboarding`; el backend genera uno cuando falta. Requerido en `reverification`, donde el inicio falla sin él. Opcional en `ocr`, donde se envía vacío cuando falta. Cuando está presente, el inicio lo verifica contra las identidades de tu compañía: onboarding se detiene con `USER_ALREADY_EXISTS` si ya tiene una, y reverificación se detiene con `USER_NOT_FOUND` si no tiene ninguna. Las identidades de otras compañías no cuentan |
| `customer-id` | Opcional. Si está presente, `newIdentity` y la reverificación lo envían como `customer_id`. Si se omite, esas peticiones no cambian |
| `country` | Un código válido omite el paso de país. Varios códigos (`CO,MX`) limitan el paso de país a esos. Los códigos inválidos se descartan con un `become-kyc:warning` |
| `doc-type` | Un tipo válido omite el paso de tipo de documento. Varios tipos limitan el paso a esos. Los tipos inválidos se descartan con un warning |
| `state` | Se usa solo cuando el país es `US` y el código es un estado válido de EE. UU. En otro caso se descarta con un warning |
| `national-id-type` | Un subtipo de `national-id` del país, por ejemplo `CC`, `CE`, `TI`, `PPT` en Colombia |
| `redirect-url` | El navegador lo abre tras `userFinished`: cuando la persona cierra la pantalla de resultado, o cierra la pantalla de error final. No se abre tras `exitedSdk`, lo que incluye declinar los términos. En la página alojada también se abre en cuanto se emite `result`. Llegar ahí no significa que la verificación tuvo éxito |
| `webhook-url` | Opcional y temporal. El webhook se configura en el backend para tu contrato; prefiere eso. Cuando está configurado, el valor se envía con el envío de la verificación. El webhook es una notificación HTTP a tu servidor, no un evento del navegador, y no incluye datos de la transacción. Ver [Notificación por webhook](integration-guide.md#notificacion-por-webhook) |
| `theme-mode` | Selecciona la paleta activa. No es un campo de `setConfig()`. Ver [Theme mode](customization.md#theme-mode) |

---

## `PublicConfig`

La configuración de presentación. Los valores de tu contrato vienen del Dashboard; `setConfig()` los sobrescribe en una página. Todos los campos son opcionales en `setConfig()`. Un valor inválido se reemplaza por sí solo: ese campo toma el valor por defecto del SDK, el resto de su grupo se conserva y `become-kyc:warning` lo reporta. Los valores anteriores se siguen leyendo: `default` en `appearance`, `stepper.variant`, `errorBox.variant`, `lists.variant` y `headerIcon.*` es el valor por defecto del SDK, y `ordered` y `unordered` en `lists.variant` son `ordered-simple` y `unordered-simple`.

```typescript
interface PublicConfig {
  theming: ThemingConfig;
  components: ComponentsConfig;
  branding: BrandingConfig;
  texts: TextsConfig;
  ui: UiConfig;
}
```

La guía de estas opciones, con ejemplos y el orden de resolución, es [customization.md](customization.md).

### `theming`

| Campo | Valores | Default |
|-------|---------|---------|
| `appearance` | `classic`, `flat`, `material` | `classic` |
| `colors.light`, `colors.dark` | Objetos de paleta, ver abajo | Paletas del SDK |
| `typography.fontFamily` | `Source Sans 3`, `Inter`, `Lora`, `JetBrains Mono` (ver [customization.md](customization.md#fuente)) | `Source Sans 3` |
| `typography.fontSizeBase` | `{ value: number, unit: 'px' \| 'rem' \| 'em' }`, 12–24px (`rem`/`em` como 16px; fuera del rango, el borde más cercano) | 16px |
| `density` | `compact`, `comfortable`, `spacious` | `comfortable` |
| `radius.button` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | Según `appearance` |
| `radius.input` | `xs`, `sm`, `md`, `lg`, `xl` | Según `appearance` |
| `radius.card` | `xs`, `sm`, `md`, `lg`, `xl` | Según `appearance` |
| `radius.stepper` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | Según `appearance` |
| `borders.width` | `{ value: number, unit: 'px' \| 'rem' \| 'em' }`, 0–4px (misma regla) | 1px |
| `borders.style` | `solid`, `dashed`, `dotted` | `solid` |
| `shadows.card` | `none`, `xs`, `sm`, `md`, `lg`, `xl` | `xs` |
| `shadows.modal` | `none`, `xs`, `sm`, `md`, `lg`, `xl` | `md` |
| `shadows.control` | `none`, `xs`, `sm`, `md`, `lg` | Sigue `shadows.card` |
| `container.size` | `adaptive`, `sm`, `md`, `lg` | `adaptive` |
| `paints.light`, `paints.dark` | `{ primary?: Paint }`, ver abajo | Ninguno. Se usa el color plano `primary` |

**Claves de paleta.** Cada una de `colors.light` y `colors.dark` acepta strings hex para estas claves:

| Grupo | Claves |
|-------|--------|
| Marca | `primary` (también el botón de acción principal), `iconAccent` (trazos de acento de las ilustraciones, el divisor de la bienvenida, y las viñetas y números de las listas de consejos simples) |
| Botón de acción principal | `primary`, `primaryHover`, `primaryActive`, `primaryText`, `primaryHoverText`, `primaryActiveText` |
| Botón de acción secundaria | `secondary`, `secondaryHover`, `secondaryActive`, `secondaryText`, `secondaryHoverText`, `secondaryActiveText` |
| Botón de acción de texto | `tertiary`, `tertiaryHover`, `tertiaryActive`, `tertiaryText`, `tertiaryHoverText`, `tertiaryActiveText` |
| Estados | `success`, `successText`, `warning`, `warningText`, `danger`, `dangerText` |
| Superficies | `surface`, `surfaceSunken`, `background` |
| Texto | `text` (cuerpo), `textTitle` (títulos), `textMuted` (descripciones, subtítulos, consejos), `textSubtle`, `textError` |
| Bordes | `border`, `borderMuted`, `borderFocus`, `borderError` |
| Sombra | `shadow` |

Todas las claves tienen un default en ambas paletas, y una clave que omites conserva su default. Una clave que no aparece aquí se ignora. `primaryHover` y `primaryActive` no se derivan de `primary`: cuando cambias `primary`, configúralas también. Los botones de acción secundaria y de texto siguen a tu `primary` y tu `primaryText` hasta que configures sus propias claves, y cada estado sigue al anterior (`secondaryHover` sigue a `secondary`, `secondaryActive` sigue a `secondaryHover`, y lo mismo con los colores de texto). `primaryHoverText` y `primaryActiveText` siguen a `primaryText` de la misma forma. `iconAccent` sigue a `secondaryText` cuando configuras solo esa clave, así las ilustraciones que coloreaste con ella conservan su color. Cómo usa sus colores cada estado del botón lo define su variante, consulta [Botones](customization.md#botones). `textTitle` tiene como default el `text` de la paleta y sigue a tu `text` cuando lo configuras sin ella. `textError` tiene como default el `textMuted` de la paleta y sigue a tu `textMuted` de la misma forma. `shadow` tiene como default `#000000`, que mantiene las sombras negras estándar. Cualquier otro color las tiñe.

**Paints.** `paints.light.primary` y `paints.dark.primary` reemplazan el relleno plano de `primary` por un degradado en los botones rellenos y en las partes completadas del stepper. El texto, los bordes y el anillo de foco siguen usando `primary`.

| Campo de `Paint` | Valores | Notas |
|------------------|---------|-------|
| `type` | `solid`, `gradient` | Obligatorio |
| `color` | Color | Solo `solid` |
| `angle` | Grados | Solo `gradient`. Default `90` (de izquierda a derecha) |
| `stops` | `[{ color, at? }]`, dos o más | Solo `gradient`. `at` es una posición de 0 a 100 |

Los colores son valores hex, nombres de color o funciones como `rgb()`, `hsl()`, `oklch()`. Un paint que no se puede dibujar (por ejemplo un degradado con una sola parada) se ignora y se usa el color plano `primary`. Configura `primaryText` para que las etiquetas se lean sobre todo el degradado.

### `components`

| Campo | Valores | Default |
|-------|---------|---------|
| `button.size` | `sm`, `md`, `lg` | `md` |
| `button.widthMode` | `full`, `adaptive`, `custom` | `adaptive` |
| `button.width` | `{ value: number, unit: 'px' \| 'rem' \| 'em' \| '%' \| 'vw' }`, 48–640px o 10–100 `%`/`vw` (misma regla) | Ancho del contenido. Se usa con `custom` |
| `button.primaryVariant`, `button.primaryHoverVariant`, `button.primaryActiveVariant` | `contained`, `outlined`, `ghost`. Botón de acción principal en reposo, con hover, presionado | `contained` |
| `button.secondaryVariant`, `button.secondaryHoverVariant`, `button.secondaryActiveVariant` | Los mismos valores. Botón de acción secundaria | `outlined` |
| `button.tertiaryVariant`, `button.tertiaryHoverVariant`, `button.tertiaryActiveVariant` | Los mismos valores. Botón de acción de texto | `ghost` |
| `input.labelStyle` | `outside`, `static-top`, `floating` | Según `appearance` |
| `input.size` | `sm`, `md`, `lg` | `md` |
| `stepper.show` | `boolean` | `true` |
| `stepper.size` | `sm`, `md`, `lg` | `md` |
| `stepper.variant` | `segments`, `progress`, `dots`, `numbered` | `segments` |
| `stepper.position` | `bottom` (pie), `top-below` (una fila debajo de la fila del logo y el cierre), `top-above` (una fila encima). Un `top` guardado se lee como `top-below` | `bottom` |
| `stepper.width` | `compact`, `full`. `full` ocupa toda su fila | `compact` |
| `stepper.alignment` | `left`, `center`, `right`. Dónde se ubica el stepper en su fila | `center` |
| `closeButton.variant` | `close`, `back` | `close` |
| `errorBox.variant` | `plain`, `alert`, `danger` | `plain` |

### `branding`

| Campo | Valores | Default |
|-------|---------|---------|
| `logo.url` | URL de la imagen. Vacío no muestra logo | `''` |
| `logo.alt` | Texto alternativo | `''` |
| `logo.size` | `xs`, `sm`, `md`, `lg`, `xl`. Alto del recuadro: 24, 32, 40, 48 o 56px. El ancho sigue a la imagen | `md` |
| `logo.position` | `top-left`, `top-center`, `top-right` | `top-center` |
| `logo.background` | Color CSS | `transparent` |
| `logo.opacity` | `0`–`1` | `1` |
| `logo.scale` | `0.5`–`1.5`. Cambia el tamaño del dibujo dentro del recuadro; el recuadro conserva su tamaño. Un valor fuera de ese rango se dibuja en el extremo más cercano | `1` |
| `logo.shadow` | `none`, `xs`, `sm`, `md`, `lg` | `none` |
| `logo.radius` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | `lg` |
| `illustrations.captureIntro.url` | URL de imagen. Reemplaza la ilustración de la pantalla de preparación del documento. Vacía mantiene la ilustración por defecto | `''` |
| `illustrations.livenessIntro.url` | URL de imagen. Reemplaza la ilustración de la pantalla de preparación de la selfie. Vacía mantiene la ilustración por defecto | `''` |
| `illustrations.captureIntro.position`, `illustrations.livenessIntro.position` | `left`, `center`, `right`. Ubicación horizontal de la ilustración de preparación en la pantalla o sobre el título, independiente de `ui.presentation.contentAlignment`. Sin efecto con `ui.headerIcon.<step>: 'inline'` | `center` |
| `illustrations.statusSuccess.url` | URL de imagen. Reemplaza el ícono de Completado de la pantalla final de éxito. Solo se muestra cuando `ui.showStatusIcons` es `true` | `''` |
| `illustrations.statusError.url` | URL de imagen. Reemplaza el ícono de las pantallas de error. Solo se muestra cuando `ui.showStatusIcons` es `true` | `''` |
| `illustrations.statusLoading.url` | URL de imagen. Reemplaza el indicador de carga de las pantallas de espera. Solo se muestra cuando `ui.showStatusIcons` es `true` | `''` |
| `illustrations.closeConfirmation.url` | URL de imagen. Se muestra sobre el título de la confirmación de cierre. Vacía no muestra imagen | `''` |
| `illustrations.<place>.scale` | `0.5`–`1.5`, en todos los lugares. Cambia el tamaño de la imagen dentro de su espacio; el espacio conserva su tamaño. Un valor fuera de ese rango se dibuja en el extremo más cercano | `1` |

Las URL de imagen, incluida `logo.url`, deben ser `http(s)://`, una ruta relativa, `blob:` o `data:image/`; cualquier otra dirección se ignora. Consulta [Ilustraciones](customization.md#ilustraciones).

### `texts`

Textos por locale, y luego por namespace: `texts.<locale>.<namespace>.<key>`. Los namespaces son `intro`, `atdp`, `contactValidation`, `documentType`, `countrySelection`, `capture`, `liveness`, `result`, `errors`, `confirmation`, `common` y `faceliveness`. Edítalos en el Dashboard; un valor de `setConfig()` reemplaza un string. El namespace `qr` (`desktopTitle`, `desktopBody`, `handoffTitle`, `handoffBody`, `continueHere`, `codeLabel`) se reemplaza con `setConfig()`. Una clave que el SDK ya no lee se ignora, así que una configuración anterior sigue cargando. Ver [Textos y locales](customization.md#textos-y-locales).

### `ui`

| Campo | Valores | Default |
|-------|---------|---------|
| `confirmations.atdpDecline` | `boolean`. Pregunta antes de declinar los términos de tratamiento de datos | `true` |
| `confirmations.close` | `boolean`. Pregunta antes de cerrar el flujo | `true` |
| `hideIntroHeader` | `boolean`. Oculta el bloque de encabezado de la pantalla de bienvenida | `false` |
| `hideIntroStep` | `boolean`. Deja la pantalla de bienvenida fuera del flujo | `false` |
| `hideCaptureIntro` | `boolean`. Omite la pantalla de preparación del documento y abre la cámara directamente | `false` |
| `hideLivenessIntro` | `boolean`. Omite la pantalla de preparación de la selfie e inicia la selfie directamente | `false` |
| `showStatusIcons` | `boolean`. Muestra los íconos de Completado y Error | `false` |
| `showGuides` | `boolean`. Narra las introducciones del documento y la selfie, con un control para silenciar. `false` deja las mismas pantallas, sin voz y sin ese control | `true` |
| `showNextSteps` | `boolean`. Muestra los pasos de "qué sigue" en la pantalla de éxito del resultado | `true` |
| `showErrorTips` | `boolean`. Muestra la tarjeta de consejos en las pantallas de error: captura interrumpida, foto del documento o selfie rechazada, envío fallido. Los pasos para permitir la cámara se muestran siempre | `true` |
| `lists.variant` | `ordered-styled`, `unordered-styled`, `ordered-simple`, `unordered-simple`. Cómo se muestra cada lista de consejos (las listas de pasos siguen numeradas). Ver [Listas](customization.md#listas-de-consejos) | Sin definir: recuadros numerados en las pantallas de introducción y revisión, recuadros con viñeta en las de carga y error |
| `headerIcon.intro` | `none`, `inline`. `inline` pone un ícono antes del encabezado de la bienvenida, sobre un divisor. Ver [Encabezados de introducción](customization.md#encabezados-de-introducción) | `none` |
| `headerIcon.capture` | `content`, `above`, `inline`. Dónde pone la pantalla del documento su ilustración: en la pantalla (`content`), `above`, sobre el título, o `inline`, a tamaño de ícono antes del texto del título (el ícono de documento cuando no hay URL) | `content` |
| `headerIcon.liveness` | `content`, `above`, `inline`. Lo mismo para la pantalla de la selfie | `content` |
| `atdpVariant` | `inline`, `modal`. Cómo se muestran los términos de tratamiento de datos. Ver [Términos de tratamiento de datos](customization.md#términos-de-tratamiento-de-datos) | `inline` |
| `presentation.contentAlignment` | `left`, `center`, `justify`. Cómo alinea su contenido cada pantalla y diálogo. Ver [Alineación del contenido](customization.md#alineación-del-contenido) | `center` |
| `presentation.contentVerticalAlignment` | `top`, `center`, `bottom`. Dónde se ubica el contenido de una pantalla en el espacio sobre sus botones, que siguen abajo: arriba, al centro o junto a los botones. El título del paso sobre el contenido no se mueve. Las introducciones del documento y la selfie ya centran su contenido | `top` |
| `presentation.ctaAlignment` | `left`, `center`, `right` | `center` |
| `presentation.ctaLayout` | `responsive`, `stack`, `inline`. Cómo ubica una pantalla sus botones, igual en todas: `responsive` los apila a todo el ancho cuando el SDK mide menos de 720px y los pone lado a lado cuando es más ancho; `stack` siempre los apila; `inline` siempre los pone lado a lado | `responsive` |
| `presentation.ctaPrimaryPosition` | `end`, `start`. Dónde va el botón principal entre los botones de una pantalla: `end` lo pone al final (debajo de los demás, o a su derecha), `start` primero (encima, o a su izquierda). Los diálogos de confirmación mantienen su orden | `end` |
| `presentation.entrance.type` | `scale`, `slide`, `reveal`, `none` | `scale` |
| `presentation.entrance.direction` | `up`, `down`, `left`, `right` (para `slide` y `reveal`) | `up` |

---

## Eventos

Cada evento es un `CustomEvent` con `bubbles: true` y `composed: true`. Los payloads completos, secuencias y ejemplos de escucha están en [events.md](events.md).

### `<become-kyc-sdk>`

Se despachan en el elemento. Burbujean hasta `document`.

| Evento | `detail` |
|--------|----------|
| `become-kyc:ready` | `{ version, contractId, flow }` |
| `become-kyc:event` | `{ action, payload }`, o `{ action: 'stepChange', stepId }` |
| `become-kyc:error` | `{ code, message?, status?, retryable?, data?, flow? }` |
| `become-kyc:warning` | `{ warnings: string[] }` |

Acciones de `become-kyc:event`: `stepLifecycleEvent`, `documentCaptured`, `livenessResult`, `stepChange`, `result`, `ocr`, `atdpDeclined`, `exitedSdk`, `userFinished`.

`ocr` se emite una vez, después de que la API de verificación acepta la petición OCR (HTTP 200). El payload es `{ flow: 'ocr', contractId, userId, document, images }`. `images` es `{ frontImage, backImage, faceImage }`: JPEG en base64 sin prefijo `data:`, o `null`. En `<become-button>` el evento es `become:ocr`. `userFinished` posterior no repite el documento ni las imágenes. Un estado distinto de 200, o un fallo de red, no emite `ocr`.

### `<become-button>`

Se despachan en el botón.

| Evento | `detail` |
|--------|----------|
| `become:result` | `{ flow, userId, contractId, data }` |
| `become:userFinishedSdk` | `{ flow, data, userId, executionMode }` |
| `become:exitedSdk` | `{ data }` |
| `become:errorSdk` | `{ code, message?, status?, retryable?, data?, flow? }` |

---

## Tipos

Los scripts no son paquetes npm y no incluyen declaraciones de tipos. Estas declaraciones describen las formas públicas, para proyectos que quieran tiparlas.

```typescript
type Flow = 'onboarding' | 'reverification' | 'ocr';

/** Los pasos que puede contener un flujo. Un contrato puede añadir pasos con otros ids. */
type ResolvedStepId =
  | 'intro'
  | 'atdp'
  | 'contactValidation'
  | 'documentType'
  | 'countrySelection'
  | 'capture'
  | 'liveness'
  | 'result'
  | (string & {});

interface BecomeKycSdkElement extends HTMLElement {
  setConfig(config: Partial<PublicConfig>): void;
  getConfig(): PublicConfig | null;
  getResolvedSteps(): ResolvedStepId[];
}

interface BecomeButtonElement extends HTMLElement {
  contractId: string | null;
  accessToken: string | null;
  userId: string | null;
  flow: string | null;
  mode: string;
  redirectUrl: string | null;
  webhookUrl: string | null;
  icon: string | null;
  setConfig(config: Partial<PublicConfig>): void;
  getConfig(): PublicConfig | null;
}

interface BecomeKycError {
  code: string | number;
  message?: string;
  status?: number;
  retryable?: boolean;
  data?: unknown;
  flow?: string;
}

declare global {
  interface HTMLElementTagNameMap {
    'become-kyc-sdk': BecomeKycSdkElement;
    'become-button': BecomeButtonElement;
  }
}
```

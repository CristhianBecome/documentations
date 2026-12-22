# Personalización

Cómo hacer que el flujo de verificación coincida con tu producto: colores, lenguaje visual, logo, textos y opciones de UI. Estas opciones aplican a los tres productos. Cada campo y sus valores permitidos están en la [referencia de API](api.md#publicconfig).

## De dónde viene la configuración

1. **El Dashboard.** Configura tu contrato allí. Esa configuración se carga cada vez que el flujo inicia, en el Web SDK, el botón y la página alojada. Es la forma preferida de personalizar.
2. **`setConfig()`.** En `<become-kyc-sdk>` y `<become-button>`, `setConfig()` sobrescribe valores del contrato en una página, para valores que tu página decide en runtime. La página alojada no tiene `setConfig()`; usa la configuración del contrato.
3. **`theme-mode`.** Selecciona qué paleta está activa. Es un atributo (o el parámetro de URL `themeMode`), no configuración. Ver [Theme mode](#theme-mode).

```javascript
const sdk = document.querySelector('become-kyc-sdk');

// Selecciona la paleta activa. Esto no es un campo de setConfig().
sdk.setAttribute('theme-mode', 'dark');

sdk.setConfig({
  theming: {
    colors: {
      light: { primary: '#07a8b8' },
      dark: { primary: '#07a8b8' },
    },
  },
  branding: {
    logo: {
      url: 'https://websdk.svi.becomedigital.net/sdk/logo.svg',
      position: 'top-center',
      size: 'md',
    },
  },
  texts: {
    es: {
      intro: {
        title: 'Título personalizado',
      },
    },
  },
  ui: {
    hideIntroStep: true,
    presentation: {
      contentAlignment: 'center',
    },
  },
});
```

### Dominios de Configuración

| Dominio | Descripción | Opciones Clave |
|---------|-------------|----------------|
| `theming` | Colores, fuentes, espaciado, lenguaje visual | `appearance`, `colors.light/dark`, `typography.fontFamily`, `density`, `radius`, `shadows`, `container.size` |
| `components` | Presentación de controles | `button.size`, `input.labelStyle` (`outside`, `static-top`, `floating`), `input.size`, `stepper.variant`, `stepper.position`, `stepper.width`, `stepper.alignment`, `closeButton.variant`, `errorBox.variant` |
| `branding` | Logo y assets de branding | `logo.url`, `logo.position`, `logo.size`, `logo.opacity`, `logo.scale`, `logo.shadow`, `logo.radius`, `illustrations` |
| `texts` | Strings de texto internacionalizados | Organizados por locale y namespace. Ver [Textos y locales](#textos-y-locales) |
| `ui` | Toggles de presentación y confirmación | `confirmations`, `hideIntroHeader`, `hideIntroStep`, `hideCaptureIntro`, `hideLivenessIntro`, `showStatusIcons`, `showGuides`, `showNextSteps`, `showErrorTips`, `atdpVariant`, `presentation`, `lists`, `headerIcon` |

## Animación de entrada
`ui.presentation.entrance` define cómo aparecen `<become-kyc-sdk>` y `<become-button>` al abrirse. Se reproduce una vez, cuando la verificación se hace visible, después del indicador de carga; al pasar de un paso a otro se mantiene el fade de los pasos. La página alojada abierta como enlace no tiene animación de entrada, sea cual sea este valor.
| Clave | Valores | Default |
|-------|---------|---------|
| `type` | `scale` (crece desde un tamaño un poco menor, desde el centro), `slide` (se desplaza hasta su lugar), `reveal` (un desplazamiento corto y suave con un leve desenfoque), `none` (aparece sin animación) | `scale` |
| `direction` | `up`, `down`, `left`, `right`: hacia dónde se desplaza el componente. Lo usan `slide` y `reveal`; `scale` lo ignora | `up` |
```js
el.setConfig({ ui: { presentation: { entrance: { type: 'slide', direction: 'up' } } } });
```
Cuando la persona pidió al sistema operativo reducir el movimiento, cada tipo se convierte en un fade corto sin desplazamiento. Una entrada distinta en `setConfig()` se reproduce de nuevo, así puedes previsualizarla. Un valor desconocido restablece `ui` a sus defaults, como cualquier otro valor inválido de `ui`.
## Theme mode

`theme-mode` (`light`, `dark`, o `system`) selecciona la paleta activa. No es parte de `setConfig()`. Cuando el atributo se omite, o el valor no es uno de esos tres, la paleta activa es `light`. `system` sigue el sistema operativo solo cuando lo configuras. Los overrides de color pertenecen bajo `theming.colors.light` y `theming.colors.dark`. Un `theming.colors.primary` plano no es la forma soportada, y `theming.mode` se ignora.

En `<become-kyc-sdk>`, cambiar `theme-mode` cambia la paleta sin reiniciar el flujo.

### Por qué el theme mode es explícito

El theme mode es una **decisión explícita del cliente** porque el SDK debe respetar la identidad visual de cada cliente en lugar de imponer un esquema de color basado en suposiciones.

Diferentes clientes tienen diferentes requisitos de branding:

- **Solo light:** La marca del cliente define solo un tema visual claro.
- **Solo dark:** La marca del cliente define solo un tema visual oscuro.
- **Light y dark:** El cliente soporta ambos y puede seleccionar el tema según sus propias preferencias de usuario o configuración de la aplicación.
- **Paletas personalizadas:** Una paleta puede contener colores de apariencia oscura mientras sigue siendo el tema claro intencionado del cliente. El SDK no debe inferir el tema desde los colores mismos.

El SDK no puede determinar de forma fiable qué tema es apropiado a partir de la paleta, el sistema operativo del usuario o suposiciones genéricas sobre modo oscuro. Imponer un tema automáticamente podría introducir colores que entren en conflicto con la identidad de marca del cliente.

Por tanto, el cliente **debe** comunicar explícitamente el modo de theming intencionado a través del atributo `theme-mode` (o el parámetro de consulta `themeMode` en la página alojada).

El valor `system` es un **comportamiento opt-in** para clientes que quieren que el SDK siga la preferencia del sistema del usuario. No es el default universal para propósitos de branding. Si la marca de un cliente requiere un tema específico independientemente de la configuración del SO del usuario, el cliente debe pasar `light` o `dark` explícitamente.

## Colores

Cada paleta (`theming.colors.light`, `theming.colors.dark`) acepta las claves listadas en la [referencia de API](api.md#theming). Una clave que omites conserva el default del SDK.

Cuando cambias `primary`, configura también `primaryHover`, `primaryActive` y `primaryText`, o los colores de hover, presionado y etiqueta conservan los defaults del SDK. Los botones de acción secundaria y de texto siguen a `primary` hasta que les des sus propios colores (consulta [Botones](#botones)).

**Color del texto de error**: los mensajes de error usan `theming.colors.light.textError` y `theming.colors.dark.textError`. Si no los defines, los mensajes de error usan el color `textMuted` de la paleta, así se leen como la descripción de la pantalla. La caja `alert` conserva ese color sobre la superficie hundida con una barra `danger`; la caja `danger` se rellena con `danger` y escribe `dangerText`.

**Colores del texto**: tres claves dan color al texto. `text` es el cuerpo, `textTitle` los títulos de los pasos y diálogos, y `textMuted` las descripciones, subtítulos y consejos. Si no defines `textTitle`, los títulos usan `text`.

`theming.colors.light.shadow` y `theming.colors.dark.shadow` tiñen todas las sombras con un color hex, por ejemplo el color de tu marca. Cada modo usa el valor de su propia paleta. Si los omites, las sombras quedan en negro neutro.

## Botones

El SDK tiene tres tipos de botón, según qué es la acción:

| Rol | Se usa para | Aspecto por defecto |
|-----|-------------|---------------------|
| `primary` | La acción principal de una pantalla (Continuar, Comenzar) | `contained` |
| `secondary` | La acción alternativa (Repetir, Rechazar, Cancelar) | `outlined` |
| `tertiary` | Acciones con estilo de texto, como reintentar un paso | `ghost` |

El aspecto de un rol es independiente de lo que es. Cada rol tiene una variante por estado, en `components.button`: `<rol>Variant` en reposo, `<rol>HoverVariant` con hover y `<rol>ActiveVariant` presionado. Un estado que no configuras conserva el anterior, así que configurar solo `secondaryVariant: 'ghost'` convierte las acciones secundarias en botones ghost en todos los estados.

| Variante | Fondo | Texto | Borde |
|----------|-------|-------|-------|
| `contained` | El color del estado | El color de texto del estado | Ninguno |
| `outlined` | La superficie de la tarjeta, teñida con hover o presionado | El color del estado | El color del estado |
| `ghost` | Ninguno, teñido con hover o presionado | El color del estado | Ninguno |

El color del estado es `<rol>` en reposo, `<rol>Hover` con hover y `<rol>Active` presionado, y los colores de texto son `<rol>Text`, `<rol>HoverText` y `<rol>ActiveText`. Los colores de texto solo se aplican a los estados `contained`. Un botón conserva su tamaño cuando un estado cambia de variante.

Un botón azul con texto blanco que pasa a borde azul con hover:

```js
sdk.setConfig({
  theming: { colors: { light: { primary: '#1d4ed8', primaryHover: '#1d4ed8', primaryActive: '#1d4ed8', primaryText: '#ffffff' } } },
  components: { button: { primaryHoverVariant: 'outlined' } },
});
```

Un botón amarillo con texto azul que se invierte con hover:

```js
sdk.setConfig({
  theming: { colors: { light: {
    primary: '#facc15', primaryText: '#1e3a8a',
    primaryHover: '#1e3a8a', primaryActive: '#1e3a8a', primaryHoverText: '#facc15',
  } } },
});
```

Acciones secundarias como botones ghost en tu propio color:

```js
sdk.setConfig({
  theming: { colors: { light: { secondary: '#7c3aed', secondaryHover: '#6d28d9' } } },
  components: { button: { secondaryVariant: 'ghost' } },
});
```

Los botones de peligro del diálogo de confirmación y el control de cierre conservan sus propios colores: `danger` y `dangerText`, y [`components.closeButton`](#stepper-y-control-de-cierre).

## Rellenos con degradado

`theming.paints.light.primary` y `theming.paints.dark.primary` dan a los botones rellenos y a las partes completadas del stepper un degradado en lugar del color plano `primary`. Si los omites, nada cambia.

```js
sdk.setConfig({
  theming: {
    paints: {
      light: { primary: { type: 'gradient', angle: 90, stops: [{ color: '#07a8b8' }, { color: '#6d28d9' }] } },
    },
  },
});
```

Configura `primaryText` con un color que se lea en ambos extremos. Los campos están en la [referencia de API](api.md#theming).

## Stepper y control de cierre

- `components.stepper.variant`: `segments` (el valor por defecto; un segmento por paso; el actual con el color pleno y los completados más claros), `progress` (barra con etiqueta), `dots` (un punto por paso, el actual alargado) o `numbered` (un círculo numerado por paso, unidos por líneas; en una tarjeta angosta muestra los pasos alrededor del actual).
- `components.stepper.position`: `bottom` (por defecto) deja el indicador en el pie. `top-below` lo pone en una fila propia justo debajo de la fila del logo y el cierre, `top-above` en una fila propia encima. `top`, el nombre anterior de `top-below`, sigue funcionando. El logo y el control de cierre siempre comparten su fila, y el stepper no se mueve con la posición del logo ni con la variante del cierre. Arriba, los círculos numerados se dibujan un tamaño más pequeños que `stepper.size`, para no competir con el título del paso.
- `components.stepper.width`: `compact` (por defecto) mantiene el ancho propio de cada variante. `full` ocupa toda la fila: los segmentos o la barra de progreso la llenan. `numbered` ya ocupa su fila.
- `components.stepper.alignment`: `left`, `center` (por defecto) o `right`, en la fila donde esté el stepper. Con `full`, ubica los puntos y la etiqueta de progreso.
- `components.closeButton.variant`: `close` muestra una X. `back` muestra una flecha de retroceso al inicio de la barra superior. Sale del flujo igual que la X, incluido el diálogo de confirmación cuando `ui.confirmations.close` está activo, y se anuncia como "Cerrar". Con un logo arriba a la izquierda, la flecha va primero y el logo la sigue.

El control de cierre aparece solo en modo `overlay`, y no en la pantalla de éxito del paso de resultado: una vez enviada la verificación, el botón de finalizar es la única salida, así tu página siempre recibe `userFinished`. Sigue disponible mientras se envía y cuando el envío falla. Los defaults conservan el aspecto actual: stepper segmentado en el pie y una X.

## Apariencia

`theming.appearance` selecciona un lenguaje visual para todo el flujo. Omítelo, o pon `classic`, y el SDK se ve como hoy.

| Valor | Qué cambia |
|-------|------------|
| `classic` | Radios, sombras y bordes actuales (el valor por defecto) |
| `flat` | Esquinas suaves, sin elevación. La separación viene de bordes |
| `material` | Esquinas medias, tarjetas y botones rellenos elevados, campos hundidos |

Un preset es el baseline. Estos campos aún pueden establecerse por separado, incluyendo junto con `classic`:

| Campo | Valores soportados | Qué sigue |
|-------|-------------------|-----------|
| `radius.button` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | Botones |
| `radius.input` | `xs`, `sm`, `md`, `lg`, `xl` | Campos y cajas de validación |
| `radius.card` | `xs`, `sm`, `md`, `lg`, `xl` | Tarjeta de paso, tarjetas de opción, diálogos e imágenes de revisión |
| `radius.stepper` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | Indicador de progreso |
| `shadows.card` | `none`, `xs`, `sm`, `md`, `lg`, `xl` | Tarjeta de paso, y en `material` tarjetas de documento y panel de país |
| `shadows.modal` | `none`, `xs`, `sm`, `md`, `lg`, `xl` | Diálogos |
| `shadows.control` | `none`, `xs`, `sm`, `md`, `lg` | Botones. Si se omite, los botones siguen `shadows.card` |
| `borders.width` | 0–4px | Controles y diálogos |
| `borders.style` | `solid`, `dashed`, `dotted` | Controles y diálogos |

Colores, density, fuente, tamaño de tarjeta y texto permanecen independientes del preset. El preset también establece la etiqueta del campo: en el borde para `classic`, encima del campo para `flat`, y flotante para `material`. `components.input.labelStyle` o `components.input.size` reemplaza el preset cuando lo configuras.

Orden de resolución, de menor a mayor prioridad:

1. Valores de fábrica.
2. El preset seleccionado, para radius, shadow, border, y la etiqueta y tamaño del campo.
3. Un campo que configuras en esa misma configuración.
4. Las llamadas posteriores a `setConfig()` reemplazan solo los campos explícitos que envían. Cambiar `appearance`, incluso a `classic`, conserva los valores explícitos anteriores del contrato y del host. El nuevo preset aporta solo los campos que nunca se han sobrescrito. Actualizar un SDK abierto y volver a abrirlo siguen la misma precedencia. Para restablecer un campo personalizado, envía su valor explícitamente.

`appearance: "material"` con `shadows.card: "none"` mantiene las esquinas material y la elevación de diálogos, y elimina la sombra de tarjeta y botón. `appearance: "default"` con `radius.card: "xs"` cambia la esquina de la tarjeta y deja el resto de la UI actual en su lugar.

Las longitudes se dibujan dentro de un rango: el tamaño de fuente base entre 12 y 24px, el ancho de borde entre 0 y 4px, y el ancho personalizado de un botón entre 48 y 640px (o 10–100 `%` / `vw`). Un valor fuera del rango se dibuja en el borde más cercano. `rem` y `em` valen 16px cada uno, sea cual sea el tamaño raíz de tu página. `getConfigContract()` indica el rango de cada unidad (`units`).

### Fuente

`typography.fontFamily` selecciona una de las fuentes incluidas en el SDK: `Source Sans 3` (la predeterminada), `Inter`, `Lora` o `JetBrains Mono`. El navegador descarga solo la fuente en uso.

```javascript
sdk.setConfig({ theming: { typography: { fontFamily: 'Inter' } } });
```

El SDK no usa la fuente de tu página: la verificación se ejecuta en su propio frame, que no ve las fuentes que carga tu página.

Si tu marca tiene su propia fuente, Become puede configurarla para tu contrato. Tu contrato se muestra entonces en esa fuente, con el `typography.fontFamily` que selecciones mientras carga. No cargas la fuente en tu página, y ningún otro contrato puede usarla.

### Sombras

Los niveles de sombra usan los mismos nombres de tamaño que `radius`, desde sin elevación (`none`) hasta profundidad marcada (`xl`). La tarjeta de paso viene con `xs`. Cada nivel suma desplazamiento y desenfoque, así la sombra cae debajo de la tarjeta en lugar de extenderse a su alrededor. Sobre el fondo oscuro del modo `overlay`, una sombra negra se ve poco en cualquier nivel; un color de sombra se lee mejor ahí.

Los botones tienen una escala propia más ligera que llega hasta `lg`. Sin `shadows.control` siguen a la tarjeta: tarjetas `xs` y `sm` dan botones `xs`, `md` da `md`, y `lg` y `xl` dan `lg`. Configura `shadows.control` para elegir la sombra de los botones por separado, incluso `none` para botones planos sobre una tarjeta elevada.

También se aceptan `subtle`, `medium` y `elevated`, como `xs`, `md` y `lg`. Aplican a `shadows.card`, `shadows.modal`, `shadows.control` y `branding.logo.shadow`.

```js
sdk.setConfig({
  theming: {
    shadows: { card: 'lg' },
    colors: { light: { shadow: '#5b4bd1' } },
  },
});
```

## Logo

`branding.logo.url` muestra tu logo en la parte superior de la tarjeta, en `branding.logo.position` y `branding.logo.size`. `logo.size` es la altura de ese recuadro: `xs` 24px, `sm` 32px, `md` 40px, `lg` 48px, `xl` 56px. El ancho sigue a la imagen, hasta 3.25 veces la altura, y la cabecera deja el logo libre del control de cierre. Una marca cuadrada conserva el tamaño de antes. Una marca ancha usa toda la altura, así que ya no queda reducida a una franja baja.

`branding.logo.scale` (por defecto `1`) cambia el tamaño del dibujo dentro de ese mismo recuadro, de `0.5` a `1.5`. El recuadro conserva su tamaño, así que el diseño no se mueve. Por encima de `1`, úsalo cuando el archivo trae un margen vacío: el dibujo crece y ese margen es lo que sale del recuadro; un archivo dibujado hasta sus bordes se recorta en el recuadro. Por debajo de `1`, el dibujo se reduce hacia el centro del recuadro. Las proporciones se mantienen. Un valor fuera de `0.5`–`1.5` se dibuja en el extremo más cercano. `1` deja el archivo como está.

Un `logo.background` transparente no encoge el dibujo. Un color rellena el recuadro y añade padding alrededor de la imagen.

La esquina del logo es `branding.logo.radius` (de fábrica `lg`, 16px) y su elevación es `branding.logo.shadow`: `none` (por defecto), `xs`, `sm`, `md` o `lg`, la misma escala que los botones. Ninguna sigue `radius.card` o `shadows.card`. La sombra del logo también usa el color de sombra.

## Ilustraciones

`branding.illustrations` reemplaza los gráficos propios del flujo por tus imágenes, una URL por lugar:

| Lugar | Dónde se muestra | Con la URL vacía |
|-------|------------------|------------------|
| `captureIntro` | La ilustración de la pantalla de preparación del documento | La ilustración por defecto |
| `livenessIntro` | La ilustración de la pantalla de preparación de la selfie | La ilustración por defecto |
| `statusSuccess` | El ícono de Completado de la pantalla final de éxito, solo cuando `ui.showStatusIcons` es `true` | El ícono por defecto |
| `statusError` | El ícono de las pantallas de error (captura, selfie y resultado), solo cuando `ui.showStatusIcons` es `true` | El ícono por defecto |
| `statusLoading` | El indicador de carga de las pantallas de espera, solo cuando `ui.showStatusIcons` es `true` | El indicador por defecto |
| `closeConfirmation` | Sobre el título de la confirmación de cierre | Ninguna imagen |

```javascript
sdk.setConfig({
  branding: {
    illustrations: {
      captureIntro: { url: 'https://cdn.example.com/brand/document.svg', position: 'left' },
      statusSuccess: { url: 'https://cdn.example.com/brand/success.svg', scale: 1.2 },
      statusError: { url: 'https://cdn.example.com/brand/error.svg' },
    },
  },
});
```

`captureIntro` y `livenessIntro` también aceptan `position`: `left`, `center` (por defecto) o `right`. Ubica la ilustración, la tuya o la de por defecto, horizontalmente en la pantalla o sobre el título (`ui.headerIcon.<step>` `default` o `above`). Es independiente de `ui.presentation.contentAlignment`: el texto mantiene su propia alineación. Con `inline` la ilustración va en la línea del título, así que sigue al título y `position` no tiene efecto.

Cada lugar también acepta `scale` (por defecto `1`, de `0.5` a `1.5`, como `logo.scale`). Cambia el tamaño de la imagen dentro del espacio que tiene, nunca ese espacio, así que el diseño de la pantalla no cambia. Por encima de `1`, un archivo dibujado hasta sus bordes se recorta en el borde de ese espacio.

Cada imagen se dibuja como un archivo de imagen, así que conserva sus propios colores: los colores del tema no la recolorean. Se ajusta al espacio del gráfico que reemplaza y mantiene sus proporciones. Las imágenes de Completado, de error y de carga ocupan el lugar de todo el ícono por defecto, círculo incluido, así que usa un archivo completo por sí mismo. La imagen de carga se dibuja quieta: si quieres movimiento, anímala dentro del archivo. Con `ui.showStatusIcons` en `false` no se muestra ningún ícono de estado, sea cual sea la URL. Las imágenes son decorativas; el texto de la pantalla describe el paso. Si un archivo no se puede cargar, el lugar muestra lo mismo que con la URL vacía. Aloja los archivos donde prefieras. La URL debe ser `https://` o `http://`, una ruta relativa, una URL `blob:` o una URL `data:image/`; cualquier otra dirección se ignora y el lugar muestra lo mismo que con la URL vacía. La misma regla aplica a `logo.url`, donde una dirección ignorada no muestra logo. Mantenlos livianos: un archivo grande retrasa la pantalla en la que está.

## Alineación del contenido

`ui.presentation.contentAlignment` (`left`, `center` por defecto, o `justify`) alinea el contenido de todas las pantallas y de los diálogos: títulos, descripciones, textos de política y legales, el ícono de estado, las listas de consejos, las tarjetas de información, la foto en revisión y la confirmación de cierre.

- `left`: todo empieza en el borde izquierdo.
- `center`: el texto se centra. Una lista o una tarjeta se centra como bloque, y sus filas quedan alineadas a la izquierda dentro de ella para que viñetas y números queden en línea.
- `justify`: el texto corrido se justifica, y las listas y tarjetas ocupan todo el ancho con el texto justificado. Los títulos quedan a la izquierda (justificar una línea corta solo separa sus palabras). Los íconos, las fotos y el enlace de la guía quedan a la izquierda. Las píldoras de consejos se reparten en la fila.

Algunos elementos mantienen su propia alineación a propósito:

- Campos de formulario: etiquetas, ayudas y errores se alinean con el texto dentro del campo.
- Las filas de opciones, como los tipos de documento, son botones y ocupan todo el ancho con el texto a la izquierda.
- Los botones siguen `ui.presentation.ctaAlignment`, y el stepper sigue `components.stepper.alignment`.
- Las ilustraciones de preparación siguen `branding.illustrations.<place>.position`.
- La línea `Powered by` siempre va centrada.

## Ancho de tarjeta y densidad

`theming.container.size` limita qué tan ancho crece la tarjeta (`adaptive`, `sm`, `md`, o `lg`). `adaptive` llena un contenedor del ancho de un teléfono y es un panel en uno más ancho, de 28rem que crece hasta 32rem a medida que el contenedor se ensancha. Cuando el contenedor es más ancho que la tarjeta, el alto de la tarjeta sigue su ancho en lugar de llenar el contenedor. `theming.density` cambia el espaciado (`compact`, `comfortable`, o `spacious`): el padding de la tarjeta, la separación entre secciones, pasos y elementos de lista, y los márgenes alrededor de ellos, en todas las pantallas y en cualquier ancho. No cambia el tamaño de botones ni campos; eso lo hacen `components.button.size` y `components.input.size`. `comfortable` es el layout por defecto. Cómo la tarjeta llena tu página se describe en [Layout](web-sdk.md#layout).

## Voz de la introducción

Los pasos del documento y de la selfie empiezan en una sola pantalla de introducción: el título del paso y una línea debajo, la ilustración, los consejos de `<step>.intro.prepare` y el botón para empezar. No tiene un cierre propio; el cierre del SDK en la cabecera de la tarjeta funciona como en todas las pantallas. `ui.showGuides` (por defecto `true`) controla solo la voz: con `true` la introducción se narra, en la esquina superior de la ilustración hay un control para silenciar y el botón para empezar muestra la cuenta regresiva (`<step>.guide.reviewing`) y espera a que la voz termine o se silencie. Con `false` la pantalla es la misma, sin voz y sin ese control. Para omitir la introducción, usa `ui.hideCaptureIntro` o `ui.hideLivenessIntro`.

`ui.showNextSteps` (por defecto `true`) muestra los pasos de "qué sigue" en la pantalla de éxito del resultado. `ui.showErrorTips` (por defecto `true`) muestra la tarjeta de consejos en las pantallas de error: una captura interrumpida, una foto del documento o una selfie rechazada, y un envío fallido. Con `false`, la pantalla conserva su título, su mensaje y sus acciones. Los pasos numerados que explican cómo permitir la cámara no son consejos y se muestran siempre, porque son cómo la persona continúa.

```javascript
sdk.setConfig({
  ui: { showGuides: false },
});
```

## Tipografía

`theming.typography.fontFamily` y `theming.typography.fontSizeBase` funcionan como antes. `theming.typography.scale` es `sm`, `md`, `lg` o `xl`. `md` (el valor por defecto) conserva el tamaño actual. La escala multiplica el tamaño base del texto que lo hereda.

Los títulos usan `theming.colors.light.textTitle` y `theming.colors.dark.textTitle`. Tienen como default el `text` de la paleta, y siguen a tu `text` cuando lo configuras sin ellas. Los subtítulos siguen en `textMuted`. Advertencia, peligro, éxito y `textError` siguen separados.

## Íconos de estado

`ui.showStatusIcons` (por defecto `false`) muestra un ícono de Completado en la pantalla final de éxito y un ícono de Error en las pantallas de error. Los indicadores de carga se muestran siempre. Si omites la clave, los íconos quedan ocultos.

Con la clave activa, todas las pantallas de estado (carga, error, éxito) muestran su ícono en el mismo círculo, con el mismo tamaño y en el mismo lugar, así que el título y los botones no se mueven entre estados. Con la clave inactiva, ninguna lo tiene: el título abre la pantalla y una pantalla de carga muestra un pequeño indicador antes de su título. Las pantallas de bienvenida y de selección nunca lo muestran.

```javascript
sdk.setConfig({
  ui: { showStatusIcons: true },
  theming: { colors: { light: { textError: '#5b6478' } } },
});
```

## Encabezados de introducción

`ui.headerIcon` define, pantalla por pantalla, dónde ponen su ícono o ilustración las pantallas de bienvenida, documento y selfie. Cada pantalla acepta solo las ubicaciones diseñadas para ella. Los valores por defecto, `none` en la bienvenida y `content` en las demás, dejan cada pantalla como es hoy:

| Clave | Valores | Qué hace el valor |
|-------|---------|-------------------|
| `headerIcon.intro` | `none`, `inline` | `inline`: un ícono en un círculo del color primario antes del encabezado, con `intro.header.reminder` como línea pequeña sobre `intro.header.description`, y debajo un divisor en `theming.colors.*.iconAccent`. Debajo del divisor siguen `intro.title` e `intro.journey.lead` |
| `headerIcon.capture` | `content`, `above`, `inline` | `content`: la ilustración en la pantalla, sobre los consejos. `above`: la ilustración del documento (la tuya de `branding.illustrations.captureIntro` o la de por defecto) sobre el título, a su propio tamaño hasta 96px. `inline`: tu ilustración a tamaño de ícono antes del texto del título, o un ícono pequeño de documento en el color del título cuando la URL está vacía |
| `headerIcon.liveness` | `content`, `above`, `inline` | Lo mismo para la pantalla de la selfie, con `branding.illustrations.livenessIntro` y un ícono de rostro. Dónde ubican `above` y `content` la ilustración horizontalmente es `branding.illustrations.<place>.position` |

En la bienvenida con `inline`, un `intro.title` vacío deja solo el lead debajo del divisor, porque el encabezado ya muestra `intro.header.description`. `ui.hideIntroHeader` quita el encabezado y el lead, nunca `intro.title`. En las pantallas de documento y selfie el gráfico lo ubica `branding.illustrations.<place>.position`, y la guía narrada nunca lo muestra. Con `inline`, tu ilustración se dibuja a tamaño de ícono, o el ícono propio del SDK cuando la URL está vacía. Los textos son las mismas claves en cualquier ubicación.

```javascript
sdk.setConfig({
  ui: {
    headerIcon: { intro: 'inline', capture: 'above', liveness: 'inline' },
    lists: { variant: 'unordered' },
  },
  texts: {
    es: {
      intro: {
        title: 'Te damos la bienvenida',
        header: { reminder: 'Antes de empezar', description: 'Verifiquemos tu identidad' },
      },
    },
  },
});
```

## Listas de consejos

`ui.lists.variant` define cómo se muestra cada lista de consejos: la preparación de la bienvenida, el documento y la selfie, las listas de revisión de la foto, los consejos mientras el SDK espera y los consejos de las pantallas de rechazo y error.

| Valor | Cómo se ven los consejos |
|-------|--------------------------|
| `ordered-styled` | Cada consejo empieza con su número en un recuadro de color suave |
| `unordered-styled` | Cada consejo empieza con un punto en el mismo recuadro |
| `ordered-simple` | Una lista numerada convencional |
| `unordered-simple` | Una lista con viñetas convencional |

Sin definirlo, cada lista toma el aspecto de su pantalla: `ordered-styled` en la bienvenida, la preparación y la revisión, `unordered-styled` en las pantallas de carga, rechazo y error. Un valor que definas se aplica a todas las listas de consejos. Todas las variantes conservan las descripciones de los consejos. Las listas de pasos, como los pasos del permiso de cámara y lo que sigue, siguen numeradas: solo su estilo (recuadros o simple) sigue la variante. Los recuadros usan `theming.colors.*.primary`; las marcas simples usan `theming.colors.*.iconAccent`, que coincide con `text` hasta que lo configures. `ordered` y `unordered`, los nombres anteriores, se leen como `ordered-simple` y `unordered-simple`.

```javascript
sdk.setConfig({
  ui: { lists: { variant: 'ordered' } },
});
```

## Textos y locales

El atributo `locale` (o parámetro de URL) selecciona qué textos se muestran. El SDK incluye sus textos en español (`es`). Los textos de otros locales, como `en` o `pt`, vienen de la configuración de tu contrato o de `setConfig({ texts })`. Cualquier string que falte para el locale seleccionado se muestra en español.

Los textos se agrupan por locale y namespace: `texts.<locale>.<namespace>.<key>`. Los namespaces están listados en la [referencia de API](api.md#texts). Edítalos en el Dashboard. Para cambiar un string en una página:

```javascript
sdk.setConfig({
  texts: {
    en: {
      intro: { title: 'Verify your identity' },
    },
  },
});
```

La frase que se muestra cuando el startup falla también es un texto (`errors.startup`). Sobrescríbela antes de que el elemento inicie. Ver [Troubleshooting](troubleshooting.md#fallas-de-startup).

### Pantalla de bienvenida

La pantalla de bienvenida anticipa la verificación: una lista numerada de lo que hará la persona, construida a partir de los pasos que ejecuta tu contrato, y un panel corto de "antes de empezar". Los textos son:

| Clave | Qué es |
|-------|--------|
| `intro.title` | El título de la pantalla. Por defecto "Verifica tu identidad". `ui.hideIntroHeader` no lo oculta. Configúralo como cadena vacía para usar `intro.header.description` como título |
| `intro.header.description` | El título del encabezado, que se muestra junto con `intro.journey.lead` como un grupo bajo el título. Por defecto "Antes de comenzar". No se muestra cuando repite `intro.title` |
| `intro.journey.lead` | El subtítulo del encabezado, bajo su título y sobre la lista |
| `intro.journey.document.title`, `.description` | Se muestra cuando el flujo incluye los pasos del documento |
| `intro.journey.selfie.title`, `.description` | Se muestra cuando el flujo incluye la selfie |
| `intro.journey.confirmation.title` | La línea de cierre bajo la lista, sobre la revisión final. Se muestra cuando el flujo incluye el resultado |
| `intro.prepare.title` | Encabezado del panel |
| `intro.prepare.items.document.title` | Se muestra cuando el flujo incluye los pasos del documento |
| `intro.prepare.items.lighting.title` | Se muestra cuando el flujo incluye la captura del documento o la selfie |
| `intro.prepare.items.camera.title` | Se muestra cuando el flujo incluye la captura del documento o la selfie. Avisa que se pedirá acceso a la cámara |

Una descripción vacía no se muestra.

Las pantallas del documento y de la selfie abren con su propia lista corta de consejos para esa foto. Cada consejo tiene una etiqueta y una línea más corta debajo:

| Clave | Qué es |
|-------|--------|
| `capture.intro.prepare.title`, `liveness.intro.prepare.title` | Línea sobre la lista |
| `capture.intro.prepare.items.original`, `.uncovered`, `.reflections` (`.title`, `.description`) | Consejos del documento |
| `liveness.intro.prepare.items.uncovered`, `.lighting`, `.camera` (`.title`, `.description`) | Consejos de la selfie |

Las tres pantallas usan las mismas claves bajo `prepare`: un `title` e `items` con clave. Un encabezado, una etiqueta o una línea inferior vacíos no se muestran. Un consejo sin etiqueta no se muestra.

### Términos de tratamiento de datos

Si el paso de términos de tratamiento de datos se ejecuta depende de la configuración de tu contrato. `ui.atdpVariant` solo elige cómo se muestran:

| `ui.atdpVariant` | En el paso | Política completa |
|------------------|------------|-------------------|
| `inline` (default, también si se omite) | `atdp.policy`, con scroll | En el paso |
| `modal` | `atdp.shortPolicy` | En un diálogo, abierto desde un enlace `#atdp` del texto corto |

Los dos textos son markdown. En `atdp.shortPolicy`, escribe el enlace que abre el diálogo como `[aviso de privacidad](#atdp)`; nunca cambia la URL de la página.

```js
sdk.setConfig({
  ui: { atdpVariant: 'modal' },
  texts: {
    es: {
      atdp: {
        shortPolicy: 'Para continuar, autoriza el tratamiento de tus datos según nuestro [aviso de privacidad](#atdp).',
        policy: '## Aviso de privacidad\n\n...',
      },
    },
  },
});
```

Cualquier otro enlace en esos textos (`https://`, `mailto:`, `tel:`, una dirección web o de correo escrita tal cual) se abre en una pestaña o ventana nueva, nunca en la página que ejecuta la verificación. Los demás tipos de enlace se muestran como texto.

`atdp.markdown` es el nombre anterior de `atdp.policy` y se sigue leyendo como `atdp.policy`. Si se envían los dos, se usa `atdp.policy`.

### Títulos del documento y la selfie

El título de cada pantalla dice de qué trata. Una espera tiene un título de estado con una línea debajo, y una interrupción tiene un título de error. Ninguna pantalla hereda el título de la introducción.

| Pantalla | Título, subtítulo |
|----------|-------------------|
| Introducción del documento | `capture.title`, `capture.intro.subtitle` |
| Captura automática del documento | `capture.auto.title`, `capture.auto.subtitle` |
| Captura manual del documento | `capture.manualFront.title` o `capture.manualBack.title`, `capture.auto.subtitle` |
| Cámara iniciando, documento en revisión | `capture.autoCaptureLoading` y `capture.loadingDescription`; `capture.analyzing` y `capture.analyzingDescription` |
| Captura del documento interrumpida | `errors.title` (`errors.cameraDeniedTitle` cuando se niega la cámara) |
| Introducción de la selfie | `liveness.intro.title`, `liveness.intro.subtitle` |
| Cámara de la selfie | `liveness.capture.title`, `liveness.capture.subtitle` |
| Cámara de la selfie iniciando, selfie en revisión | `liveness.processing.title` y `.subtitle`; `liveness.review.validating` |
| Revisiones y rechazos | ver la tabla siguiente |

### Revisión y rechazo de la foto

Después de cada foto, la persona la revisa contra una lista corta de requisitos. Si la foto se rechaza, los mismos requisitos aparecen bajo una línea que introduce el siguiente intento.

| Clave | Qué es |
|-------|--------|
| `capture.review.title`, `.subtitle` | Encabezado de la revisión del documento |
| `liveness.review.title`, `.subtitle` | Encabezado de la revisión de la selfie |
| `liveness.review.validating` | Se muestra mientras se revisa la selfie |
| `capture.requirements.items.front`, `.legible`, `.reflections`, `.original` (`.title`, `.description`) | Requisitos del documento |
| `liveness.requirements.items.complete`, `.single`, `.sharp`, `.uncovered` (`.title`, `.description`) | Requisitos de la selfie |
| `capture.rejected.title`, `liveness.rejected.title` | Encabezado del rechazo. El motivo aparece debajo |
| `capture.rejected.retryTitle`, `liveness.rejected.retryTitle` | Línea sobre los requisitos en un rechazo |
| `capture.review.retake`, `.submit`; `liveness.recapture`, `liveness.confirm` | Botones de la revisión |
| `liveness.accessoryError.*` | Rechazo por accesorios: encabezado, la línea inicial y el nombre de cada accesorio |

Los requisitos son etiquetas con una línea más corta debajo de cada una. Cuando falta espacio, solo se muestran las etiquetas.

El encabezado de cada lista también la nombra para los lectores de pantalla, así que una lista no tiene una etiqueta accesible aparte.

### Pantallas de espera, error y resultado

Las pantallas de espera muestran una tarjeta de consejos bajo su título; las de error y resultado muestran qué hacer después. Cada tarjeta es una lista de textos: un `title` e `items` con clave, cada uno con su `title` y, donde se indica, una `description`. Un encabezado, una etiqueta o una línea vacíos no se muestran, y una tarjeta sin etiquetas no se muestra.

| Clave | Qué es |
|-------|--------|
| `capture.waitTips.items.document`, `.lighting` (`.title`) | Consejos mientras se prepara la cámara para el documento |
| `capture.loadingDescription` | Línea bajo el título de esa pantalla |
| `capture.analyzingDescription` | Línea bajo el título mientras se revisa la foto del documento |
| `liveness.waitTips.items.face`, `.lighting` (`.title`) | Consejos mientras se prepara la selfie. El título y la línea bajo él son `liveness.processing.title` y `.subtitle` |
| `result.waitTips.items.window`, `.connection` (`.title`) | Consejos mientras se envía la verificación |
| `result.next.items.review`, `.notify` (`.title`, `.description`) | Pasos numerados en la pantalla de éxito, bajo "qué sigue". No se muestran en los flujos de lectura de documento (OCR) |
| `result.retryTips.items.lighting`, `.frame`, `.connection` (`.title`) | Consejos en la pantalla de error, antes de reintentar |
| `errors.title` | Encabezado de una pantalla de error que no tiene uno propio |
| `errors.cameraDeniedTitle` | Encabezado de las pantallas que necesitan el permiso de la cámara |
| `errors.cameraHelp.items.settings`, `.allow` (`.title`, `.description`) | Pasos numerados para permitir la cámara en esas pantallas |
| `capture.viewGuide` | Botón que vuelve a la introducción del documento en la pantalla de cámara interrumpida. No se muestra con `ui.hideCaptureIntro` |
| `capture.guide.reviewing`, `liveness.guide.reviewing` | Texto del botón para empezar en las introducciones del documento y la selfie mientras suena la voz (`ui.showGuides`) y lo retiene. `{seconds}` se reemplaza por la cuenta regresiva; sin él, no se muestra la cuenta |
| `liveness.guide.distance` | Etiqueta de la ilustración de la introducción de la selfie |
| `capture.guide.mute`, `.unmute` y los mismos bajo `liveness.guide` | Nombres accesibles del botón de voz. `capture.guide.title`, `capture.guide.hint`, `liveness.guide.title`, `liveness.guide.hint`, `capture.guide.framed`, `capture.guide.close`, `liveness.guide.close` y `liveness.viewGuide` ya no se usan: el título de la introducción y su única línea son el encabezado de la tarjeta (`capture.title` y `capture.intro.subtitle`, `liveness.intro.title` y `.subtitle`). Una configuración que los envía sigue cargando |
| `documentType.passportSublabel`, `documentType.drivingLicenseSublabel` | Línea bajo las opciones de pasaporte y licencia de conducir. `documentType.nationalIdSublabel` es la de la identificación nacional |

El `title` de cada tarjeta es el encabezado pequeño dentro de ella (`capture.waitTips.title`, `result.next.title`, `errors.cameraHelp.title`, etc.).

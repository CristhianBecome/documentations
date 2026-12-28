# Cambiar un elemento haciendo clic en la vista previa

Haz clic en el botón, el campo, la tarjeta o cualquier otro elemento que quieras cambiar. Se abre el **Editor de elemento** con lo que se puede modificar de ese elemento.

1. En la lista de pasos, elige la pantalla.
2. Haz clic en el elemento. Lo que no tiene nada editable no responde al clic.
3. Se abre el editor junto a lo que seleccionaste.

![Editor de elemento abierto sobre el botón principal de la introducción](./assets/customization-element-editor.png)

### Qué muestra el editor

**Arriba** indica en qué paso estás y qué elemento seleccionaste, por si necesitas describírselo a soporte. Debajo hay etiquetas:

- **Textos**, **Tema**, **Componentes**, **UI** y **Branding** indican qué tipo de ajustes incluye.
- **Idioma: ES** indica el idioma del texto.
- **Compartido** aparece cuando el cambio afecta a más de un elemento.

Puedes ignorar la descripción breve y los **Detalles técnicos**: están pensados para soporte y vienen en inglés.

**El cuerpo** reúne los ajustes en secciones:

| Sección | Qué contiene |
|---|---|
| **Valor** | El contenido principal, normalmente un texto. |
| **Contenido** | Otros textos relacionados con el elemento. |
| **Apariencia** | Colores, tipo de letra, radios y sombras. |
| **Diseño** | Tamaños, alineaciones y densidad. |
| **Comportamiento** | Interruptores para mostrar u ocultar partes de la pantalla. |

Si una sección tiene muchas filas, muestra las primeras. **Ver N más** despliega el resto y **Ver menos** lo vuelve a plegar.

![Editor con la sección Apariencia desplegada](./assets/customization-editor-more.png)

> Los nombres de las filas (*Primary*, *Button size*…) vienen del sistema de verificación y están en inglés.

### Cambiar un valor

Haz clic en la fila que quieres modificar. Solo hay un campo abierto a la vez.

- **Un texto:** escríbelo y pulsa **Listo**.

  ![Texto editado en el panel](./assets/customization-editor-text-editing.png)

- **Un color:** haz clic en el círculo de color y elige el tono en el selector. También se muestra su código.
- **Una opción** (tamaño, radio, alineación, sombra, variante): haz clic en la fila y elige de la lista. Al elegir, el campo se cierra.

  ![Fila de radio abierta como lista de opciones](./assets/customization-editor-select.png)

- **Un interruptor** de **Comportamiento:** se activa o desactiva con un clic.

Para cerrar un campo sin elegir nada, pulsa **Escape**. Con **Escape** sin ningún campo abierto, se cierra el editor. También lo cierras con la **X**. Hacer clic fuera no lo cierra, así que puedes seguir seleccionando otros elementos.

### Mover y ajustar el editor

Arrastra su cabecera para moverlo. Para hacerlo más ancho, arrastra su borde derecho. Se abre junto a la vista previa, sin tapar el elemento, y no se mueve al seleccionar otro elemento; si lo mueves o lo ensanchas, se queda donde lo dejaste. Cambiar de paso no lo cierra.

### La tarjeta de cada pantalla

Haz clic en una zona vacía de la tarjeta, cerca de su borde, para abrir los ajustes generales de esa pantalla: sombra, radio, colores de fondo y de borde, densidad, tamaño del contenedor y alineaciones.

![Ajustes de la tarjeta de un paso](./assets/customization-editor-step-card.png)

### Hasta dónde llega cada cambio

| Si cambias… | Se aplica a… |
|---|---|
| El **texto** desde el editor | **Todos los idiomas** del contrato, aunque la etiqueta diga "Idioma: ES". |
| Un **color**, el **tipo de letra**, un **radio**, una **sombra**, la **densidad** o una **alineación** | Todo el flujo, no solo ese elemento. Por ejemplo, cambiar el color del texto desde un título lo cambia en todos los textos. |
| Algo marcado como **Compartido** | Todos los elementos que lo usan. |

![Editor de la barra de pasos, marcado como Compartido](./assets/customization-editor-shared-stepper.png)

*La barra de pasos es un elemento compartido: la variante y los colores valen para todas las pantallas.*

Como el editor escribe el texto en todos los idiomas a la vez, **no lo uses para traducir**. Si el contrato tiene más de un idioma, edita cada texto desde la pestaña **Textos**, que escribe solo en el idioma seleccionado. Con el panel desplegado, al hacer clic en un texto de la vista previa se abre directamente ahí.

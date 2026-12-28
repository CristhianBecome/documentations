# Logo, colores, tipografía y diseño

Las pestañas reúnen toda la configuración ordenada por tema. Úsalas para cambiar algo que no puedes seleccionar en la vista previa, o para revisar todos los valores a la vez. Lo que cambias en el editor aparece reflejado en la pestaña correspondiente.

Las listas de opciones muestran los valores tal como los define el sistema (por ejemplo `center`, `top`, `md`, `contained`).

### Branding

Aquí se configuran el **logo** y las **ilustraciones** que ve tu cliente.

![Pestaña Branding, con la configuración del logo](./assets/customization-tab-branding.png)

**Logo**

1. Pega la **URL de la imagen**. Debe ser un enlace público que abra sin iniciar sesión y, preferiblemente, que empiece por `https`. Si lo dejas vacío, no se muestra logo.
2. Escribe el **Texto alternativo**: es la descripción que leen los lectores de pantalla.
3. Ajusta **Tamaño**, **Posición**, **Fondo**, **Opacidad**, **Escala**, **Sombra** y **Radio**.

Encima de la URL se ve la imagen cargada. Si la imagen no carga, aparece un aviso en su lugar: revisa que el enlace sea correcto.

**Ilustraciones**

Debajo del logo hay un grupo por cada ilustración del flujo que puedes reemplazar por una imagen propia: la introducción del documento, la introducción de la selfie, el estado completado y la confirmación de cierre.

![Ilustraciones de la pestaña Branding](./assets/customization-tab-branding-illustrations.png)

1. Pega la **URL de la imagen**, con las mismas condiciones que el logo.
2. En las introducciones del documento y de la selfie, elige también la **Posición** (`left`, `center` o `right`).

Si dejas la URL vacía, el flujo muestra su ilustración por defecto.

También puedes hacer clic en la ilustración dentro de la vista previa (por ejemplo, en el paso **Captura**): el editor muestra la URL y la posición de esa ilustración.

![Editor de elemento abierto sobre la ilustración de la introducción del documento](./assets/customization-editor-illustration.png)

Las opciones de esta pestaña vienen del sistema de verificación: si incorpora una ilustración nueva, aparece aquí sin más cambios. Si el contrato tiene guardado un ajuste que esta versión ya no reconoce, se muestra con el aviso *no es parte de esta versión del SDK; se conserva tal cual* y no se pierde al guardar.

### Tema

La pestaña **Tema** se divide en tres partes: **Colores**, **Tipografía** y **Diseño**.

**Colores.** Hay dos paletas independientes, **Claro** y **Oscuro**. La vista previa muestra la que estás editando. Cambiar de paleta no cuenta como un cambio sin guardar.

![Tema, sección Colores](./assets/customization-tab-theme-colors.png)

Los colores están agrupados: Marca, Texto sobre la marca, Texto, Superficies, Bordes, Estados y Otros. Haz clic en un color para editarlo: escribe su código (por ejemplo `#07a8b8`) o elige el tono en la muestra. **Hacer transparente** deja el color sin relleno.

**Tipografía.** La familia de fuente, el tamaño base y la escala tipográfica.

![Tema, sección Tipografía](./assets/customization-tab-theme-typography.png)

**Diseño.** El estilo de apariencia, la densidad, el tamaño del contenedor, las esquinas de botones, campos, tarjetas y barra de pasos, el ancho y estilo de los bordes y las sombras.

![Tema, sección Diseño](./assets/customization-tab-theme-design.png)

### Componentes

Las opciones de cada pieza del flujo:

- **Botón:** tamaño, modo de ancho (y ancho personalizado, si lo eliges) y el estilo de los botones principal, secundario y terciario.
- **Campo de texto:** tamaño y estilo de la etiqueta.
- **Stepper (barra de pasos):** si se muestra, su variante y su tamaño.
- **Caja de error:** variante.
- **Botón de cerrar:** variante.

![Pestaña Componentes](./assets/customization-tab-components.png)

### UI

Cómo se coloca el contenido y cómo se comporta el flujo:

- **Contenido:** alineación horizontal y vertical. Según tu configuración, también el estilo de la autorización de datos y de las listas.
- **Botones de acción:** alineación y disposición.
- **Intro:** ocultar el paso de introducción o solo su encabezado, y ocultar la introducción de la captura o de la prueba de vida.
- **Ayudas visuales:** mostrar guías e iconos de estado.
- **Confirmaciones:** pedir confirmación antes de rechazar la autorización de datos o antes de cerrar el flujo.

![Pestaña UI](./assets/customization-tab-ui.png)

Algunas opciones solo aparecen si tu flujo las incluye. Si ocultas el paso de introducción, ya no podrás seleccionarlo en la vista previa: para volver a mostrarlo, usa esta pestaña.

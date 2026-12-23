# Cambiar textos

La pestaña **Textos** es la forma más cómoda de revisar y corregir todos los mensajes del flujo, y la única que permite trabajar **idioma por idioma**.

### Elegir idioma y paso

1. En **Idioma**, elige el idioma que quieres editar. El idioma base es `es`.
2. Elige qué textos ver:
   - **Pasos:** los textos de cada pantalla del flujo. Al cambiar de paso en la vista previa, la lista cambia con él.
   - **Globales:** los textos que se repiten en todo el flujo. Se dividen en tres grupos: `common` (botones y mensajes comunes), `errors` (errores) y `confirmation` (confirmaciones).

![Textos globales, con sus tres grupos](./assets/customization-texts-globals.png)

### Encontrar un texto

Cada lista indica cuántos textos tiene. Para localizar uno:

- Escribe en **Buscar texto o clave**. Busca tanto en el contenido como en el nombre interno del texto.
- Usa los filtros **Todos**, **Vacíos** y **Personalizados**. Cada uno muestra cuántos textos hay.

![Búsqueda de textos con los filtros Todos, Vacíos y Personalizados](./assets/customization-texts-search.png)

Los textos se agrupan en secciones que puedes plegar o desplegar. Un punto junto al nombre indica que ese texto ya está personalizado.

### Editar un texto

1. Haz clic en el texto de la lista. Se abre justo ahí.
2. Escribe el nuevo contenido. La vista previa cambia mientras escribes.
3. Revisa debajo cuántos caracteres tiene.

También puedes **hacer clic directamente en el texto de la vista previa**: el panel se abre en la pestaña **Textos** y deja el campo listo para escribir.

![Un título seleccionado en la vista previa y abierto en la pestaña Textos](./assets/customization-texts-from-preview.png)

Si te equivocas, pulsa **Deshacer** (aparece mientras el campo tiene cambios) para volver al valor anterior. Si vacías el campo, el sistema usa su texto por defecto, que se muestra como sugerencia dentro del campo.

Algunos textos son listas (por ejemplo, consejos). En ellos puedes escribir cada elemento, quitarlo con el botón de eliminar o añadir uno con **Agregar sugerencia**.

### Agregar un idioma

1. Pulsa el botón **+** junto al selector de idioma.
2. Escribe el código de dos letras (por ejemplo `en`, `fr` o `pt`) y pulsa **Agregar**.
3. Selecciona el idioma nuevo en la lista y escribe sus textos.

![Campo para escribir el código del idioma nuevo](./assets/customization-add-language.png)

El código debe coincidir con el idioma que usa tu integración al iniciar la verificación. Los textos que dejes vacíos se muestran en español. Los códigos con región, como `pt-br`, no se aceptan.

### Eliminar un idioma

Selecciona el idioma y pulsa el icono de papelera. Se pide confirmación y se borran todos los textos de ese idioma. El cambio no es definitivo hasta que pulses **Guardar**. El idioma base (`es`) no se puede eliminar.

# Guardar, actualizar, copiar, importar y exportar

Los botones están arriba a la derecha.

### Guardar

**Guardar** se activa en cuanto haces un cambio, sea desde el editor o desde una pestaña.

![Barra superior con Guardar activo tras un cambio](./assets/customization-header-dirty.png)

Al pulsarlo, la configuración se guarda en el contrato y desde ese momento es la que ven tus clientes. No hay borrador ni paso de publicación aparte.

![Aviso de configuración guardada](./assets/customization-save-toast.png)

Si algo falla, verás **No se pudo guardar la configuración**. Tus cambios siguen en pantalla y puedes volver a intentarlo.

Si intentas salir de la pantalla con cambios sin guardar, se te avisa antes de perderlos.

### Actualizar

**Actualizar** descarta lo que no hayas guardado y vuelve a cargar la configuración guardada del contrato. Si hay cambios pendientes, antes pide confirmación.

![Aviso al actualizar con cambios sin guardar](./assets/customization-refresh-confirm.png)

También sirve para ver cambios que otra persona haya guardado, porque la pantalla no se actualiza sola.

El editor de elementos no tiene **Deshacer**. Para volver atrás en un texto usa **Deshacer** en la pestaña **Textos**. Con cualquier otro valor, vuelve a poner el anterior a mano o pulsa **Actualizar** para descartar todo.

### Copiar desde

Úsalo para partir de la configuración de otro contrato de tu empresa, por ejemplo cuando varios contratos deben verse igual. Solo aparece si tienes más de un contrato.

1. Pulsa **Copiar desde**.
2. En **Contrato de origen**, abre la lista y elige el contrato.

   ![Ventana Copiar configuración de otro contrato](./assets/customization-copy-from.png)

   ![Lista de contratos de origen](./assets/customization-copy-from-list.png)

3. Pulsa **Copiar**.
4. Si tu contrato ya tiene una configuración distinta, se pregunta si quieres reemplazarla. Si el contrato de origen no tiene nada guardado, se avisa de que el contrato actual volverá a los valores por defecto.

La copia solo se aplica en el editor. Revisa el resultado y pulsa **Guardar** para confirmarla, o **Actualizar** para descartarla. Se copian las pestañas que puedes editar; el resto se queda como estaba.

### Importar / Exportar

**Importar / Exportar** abre una ventana con las dos acciones. Arriba indica el contrato al que afectan: el que tienes seleccionado.

![Ventana Importar y exportar configuración](./assets/customization-import-export.png)

**Exportar configuración** descarga un archivo con la configuración que ves en pantalla, incluidos los cambios sin guardar. El nombre del archivo lleva el número del contrato (por ejemplo `become-sdk-config-1001.json`). Sirve para entregarlo al equipo técnico que integra la verificación, o para guardar una copia y volver a importarla después.

**Importar configuración** carga un archivo exportado antes en el contrato seleccionado:

1. Pulsa **Importar configuración** y elige el archivo.
2. Se revisa el archivo completo antes de aplicar nada. Si todo está bien, se pide confirmación, porque el archivo reemplaza lo que estás editando.

   ![Confirmación antes de importar](./assets/customization-import-confirm.png)

3. Pulsa **Importar configuración**. El resultado aparece en la vista previa y en las pestañas.

   ![Aviso de configuración importada en el editor](./assets/customization-import-applied.png)

4. Revisa el resultado y pulsa **Guardar** para confirmarlo, o **Actualizar** para descartarlo.

Si el archivo no es válido, no se importa nada y la ventana explica por qué: no es una configuración, está vacío o trae ajustes que esta versión no acepta. En ese caso se listan los ajustes con problemas.

![Error al importar un archivo no compatible](./assets/customization-import-error.png)

Como en **Copiar desde**, solo se importan las pestañas que puedes editar; el resto se queda como estaba. **Importar configuración** solo aparece si puedes guardar.

> Cuando la barra no tiene sitio suficiente, **Copiar desde**, **Actualizar** e **Importar / Exportar** pasan al menú **Más acciones**.
>
> ![Menú Más acciones en una pantalla estrecha](./assets/customization-more-actions.png)

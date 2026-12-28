# 1. Permisos y pantallas del administrador de cliente

Como administrador de cliente puedes consultar las validaciones y revalidaciones de tu empresa, gestionar la prevención de fraude, consultar la analítica, personalizar el proceso de verificación y administrar la seguridad, los permisos y los avisos de tu empresa.

En la barra superior ves **Validaciones**, **Revalidaciones**, **Prevención de fraude**, **Analítica** y **Administración**. Dentro de **Administración** están **Personalización** y **Administración de la empresa**.

## Validaciones

En **Validaciones** ves el listado de validaciones de tu empresa. El icono del ojo, en la columna **Ver**, abre el detalle de la validación.

![Listado de Validaciones del administrador de cliente](./assets/verifications.png)

En el detalle encuentras la información básica, los indicadores de verificación y los archivos multimedia. Arriba a la derecha está el botón **Descargar**, que descarga la validación en PDF cuando tiene archivos disponibles.

![Detalle de una validación, con el botón Descargar arriba a la derecha](./assets/verification-detail.png)

| Permiso | Qué permite |
|---|---|
| `verifications.view` | Entrar a **Validaciones**. |
| `verifications.list` | Ver el listado de validaciones. |
| `verifications.detail` | Abrir el detalle de una validación. |
| `verifications.download_pdf` | Descargar una validación en PDF desde su detalle. |
| `verifications.export_pdf` | Exportar una validación en PDF. |
| `verifications.view_media` | Ver las imágenes de la validación. |
| `verifications.view_document_reasons` | Ver los motivos relacionados con el documento. |
| `verifications.view_gps` | Ver la ubicación GPS. |
| `verifications.view_ip` | Ver la validación de la dirección IP. |
| `verifications.view_user_agent` | Ver la información del dispositivo y del navegador. |
| `verifications.view_ocr` | Ver la validación de la lectura del documento. |
| `verifications.view_ubica` | Ver la información sociodemográfica. |
| `verifications.view_watchlist` | Ver las coincidencias en listas restrictivas. |
| `verifications.view_timeline` | Ver la línea de tiempo del proceso. |

### Información que depende del contrato con Become

Hay permisos cuya información depende del contrato con Become. Aunque tengas el permiso, esa información no aparece en el detalle de la validación si el contrato no la incluye.

En la imagen, el nombre de cada permiso está en la zona de la pantalla donde se vería su información.

![Detalle de una validación con el nombre de cada permiso en la zona donde se vería su información](./assets/verification-detail-permissions.png)

| Permiso | Información que depende del contrato con Become |
|---|---|
| `verifications.view_document_reasons` | Motivos relacionados con el documento, en **Indicadores de verificación**. |
| `verifications.view_gps` | **Ubicación GPS**. |
| `verifications.view_ip` | **Ubicación IP**. |
| `verifications.view_ocr` | **Validación OCR**. |
| `verifications.view_ubica` | **Información socio-demográfica**. |
| `verifications.view_watchlist` | **Lista de vigilancia**. |
| `revalidations.view` | **Revalidaciones de identidad**, dentro del detalle de la validación. |
| `revalidations.list` | Listado de la pantalla **Revalidaciones**. |

## Revalidaciones

En **Revalidaciones** ves las personas de tu empresa que vuelven a verificarse y el resultado de cada revalidación.

![Listado de Revalidaciones](./assets/revalidations.png)

| Permiso | Qué permite |
|---|---|
| `revalidations.view` | Entrar a **Revalidaciones**. |
| `revalidations.list` | Ver el listado de revalidaciones. |

## Prevención de fraude

En **Prevención de fraude** ves los documentos registrados. Arriba a la derecha está **Agregar documento**. Junto al nombre de la empresa está el interruptor **Mostrar inactivos**. En la columna **Acciones**, **Editar** cambia un registro y **Desactivar** lo quita de la lista de registros activos.

![Pantalla de Prevención de fraude, con Agregar documento, Mostrar inactivos, Editar y Desactivar](./assets/fraud-prevention.png)

Para desactivar un registro:

1. En la columna **Acciones**, pulsa **Desactivar** junto al registro.
2. En la ventana **Desactivar documento**, pulsa **Desactivar** para confirmar, o **Cancelar** para conservarlo activo.

El registro desactivado deja de aparecer en el listado. Para verlo, activa **Mostrar inactivos**.

| Permiso | Qué permite |
|---|---|
| `fraud_prevention.view` | Entrar a **Prevención de fraude**. |
| `fraud_prevention.list` | Ver el listado de prevención de fraude. |
| `fraud_prevention.show_inactive` | Mostrar los registros inactivos. |
| `fraud_prevention.create` | Agregar un registro. |
| `fraud_prevention.update` | Editar un registro. |
| `fraud_prevention.deactivate` | Desactivar un registro. |

## Analítica

En **Analítica** ves el total de validaciones de tu empresa, cuántas fueron aprobadas y rechazadas, y su evolución en el tiempo. La pestaña **Embudo y Fugas** muestra el avance por cada paso del proceso.

![Pantalla de Analítica, con las pestañas Visión General y Embudo y Fugas](./assets/analytics.png)

| Permiso | Qué permite |
|---|---|
| `analytics.view` | Entrar a **Analítica** y ver la visión general de tu empresa. |
| `analytics.view_funnel` | Ver la pestaña **Embudo y Fugas**. |

## Personalización

Para entrar, abre **Administración** y elige **Personalización**. Desde ahí cambias los textos, el logo, los colores y la presentación del flujo de verificación de cada contrato.

![Pantalla de Personalización, con la vista previa y las pestañas de ajustes a la derecha](./assets/customization.png)

| Permiso | Qué permite |
|---|---|
| `customization.view` | Entrar a **Personalización**. |
| `customization.save` | Guardar y restablecer la personalización. |
| `customization.section_texts` | Cambiar los textos. |
| `customization.section_branding` | Cambiar la marca. |
| `customization.section_theme` | Cambiar el tema. |
| `customization.section_components` | Cambiar los componentes. |
| `customization.section_ui` | Cambiar la presentación. |

## Administración de la empresa

Para entrar, abre **Administración** y elige **Administración de la empresa**.

### Seguridad

La pestaña **Seguridad** muestra los usuarios de tu empresa, si ya configuraron la verificación en dos pasos y si es obligatoria para ellos. En la columna **Acciones**, **Hacer MFA obligatorio** exige la verificación en dos pasos a ese usuario.

![Pestaña Seguridad, con el estado de la verificación en dos pasos de cada usuario](./assets/security.png)

### Permisos

La pestaña **Permisos** muestra los grupos de tu empresa. Aquí creas grupos, cambias sus permisos y agregas usuarios. Los pasos están en [Creación de grupos](creacion-de-grupos.md).

![Pestaña Permisos, con la lista de grupos](./assets/permissions.png)

### Avisos automáticos

La pestaña **Avisos automáticos** define, para cada contrato, a qué dirección se envía cada aviso y qué incluye. Los cambios se aplican al pulsar **Guardar avisos**.

![Pestaña Avisos automáticos, con la dirección del aviso y el botón Guardar avisos](./assets/notifications.png)

### Alertas de seguridad

La pestaña **Alertas de seguridad** muestra los correos que reciben un aviso cuando una transacción de tu compañía genera una alerta de seguridad. Puedes agregar hasta 10 correos. Los cambios se aplican al pulsar **Guardar**.

![Pestaña Alertas de seguridad, con los correos destinatarios y el botón Guardar](./assets/security-alerts.png)

### Permisos de Administración de la empresa

| Permiso | Qué permite |
|---|---|
| `client_admin.view` | Entrar a **Administración de la empresa**. |
| `client_admin.security` | Ver la pestaña **Seguridad**. |
| `client_admin.require_mfa` | Exigir la verificación en dos pasos a un usuario. |
| `client_admin.permissions` | Ver la pestaña **Permisos** y sus grupos. |
| `client_admin.edit_permissions` | Guardar permisos asignados directamente a un usuario. |
| `client_admin.manage_groups` | Crear y editar grupos. |
| `client_admin.assign_group_members` | Agregar o quitar usuarios de un grupo. |
| `client_admin.delete_group` | Eliminar un grupo. |
| `client_admin.notifications` | Ver la pestaña **Avisos automáticos**. |
| `client_admin.edit_notifications` | Guardar los avisos automáticos. |
| `client_admin.security_alert_emails` | Ver la pestaña **Alertas de seguridad**. |
| `client_admin.edit_security_alert_emails` | Guardar los destinatarios de las alertas de seguridad. |

# 4. Permisos que puedes asignar desde un grupo

Un grupo puede incluir los permisos que tienes como administrador de cliente. Si el grupo incluye permisos de administración, los usuarios regulares del grupo podrán usar esas funciones dentro de su empresa.

La columna **Necesita** indica el permiso del que depende cada uno. Al marcar un permiso, sus requisitos se marcan automáticamente.

## Validaciones

![Listado de Validaciones con el icono para abrir el detalle](./assets/verifications.png)

| Permiso | Qué permite | Necesita |
|---|---|---|
| `verifications.view` | Entrar a **Validaciones**. | — |
| `verifications.list` | Ver el listado de validaciones de la empresa. | `verifications.view` |
| `verifications.detail` | Abrir el detalle de una validación con el icono del ojo. | `verifications.list` |
| `verifications.download_pdf` | Descargar una validación en PDF desde el botón **Descargar** de su detalle. | `verifications.detail` |
| `verifications.export_pdf` | Exportar una validación en PDF. | `verifications.detail` |
| `verifications.view_media` | Ver las imágenes de la validación. | `verifications.detail` |
| `verifications.view_document_reasons` | Ver los motivos relacionados con el documento, cuando esa información está disponible para la empresa. | `verifications.detail` |
| `verifications.view_gps` | Ver la ubicación GPS de la validación. | `verifications.detail` |
| `verifications.view_ip` | Ver la validación de la dirección IP. | `verifications.detail` |
| `verifications.view_user_agent` | Ver la información del dispositivo y del navegador. | `verifications.detail` |
| `verifications.view_ocr` | Ver la validación de la lectura del documento. | `verifications.detail` |
| `verifications.view_ubica` | Ver la información sociodemográfica de la persona. | `verifications.detail` |
| `verifications.view_watchlist` | Ver el resumen y las coincidencias en listas restrictivas. | `verifications.detail` |
| `verifications.view_timeline` | Ver la línea de tiempo del proceso de verificación. | `verifications.detail` |

### Información que depende del contrato con Become

Hay permisos que puedes asignar desde un grupo cuya información depende del contrato con Become. Aunque el grupo incluya el permiso, esa información no aparece si el contrato no la incluye.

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

![Listado de Revalidaciones](./assets/revalidations.png)

| Permiso | Qué permite | Necesita |
|---|---|---|
| `revalidations.view` | Entrar a **Revalidaciones** y ver las revalidaciones en el detalle de una validación. | — |
| `revalidations.list` | Ver el listado de revalidaciones. | `revalidations.view` |

## Prevención de fraude

![Prevención de fraude, con Agregar documento, Mostrar inactivos, Editar y Desactivar](./assets/fraud-prevention.png)

| Permiso | Qué permite | Necesita |
|---|---|---|
| `fraud_prevention.view` | Entrar a **Prevención de fraude**. | — |
| `fraud_prevention.list` | Ver el listado de registros de prevención de fraude. | `fraud_prevention.view` |
| `fraud_prevention.show_inactive` | Mostrar también los registros inactivos con el interruptor **Mostrar inactivos**. | `fraud_prevention.list` |
| `fraud_prevention.create` | Agregar un registro con **Agregar documento**. | `fraud_prevention.list` |
| `fraud_prevention.update` | Editar un registro con **Editar**. | `fraud_prevention.list` |
| `fraud_prevention.deactivate` | Desactivar un registro con **Desactivar**, en la columna **Acciones**. | `fraud_prevention.list` |

En el grupo, estos permisos están en el módulo **Prevención de fraude**.

![Módulo Prevención de fraude de un grupo, con el permiso deactivate](./assets/group-module-fraud.png)

## Analítica

![Analítica, con las pestañas Visión General y Embudo y Fugas](./assets/analytics.png)

| Permiso | Qué permite | Necesita |
|---|---|---|
| `analytics.view` | Entrar a **Analítica** y ver la visión general de la empresa: total de validaciones, aprobación, rechazo y tendencias. | — |
| `analytics.view_funnel` | Ver la pestaña **Embudo y Fugas**, con el avance por cada paso, los abandonos y los reintentos. | `analytics.view` |

## Personalización

![Pantalla de Personalización](./assets/customization.png)

| Permiso | Qué permite | Necesita |
|---|---|---|
| `customization.view` | Entrar a **Personalización**, en el menú **Administración**. | — |
| `customization.save` | Guardar y restablecer la personalización. | `customization.view` |
| `customization.section_texts` | Cambiar los textos del proceso de verificación en la pestaña **Textos**. | `customization.view` |
| `customization.section_branding` | Cambiar la marca, como el logotipo, en la pestaña **Branding**. | `customization.view` |
| `customization.section_theme` | Cambiar los colores, la tipografía y el diseño en la pestaña **Tema**. | `customization.view` |
| `customization.section_components` | Cambiar componentes como botones, indicador de pasos y mensajes de error en la pestaña **Componentes**. | `customization.view` |
| `customization.section_ui` | Cambiar la presentación, la alineación, las ayudas visuales y las confirmaciones en la pestaña **UI**. | `customization.view` |

Para modificar y guardar una sección de **Personalización**, el grupo necesita `customization.view`, `customization.save` y el permiso de esa sección.

## Administración de la empresa

Estos permisos dan acceso a las pestañas de **Administración de la empresa**: **Seguridad**, **Permisos**, **Avisos automáticos** y **Alertas de seguridad**.

| Permiso | Qué permite | Necesita |
|---|---|---|
| `client_admin.view` | Entrar a **Administración de la empresa**, en el menú **Administración**. | — |
| `client_admin.security` | Ver la pestaña **Seguridad** y el estado de la verificación en dos pasos de los usuarios. | `client_admin.view` |
| `client_admin.require_mfa` | Exigir la verificación en dos pasos a un usuario de la empresa con **Hacer MFA obligatorio**. | `client_admin.security` |
| `client_admin.permissions` | Ver la pestaña **Permisos** y los grupos de la empresa. | `client_admin.view` |
| `client_admin.edit_permissions` | Guardar permisos asignados directamente a un usuario. | `client_admin.permissions` |
| `client_admin.manage_groups` | Crear grupos y cambiar su nombre, descripción y permisos. | `client_admin.permissions` |
| `client_admin.assign_group_members` | Agregar o quitar usuarios de un grupo. | `client_admin.permissions` |
| `client_admin.delete_group` | Eliminar un grupo. Sus miembros pierden los permisos de ese grupo. | `client_admin.permissions` |
| `client_admin.notifications` | Ver la pestaña **Avisos automáticos**. | `client_admin.view` |
| `client_admin.edit_notifications` | Guardar los avisos automáticos de un contrato. | `client_admin.notifications` |
| `client_admin.security_alert_emails` | Ver la pestaña **Alertas de seguridad** y sus destinatarios. | `client_admin.view` |
| `client_admin.edit_security_alert_emails` | Cambiar los destinatarios de las alertas de seguridad. | `client_admin.security_alert_emails` |

![Pestaña Seguridad, donde se exige la verificación en dos pasos](./assets/security.png)

Asigna los permisos de **Administración de la empresa** solo a las personas que deban administrar la seguridad, los permisos o los avisos de la empresa.

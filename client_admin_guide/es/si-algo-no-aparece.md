# 5. Si algo no aparece

Lo que cada persona ve en el panel depende de sus permisos. Si a un usuario le falta una sección o un botón, revisa los permisos de los grupos a los que pertenece.

| Qué ocurre | Qué revisar |
|---|---|
| Un usuario dejó de ver **Validaciones** o **Revalidaciones** después de entrar a un grupo | El grupo reemplaza sus permisos iniciales. Agrega al grupo los permisos de validaciones y revalidaciones que deba conservar. |
| Un usuario todavía no ve un cambio de permisos | Los cambios pueden tardar hasta 5 minutos en verse. El usuario puede cerrar sesión y volver a entrar para verlos antes. |
| Un usuario no aparece en la lista de usuarios de un grupo | Solo aparecen los usuarios regulares activos de tu empresa con acceso al panel. Tu propia cuenta no aparece. |
| No se puede crear un grupo con un nombre | Ese nombre ya lo usa otro grupo de la empresa, o lo usó un grupo eliminado. Elige otro nombre. El nombre admite hasta 80 caracteres. |
| Al guardar aparece que un permiso necesita otro | Falta un permiso del que depende el permiso seleccionado. Marca el permiso principal y vuelve a guardar. |
| Al quitar un permiso se desmarcan otros | Esos permisos dependían del que quitaste. Si los necesitas, vuelve a marcarlos junto con el permiso del que dependen. |
| No aparece **Nuevo grupo** o no se pueden cambiar los permisos de un grupo | Se necesita `client_admin.manage_groups`. |
| No se pueden cambiar los usuarios de un grupo | Se necesita `client_admin.assign_group_members`. |
| No aparece **Eliminar** | Se necesita `client_admin.delete_group`. |
| No aparece una pestaña de **Administración de la empresa** | Se necesita el permiso para ver esa pestaña: `client_admin.security`, `client_admin.permissions`, `client_admin.notifications` o `client_admin.security_alert_emails`. |
| Una pestaña se ve, pero no se pueden guardar sus cambios | Se necesita el permiso para editarla: `client_admin.require_mfa`, `client_admin.edit_notifications` o `client_admin.edit_security_alert_emails`. |
| En **Personalización** faltan pestañas o el botón **Guardar** | Se necesita el permiso de cada sección y `customization.save` para guardar. |
| El botón **Descargar** del detalle de una validación está desactivado | La validación no tiene archivos disponibles para descargar. |
| No aparecen los motivos relacionados con el documento | Esa información se muestra cuando está disponible para la empresa y el usuario tiene `verifications.view_document_reasons`. |
| No aparece la ubicación GPS, la ubicación IP, la validación OCR, la información socio-demográfica, la lista de vigilancia o las revalidaciones | Esa información depende del contrato con Become. Si el contrato no la incluye, no aparece aunque el usuario tenga el permiso correspondiente. |

# 2. Permisos y pantallas del usuario regular

El usuario regular puede consultar las validaciones y las revalidaciones de su empresa. Mientras no pertenezca a ningún grupo, conserva estos permisos iniciales.

En la barra superior, el usuario regular ve **Validaciones** y **Revalidaciones**.

## Validaciones

El usuario regular ve el listado de validaciones de la empresa y puede abrir el detalle de cada una con el icono del ojo.

![Listado de Validaciones visto por un usuario regular](./assets/user-verifications.png)

Desde el detalle puede descargar la validación en PDF con el botón **Descargar**, cuando tiene archivos disponibles.

![Detalle de una validación visto por un usuario regular](./assets/user-verification-detail.png)

Hay permisos cuya información depende del contrato con Become. Aunque el usuario regular tenga el permiso, esa información no aparece si el contrato no la incluye.

En la imagen, el nombre de cada permiso está en la zona de la pantalla donde se vería su información.

![Detalle de una validación visto por un usuario regular, con el nombre de cada permiso en la zona donde se vería su información](./assets/user-verification-detail-permissions.png)

| Permiso | Información que depende del contrato con Become |
|---|---|
| `verifications.view_gps` | **Ubicación GPS**. |
| `verifications.view_ip` | **Ubicación IP**. |
| `verifications.view_ocr` | **Validación OCR**. |
| `verifications.view_ubica` | **Información socio-demográfica**. |
| `verifications.view_watchlist` | **Lista de vigilancia**. |
| `revalidations.view` | **Revalidaciones de identidad**, dentro del detalle de la validación. |
| `revalidations.list` | Listado de la pantalla **Revalidaciones**. |

## Revalidaciones

El usuario regular también puede consultar el listado de revalidaciones de la empresa.

![Listado de Revalidaciones visto por un usuario regular](./assets/user-revalidations.png)

## Permisos iniciales

| Permiso | Qué permite |
|---|---|
| `verifications.view` | Entrar a **Validaciones**. |
| `verifications.list` | Ver el listado de validaciones. |
| `verifications.detail` | Abrir el detalle de una validación. |
| `verifications.download_pdf` | Descargar una validación en PDF desde su detalle. |
| `verifications.export_pdf` | Exportar una validación en PDF. |
| `verifications.view_media` | Ver las imágenes de la validación. |
| `verifications.view_gps` | Ver la ubicación GPS. |
| `verifications.view_ip` | Ver la validación de la dirección IP. |
| `verifications.view_user_agent` | Ver la información del dispositivo y del navegador. |
| `verifications.view_ocr` | Ver la validación de la lectura del documento. |
| `verifications.view_ubica` | Ver la información sociodemográfica. |
| `verifications.view_watchlist` | Ver las coincidencias en listas restrictivas. |
| `verifications.view_timeline` | Ver la línea de tiempo del proceso. |
| `revalidations.view` | Entrar a **Revalidaciones**. |
| `revalidations.list` | Ver el listado de revalidaciones. |

Con estos permisos iniciales, el usuario regular no tiene acceso a **Prevención de fraude**, **Analítica**, **Personalización** ni **Administración de la empresa**. Tampoco puede ver los motivos relacionados con el documento.

Puedes otorgarle esos permisos mediante un grupo. Consulta [Creación de grupos](creacion-de-grupos.md) y [Permisos que puedes asignar desde un grupo](permisos-de-grupo.md).

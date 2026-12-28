# 3. Creación de grupos

Un grupo reúne permisos y se los entrega a los usuarios que pertenecen a él. Así, varias personas reciben el mismo conjunto de permisos.

## Ver los grupos

1. En la barra superior, abre **Administración** y elige **Administración de la empresa**.
2. Entra en la pestaña **Permisos**.

Cada grupo muestra su nombre, su descripción, cuántos permisos tiene y cuántos usuarios pertenecen a él. A la derecha de cada grupo están **Configurar** y **Eliminar**.

![Pestaña Permisos con los grupos de la empresa](./assets/permissions.png)

Pulsa **Mostrar usuarios** debajo de un grupo para ver quiénes pertenecen a él sin abrirlo.

![Lista de grupos con los usuarios de un grupo desplegados](./assets/permissions-users.png)

## Crear un grupo

1. En la pestaña **Permisos**, pulsa **Nuevo grupo**.
2. Escribe el **Nombre**. Es obligatorio, admite hasta 80 caracteres y no puede repetir el nombre de otro grupo de la empresa, aunque ese grupo se haya eliminado.
3. Si lo deseas, escribe una **Descripción**, de hasta 255 caracteres.
4. Marca los permisos del grupo. La lista muestra solo los permisos que tu cuenta puede asignar.
5. Pulsa **Crear grupo**.

![Formulario Nuevo grupo con el nombre, la descripción y la lista de módulos](./assets/group-new.png)

> Primero se crea el grupo. Después podrás agregar sus usuarios.

Para elegir permisos:

1. En la columna **Módulos**, haz clic en el módulo que quieres revisar. Por ejemplo, **Validaciones**.
2. Marca la casilla de cada permiso que quieres incluir. Para incluir todos los permisos del módulo, marca **Seleccionar todos**.
3. Para encontrar un permiso concreto, escribe su nombre o parte de su descripción en **Buscar un permiso…**. Debajo de cada permiso aparece una frase que explica qué permite.
4. Activa **Solo seleccionados** para revisar únicamente los permisos que ya marcaste.

La casilla junto a cada módulo en la columna **Módulos** también marca o desmarca todos sus permisos.

![Módulo Validaciones seleccionado, con la lista de sus permisos](./assets/group-module-verifications.png)

## Permisos que dependen de otros

Algunos permisos necesitan otros para funcionar. Por ejemplo, descargar una validación en PDF requiere poder abrir su detalle.

- Al marcar un permiso, también se marcan los permisos que necesita.
- Al quitar un permiso, también se quitan los permisos que dependen de él.
- Haz clic en el nombre de un permiso para ver, en el panel **Relaciones**, qué permisos necesita y cuáles habilita.

En la imagen, al marcar `verifications.download_pdf`, también se seleccionaron `verifications.detail`, `verifications.list` y `verifications.view`. El aviso encima de la lista lo indica.

![Permiso download_pdf marcado, con sus requisitos seleccionados y el panel Relaciones](./assets/group-dependency.png)

La columna **Necesita** de [Permisos que puedes asignar desde un grupo](permisos-de-grupo.md) indica de qué permiso depende cada uno.

## Agregar usuarios al grupo

1. Después de crear el grupo, abre la pestaña **Usuarios**. En un grupo existente, entra con **Configurar** y abre la misma pestaña.
2. Marca a las personas que quieres agregar. Para encontrar a alguien, escribe en **Buscar**.
3. Para quitar a una persona del grupo, desmarca su casilla.
4. Pulsa **Guardar**.

![Pestaña Usuarios de un grupo, con dos usuarios marcados y otro disponible](./assets/group-users.png)

Debajo de un usuario aparece **También en** cuando pertenece además a otro grupo.

### Usuarios que pueden pertenecer a un grupo

- Se pueden agregar los usuarios regulares activos de la empresa que tienen acceso al panel.
- Tu propia cuenta no se puede agregar.
- Un usuario puede pertenecer a varios grupos y recibe los permisos de todos ellos.
- Los miembros inactivos se quitan del grupo al guardar los usuarios.

## Editar un grupo

1. En la pestaña **Permisos**, pulsa **Configurar** junto al grupo.
2. En la pestaña **Permisos** del grupo, cambia el nombre, la descripción o los permisos.
3. Pulsa **Guardar**. Para descartar los cambios, pulsa **Restablecer**.

![Grupo existente abierto en la pestaña Permisos](./assets/group-permissions.png)

## Eliminar un grupo

1. En la pestaña **Permisos**, pulsa **Eliminar** junto al grupo. También puedes usar **Eliminar** dentro del grupo, arriba a la derecha.
2. Revisa el aviso y pulsa **Eliminar** para confirmar, o **Cancelar** para conservar el grupo.

![Aviso de confirmación para eliminar un grupo](./assets/group-delete.png)

Al eliminar un grupo, sus miembros pierden los permisos que recibían de él.

Para crear y editar grupos se necesita `client_admin.manage_groups`. Para cambiar sus usuarios se necesita `client_admin.assign_group_members`. Para eliminarlos se necesita `client_admin.delete_group`.

## Cómo cambian los permisos del usuario

- **Sin grupo:** conserva los permisos iniciales de su rol.
- **Dentro de uno o más grupos:** tiene los permisos de esos grupos. Los permisos iniciales que no estén incluidos en sus grupos dejan de aplicarse. Incluye en el grupo los permisos iniciales que el usuario deba conservar.
- **Con permisos asignados directamente:** esos permisos se suman a los permisos de sus grupos.
- **Al salir de todos sus grupos:** recupera los permisos iniciales de su rol, junto con los permisos asignados directamente.

Los cambios de permisos se guardan al momento, pero cada usuario puede tardar hasta 5 minutos en verlos. Para verlos antes, puede cerrar sesión y volver a entrar.

## Qué tener en cuenta

- Un grupo solo puede incluir los permisos que tiene tu cuenta.
- Si un usuario de un grupo debe conservar el acceso a sus validaciones y revalidaciones, incluye esos permisos en el grupo.
- El nombre de un grupo eliminado no se puede volver a usar.
- Asigna los permisos de **Administración de la empresa** solo a las personas que deban administrar la seguridad, los permisos o los avisos de la empresa.

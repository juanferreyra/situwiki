---
title: Administracion Usuarios
description: 
published: true
date: 2026-12-02T18:07:31.106Z
tags: contraseña, usuario, perfil
editor: markdown
dateCreated: 2024-05-31T17:39:21.476Z
---

# Instructivo para Dar de Alta un Usuario

Este instructivo está diseñado para guiar al usuario final en el proceso de alta de un nuevo usuario en el sistema utilizando el módulo de administración. A continuación, se detallan los pasos necesarios para crear un usuario, agregarlo a un grupo de permisos y asignarle centros disponibles.

## Paso 1: Acceder al Panel de Administración

1. **Iniciar Sesión y acceder administración**:
    - En la barra superior se encuentra el acceso al panel
    	![acceso_administracion.png](/uer_group_guide/acceso_administracion.png)
		- El panel de administración de usuarios y grupos deberá tener los siguientes apartados
    ![panel_administracion.png](/uer_group_guide/panel_administracion.png)
    
## Paso 2: Crear un Nuevo Usuario

1. **Acceder a la Sección de Usuarios**:
    - En el panel de administración, haz clic en **Usuarios** bajo la sección **AUTENTICACIÓN SITU**.

2. **Añadir un Nuevo Usuario**:
    - Haz clic en +**Añadir usuario**.
    - Ingresa un **Nombre de usuario** y una **Contraseña** para el nuevo usuario. También debes seleccionar un centro asignado. Luego Haz clic en **Guardar y continuar**.
    ![alta_usuario_paso1.png](/uer_group_guide/alta_usuario_paso1.png)
    - En la siguiente pantalla completa los campos adicionales del formulario con la información del usuario (nombre completo, correo electrónico, etc.).
    ![alta_usuario_paso2.png](/uer_group_guide/alta_usuario_paso2.png)
    - Inicialmente la casilla **Activo** se encuentra marcada, este campo se utiliza para habilitar el usuario o inhabilitarlo si lo deseas en el futuro. Si deseas que el usuario tenga acceso al panel de administración, marca también **Es Staff** si aplica.
		![alta_usuario_paso3.png](/uer_group_guide/alta_usuario_paso3.png)
>Marcar solo Es Staff para usuarios con acceso a administración importante.
{.is-warning}


3. **Añadir Grupos de permisos**:
    - En la sección **Grupos** selecciona un grupo de la izquierda y muévelo hacia la derecha con las fechas disponibles.
   ![alta_usuario_paso4.png](/uer_group_guide/alta_usuario_paso4.png)

> El sistema cuenta con una serie de grupos predefinidos que luego son parametrizables segun cada requerimiento. Si desea modificar o dar de alta nuevos grupos, se puede hacer siguiendo los pasos del siguiente instructivo.
{.is-info}

4. **Añadir Permisos especificos**
    - Selecciona los permisos específicos que deseas otorgar al usuario. Los permisos pueden incluir acceso a diferentes módulos y funciones del sistema.

> Estos permisos son definidos por el sistema, lo cual no todos tienen un impacto especifico el una funcionalidad del mismo. Es recomendable utilizar siempre grupos ya que luego en mayor crecimiento de números de usuarios es imposible mantener permisos específicos para cada rol.
{.is-warning}

5. **Guardar el Usuario**:
    - Revisa la información del usuario para asegurarte de que todos los centros, grupos y permisos se han asignado correctamente.
    - Haz clic en **Guardar** para crear el usuario.

## Consejos Adicionales

- **Seguridad**: Asegúrate de que los permisos y accesos otorgados a los usuarios sean adecuados para sus roles y responsabilidades.
- **Documentación**: Mantén un registro de los usuarios creados y los permisos asignados para futuras referencias y auditorías.

¡Ahora el nuevo usuario está creado y listo para utilizar el sistema con los centros, grupos y permisos asignados!

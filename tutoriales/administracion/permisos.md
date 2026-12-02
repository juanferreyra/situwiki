---
title: Permisos y grupos
description: Qué permite cada permiso de SiTu y cómo asignarlos a los usuarios mediante grupos
published: true
date: 2026-12-02T18:08:10.066Z
tags: permisos, grupos, usuarios, administración
editor: markdown
dateCreated: 2025-09-25T15:19:57.826Z
---

# Permisos y grupos

Los **permisos** definen qué puede ver y hacer cada usuario en SiTu: por ejemplo, asignar turnos, atender pacientes o emitir recetas. Si a un usuario le falta un permiso, la opción correspondiente no le aparece en el menú o el sistema le muestra un aviso.

**Para quién es esta guía:** quienes administran los usuarios de SiTu en la institución.

## Grupos: la forma recomendada de asignar permisos

Un **grupo** reúne los permisos que necesita un rol, por ejemplo *Recepción*, *Médico de guardia* o *Estadística*. Al asignarle un grupo a un usuario, recibe todos los permisos de ese grupo.

> **Asigná permisos siempre a través de grupos**, no uno por uno a cada usuario. Si un rol necesita un permiso nuevo, lo agregás al grupo y todos sus usuarios lo reciben juntos.
{.is-info}

### Editar los permisos de un grupo

1. Ingresá al **panel de administración** desde el acceso de la barra superior (ver [Administración de usuarios](/tutoriales/administracion/usuarios)).
2. Entrá en **Grupos** y hacé clic en el grupo que querés modificar, o en **Añadir grupo** para crear uno nuevo.

   <!-- CAPTURA: listado de grupos en el panel de administración -->

3. En **Permisos** vas a ver dos listas: a la izquierda los **disponibles** y a la derecha los **elegidos**.
4. Escribí una palabra en el **filtro** de la lista de la izquierda para encontrar el permiso, por ejemplo *receta*, *turno* o *IA*. Usá los nombres de la columna *"Buscalo como"* de las tablas de abajo.
5. Seleccioná el permiso y pasalo a la derecha con la flecha.

   <!-- CAPTURA: selector de permisos del grupo con el filtro y las flechas -->

6. Hacé clic en **Guardar**.

Los cambios se aplican a todos los usuarios del grupo. Cada usuario tiene que **cerrar sesión y volver a ingresar** para ver las opciones nuevas.

### Cómo se ven los permisos en la lista

Cada permiso aparece con el formato `módulo | elemento | nombre`, por ejemplo:

- `turnos | turno | Puede asignar turno demanda`
- `prescripciones | receta | Can add receta`

Algunos nombres están en inglés porque los genera el sistema automáticamente. En esos casos, *Can view* significa "ver", *Can add* "crear", *Can change* "modificar" y *Can delete* "eliminar".

### Consultar qué hace un permiso

En el panel de administración, la sección **Permisos utilizables** lista los permisos que se usan en SiTu, con una **descripción de uso**. Podés buscar por palabra clave.

> En la ficha de un **usuario** solo aparecen los permisos utilizables. En los **grupos** aparece la lista completa, que incluye también permisos internos del sistema y los del sistema anterior (ver la última sección).
{.is-warning}

---

## Permisos por área

### Pacientes

| Qué permite | Buscalo como |
|---|---|
| Ver pacientes y su ficha | Can view Paciente |
| Dar de alta pacientes | Can add Paciente |
| Modificar los datos de un paciente | Can change Paciente |
| Ver las coberturas del paciente (también en turnos y recetas) | Can view Cobertura de paciente |
| Agregar coberturas al paciente | Can add Cobertura de paciente |
| Editar, marcar como principal o dar de baja una cobertura | Can change Cobertura de paciente |
| Ver los referentes (grupo familiar y contactos) | Can view Referente |
| Validar el correo electrónico del paciente | Puede validar email de la persona |
| Unificar dos fichas que corresponden al mismo paciente | Unificar Paciente |
| Ver datos clínicos del paciente | Puede ver datos clínicos del paciente |
| Cargar peso y altura | Can add peso · Can add altura |
| Cargar y modificar estudios de hematología | Can add Hematologia · Can change Hematologia |
| Editar antecedentes personales y familiares | Can change antecedentepaciente · Can change antecedentefamiliar |
| Ver, cargar y eliminar documentos clínicos | Can view / add / delete documentoclinico |
| Ver las entregas del programa Remediar | Can view Entrega Remediar |
| Ver, crear y editar formularios perinatales | Can view / add / change Formulario Perinatal |
| Selectores de domicilio y nacionalidad (país, provincia, partido, localidad) | Can view pais · provincia · partido · localidad |

> Los permisos de **país, provincia, partido y localidad** son necesarios para que funcionen los selectores de domicilio al cargar o editar un paciente. Incluilos en los grupos que dan de alta pacientes.
{.is-info}

### Turnos y agenda

| Qué permite | Buscalo como |
|---|---|
| Ver turnos | Can view turno |
| Asignar turnos programados | Puede asignar turno programado |
| Reservar turnos programados | Puede reservar turno programado |
| Confirmar turnos programados | Puede confirmar turno programado |
| Ver el listado de turnos reservados | Ver lista de turnos reservados |
| Asignar turnos por demanda espontánea | Puede asignar turno demanda |
| Cancelar turnos asignados o reservados | Puede cancelar un turno |
| Eliminar turnos | Can delete turno |
| Asignar pacientes a un grupo o taller | Puede asignar turno grupo |
| Confirmar la asistencia a un grupo o taller | Puede confirmar asistencia a grupo |
| Registrar la atención de un grupo o taller | Puede registrar atención de grupo |
| Ver, crear, editar y eliminar consultorios | Can view / add / change / delete consultorio |
| Administrar feriados en la agenda de ausencias | Administrar Feriados |
| Ver, crear, editar y eliminar pantallas de llamado (turnero) | Can view / add / change / delete Pantalla de llamados |

### Atención de pacientes

| Qué permite | Buscalo como |
|---|---|
| Ver la lista de atenciones por demanda | Puede ver lista atencion demanda |
| Ver la lista de atenciones programadas | Puede ver lista atencion programados |
| Ver las atenciones realizadas | Can view atencion |
| Editar el formulario de atención por demanda | Can change demanda |
| Pegar texto en las evoluciones (demanda e internación). Sin este permiso, el pegado está bloqueado. Pensado para médicos que tratan patologías prolongadas. | Puede pegar texto en la evolución |

### Recetas electrónicas

| Qué permite | Buscalo como |
|---|---|
| Emitir recetas desde la atención | Can add receta |
| Ver las recetas emitidas | Can view receta |
| Reintentar el envío de una receta con error | Puede reenviar recetas a Recentral |

Para emitir recetas se necesitan los permisos **Can add receta** y **Can view receta**. Ver [Recetas electrónicas](/tutoriales/atencion-pacientes/recetas-electronicas).

### Internación

| Qué permite | Buscalo como |
|---|---|
| Ver el Tablero de Internación | Can view internacion |
| Mover internaciones entre columnas del tablero. Sin este permiso, el tablero es de solo lectura. | Puede mover internaciones entre estados del tablero |
| Ver, editar formularios de internación | Can view forminternacion · Can change forminternacion |
| Editar y eliminar observaciones (evoluciones) | Can change / delete forminternacionobservaciones |
| Editar y eliminar el egreso | Can change / delete forminternacionegreso |
| Eliminar estudios, laboratorios y exámenes físicos | Can delete forminternacionestudios · forminternacionlaboratorios · forminternacionexamenfisico |
| Ver, crear y eliminar indicaciones médicas | Can view / add / delete indicacion |
| Ver, cargar y eliminar la epicrisis | Can view / add / delete epicrisis |
| Generar auditorías de internación | Can add auditoriainternacion |
| Ver, crear, editar y eliminar camas | Can view / add / change / delete Cama |

### Inteligencia artificial

| Qué permite | Buscalo como |
|---|---|
| Hacer consultas a la IA desde la atención | Puede usar la IA de consulta en atención |
| Seguir consultando después del límite por atención (supervisores) | Puede superar el límite de consultas de IA por atención |
| Usar el botón *Reescribir con IA* en las evoluciones de internación | Puede usar la IA de asistencia de evolución en internación |
| Usar el botón *Generar con IA* en la epicrisis | Puede usar la IA de asistencia de epicrisis en internación |

Ver [Inteligencia artificial en SiTu](/tutoriales/inteligencia-artificial/introduccion).

### Reportes y tableros

| Qué permite | Buscalo como |
|---|---|
| Tablero de ocupación de internación | Puede ver dashboard de ocupación de internación |
| Tablero de giro cama | Puede ver el dashboard de Giro Cama |
| Tablero de turnos por centro del día | Puede ver dashboard de turnos por centro (hoy) |
| Tablero de tiempos de espera | Puede ver dashboard de tiempos de espera |
| Tablero de consumo por obra social | Puede ver dashboard de consumo por obra social |
| Reporte de turnos emitidos por grupo etario | Resumen mensual de pacientes con turnos emitidos por edad |
| Reporte mensual de turnos y de turnos atendidos | Consulta mensual de turnos · Consulta mensual de turnos atendidos |
| Hoja 2 (demanda y programados) | Consulta hoja 2 demanda · Consulta hoja 2 programados |
| Hoja 2.1 por especialidad y por subespecialidad | Consulta mensual hoja 2.1 especialidad · subespecialidad |
| Censo de internación (mensual y de todos los centros) | Consulta internacion censo mensual · Consulta internacion censo general |
| Días de estada e ingresos y egresos de internación | Consulta internacion dias estada · Consulta internacion por ingresos y egresos |
| Medicación utilizada en internaciones | Consulta de medicación utilizada en internaciones |

### Administración y catálogos

| Qué permite | Buscalo como |
|---|---|
| Ver el catálogo de coberturas | Can view Cobertura (sin "de paciente") |
| Validar, unificar y vincular coberturas del catálogo | Can change Cobertura (sin "de paciente") |
| Ver, crear, actualizar y eliminar especialidades | Can view / add / update / delete Especialidad |
| Ver subespecialidades | Can view Subespecialidad |
| Ver, crear, editar y eliminar medicamentos del vademécum | Can view / add / change / delete medicamento |
| Ver, crear y editar departamentos y remitos de archivo | Departamento de archivo · Remito de Archivo |
| Ver y ejecutar procesos automáticos | Can view Proceso automático · Can change Proceso automático |
| Ver el acceso al panel de administración | Puede ver el icono/link para ingresar al admin |

### Permisos técnicos

Los permisos de **API** (*Can Access to API safe requests*, *Can Access to API not safe requests*, *Can view API docs*) y *Can add turno* son para integraciones con otros sistemas. **No los asignes a usuarios comunes**; consultá con el soporte de SiTu si los necesitás.

---

## Permisos del sistema anterior

Algunas pantallas todavía usan permisos del sistema anterior. Aparecen en la lista de permisos de los **grupos** con nombres en mayúsculas o en español:

| Qué permite | Buscalo como |
|---|---|
| Entrar al módulo de internación | Visualizar Internacion |
| Ver la lista de internaciones | Ver Lista de internaciones |
| Internar un paciente | Internar Paciente |
| Internar con una fecha anterior (regularizar datos) | Internacion con fecha historica |
| Cerrar formularios de internación | Cerrar Formulario |
| Controlar formularios cargados por otros usuarios | Controlar Formulario |
| Administrar camas de internación | Alta, Baja y Modificacion de Camas Internacion |
| Atender turnos por demanda | Atender Turno Demanda |
| Atender turnos programados | Atender Turno Programado |
| Ver, crear, editar y eliminar pantallas de llamado | Ver / Alta / Editar / Eliminar Pantallas de llamados |
| Cargar notas (post-it) generales | Ingresar Postit general |
| Unificar pacientes | Unificar Paciente |

---

## Ejemplo de grupos

Una forma habitual de organizar los grupos (adaptala a tu institución):

| Grupo | Permisos principales |
|---|---|
| **Recepción** | Pacientes (ver, crear, modificar, coberturas, selectores de domicilio), turnos (asignar, reservar, confirmar, cancelar, demanda). |
| **Médico ambulatorio** | Ver pacientes y datos clínicos, listas de atención, atender demanda y programados, editar demanda, recetas, IA de consulta. |
| **Médico de internación** | Módulo de internación, formularios, indicaciones, epicrisis, IA de evolución y de epicrisis, IA de consulta. |
| **Supervisor** | Lo del médico más: superar el límite de IA, controlar y cerrar formularios, reenviar recetas. |
| **Estadística** | Reportes y tableros. |
| **Administración** | Catálogo de coberturas, especialidades, consultorios, feriados, camas, pantallas de llamado. |

## Problemas frecuentes

| Situación | Qué hacer |
|---|---|
| Le asigné un permiso a un usuario pero no ve la opción | Pedile que cierre sesión y vuelva a ingresar. Verificá también que tenga asignado el **centro** donde trabaja. |
| No encuentro un permiso en la ficha del usuario | En el usuario solo aparecen los permisos utilizables. Buscalo en el **grupo**, donde aparece la lista completa. |
| Un usuario no ve la sección **Prescripciones** en la atención | Le faltan *Can add receta* y *Can view receta*, o la receta electrónica no está activada en la institución. |
| No funcionan los selectores de provincia o localidad al cargar un paciente | Agregá al grupo los permisos *Can view* de país, provincia, partido y localidad. |
| Como integrante del grupo *Gestor Usuarios*, no puedo editar a ciertos usuarios ni asignar algunos grupos | Es intencional: ese grupo no puede modificar a otros gestores ni asignar grupos reservados a administradores. Pedíselo a un administrador general. |

---

**Ver también:** [Administración de usuarios](/tutoriales/administracion/usuarios)

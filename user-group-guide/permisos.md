---
title: Permisos en Situ
description: 
published: true
date: 2025-09-25T15:29:27.276Z
tags: 
editor: markdown
dateCreated: 2025-09-25T15:19:57.826Z
---

# Permisos en Situ


## Cómo leer este documento

- **Código**: identificador técnico del permiso dentro de Django.
- **Nombre visible**: texto que muestra el panel de administración (cuando existe uno definido). Para permisos estándar
  indicamos que provienen del comportamiento automático de Django.
- **¿Qué permite?**: explicación orientada a usuarios finales. Describe qué operaciones puede ejecutar la persona dentro de SiTu
  cuando tiene el permiso.

## Gestión de usuarios y centros de atención

| Código | Nombre visible | ¿Qué permite? |
| --- | --- | --- |
| `add_user` | Permiso estándar: agregar usuario | Autoriza la creación de cuentas de usuario desde el administrador de Django. |
| `change_user` | Permiso estándar: cambiar usuario | Permite editar datos de usuarios existentes (nombre, contraseña, perfiles, etc.). |
| `view_user` | Permiso estándar: ver usuario | Habilita la consulta del listado y detalle de usuarios sin poder modificarlos. |
| `add_centrousuario` | Permiso estándar: agregar centro usuario | Permite asociar un usuario a un centro de atención. |
| `change_centrousuario` | Permiso estándar: cambiar centro usuario | Habilita la modificación de asignaciones entre usuarios y centros. |
| `view_centrousuario` | Permiso estándar: ver centro usuario | Permite revisar qué centros tiene asignado cada usuario. |
| `delete_centrousuario` | Permiso estándar: eliminar centro usuario | Autoriza eliminar la relación entre un usuario y un centro. |
| `can_view_admin_icon` | Puede ver el icono/link para ingresar al admin | Muestra en la interfaz el acceso al panel de administración de Django. |

## Profesionales, especialidades y recursos físicos

| Código | Nombre visible | ¿Qué permite? |
| --- | --- | --- |
| `add_profesional` | Permiso estándar: agregar profesional | Permite dar de alta profesionales de salud. |
| `change_profesional` | Permiso estándar: cambiar profesional | Autoriza actualizar datos de profesionales. |
| `view_profesional` | Permiso estándar: ver profesional | Permite consultar el padrón de profesionales. |
| `delete_profesional` | Permiso estándar: eliminar profesional | Habilita desactivar/eliminar registros de profesionales. |
| `add_especialidad` | Permiso estándar: agregar especialidad | Permite crear nuevas especialidades médicas. |
| `change_especialidad` | Permiso estándar: cambiar especialidad | Autoriza editar especialidades. |
| `view_especialidad` | Permiso estándar: ver especialidad | Permite consultar el catálogo de especialidades. |
| `delete_especialidad` | Permiso estándar: eliminar especialidad | Permite borrar especialidades que ya no se utilizan. |
| `add_subespecialidad` | Permiso estándar: agregar subespecialidad | Autoriza crear subespecialidades. |
| `change_subespecialidad` | Permiso estándar: cambiar subespecialidad | Permite modificar subespecialidades existentes. |
| `view_subespecialidad` | Permiso estándar: ver subespecialidad | Habilita la consulta de subespecialidades. |
| `delete_subespecialidad` | Permiso estándar: eliminar subespecialidad | Permite suprimir subespecialidades. |
| `add_consultorio` | Permiso estándar: agregar consultorio | Permite incorporar consultorios o boxes al sistema. |
| `change_consultorio` | Permiso estándar: cambiar consultorio | Autoriza editar datos de consultorios (número, centro asociado, etc.). |
| `view_consultorio` | Permiso estándar: ver consultorio | Permite ver el listado de consultorios. |
| `delete_consultorio` | Permiso estándar: eliminar consultorio | Habilita retirar consultorios que ya no se usan. |
| `add_servicio` | Permiso estándar: agregar servicio | Permite crear servicios hospitalarios (clínica médica, guardia, etc.). |
| `change_servicio` | Permiso estándar: cambiar servicio | Autoriza actualizar datos de un servicio. |
| `view_servicio` | Permiso estándar: ver servicio | Permite consultar el listado de servicios. |
| `delete_servicio` | Permiso estándar: eliminar servicio | Habilita eliminar un servicio del sistema. |
| `add_sector` | Permiso estándar: agregar sector | Permite registrar sectores físicos (áreas o salas). |
| `change_sector` | Permiso estándar: cambiar sector | Autoriza modificar la información de un sector. |
| `view_sector` | Permiso estándar: ver sector | Permite consultar los sectores disponibles. |
| `delete_sector` | Permiso estándar: eliminar sector | Permite eliminar sectores en desuso. |
| `ABM_CAMA` | Alta, Baja y Modificacion de Camas Internacion | Permite administrar el padrón de camas de internación (crear, editar o deshabilitar camas). |
| `ADMINISTRAR_FERIADO` | Administrar Feriados | Autoriza la carga de feriados o excepciones generales en las agendas. |

## Pacientes, referentes y programas sanitarios

| Código | Nombre visible | ¿Qué permite? |
| --- | --- | --- |
| `add_paciente` | Permiso estándar: agregar paciente | Permite registrar pacientes nuevos. |
| `change_paciente` | Permiso estándar: cambiar paciente | Autoriza actualizar datos personales del paciente. |
| `view_paciente` | Permiso estándar: ver paciente | Habilita consultar la ficha de pacientes. |
| `view_pacienteobrasocial` | Permiso estándar: ver obra social del paciente | Permite visualizar las coberturas cargadas para cada paciente. |
| `change_pacienteobrasocial` | Permiso estándar: cambiar obra social del paciente | Autoriza modificar afiliaciones y obras sociales. |
| `add_referente` | Permiso estándar: agregar referente | Permite registrar referentes o contactos vinculados a un paciente. |
| `change_referente` | Permiso estándar: cambiar referente | Autoriza editar los datos de un referente. |
| `view_referente` | Permiso estándar: ver referente | Permite consultar quiénes son los referentes asociados. |
| `delete_referente` | Permiso estándar: eliminar referente | Habilita quitar un referente asociado a un paciente. |
| `UNIFICAR` | Unificar Paciente | Permite fusionar dos registros de paciente cuando corresponden a la misma persona. |
| `can_validate_email` | Puede validar email del paciente | Autoriza marcar la dirección de correo del paciente como verificada tras confirmar que es correcta. |
| `view_datos_clinicos` | Puede ver datos clínicos del paciente | Permite acceder a las mediciones clínicas registradas (por ejemplo, grupo y factor sanguíneo). |
| `add_perinatal` | Permiso estándar: agregar ficha perinatal | Permite cargar información del programa perinatal. |
| `view_perinatal` | Permiso estándar: ver ficha perinatal | Autoriza consultar la ficha perinatal de un paciente. |
| `add_remediar` | Permiso estándar: agregar entrega Remediar | Permite registrar entregas de medicamentos del programa Remediar. |
| `view_remediar` | Permiso estándar: ver entrega Remediar | Autoriza visualizar el historial de entregas Remediar del paciente. |

## Turnos y atención ambulatoria

| Código | Nombre visible | ¿Qué permite? |
| --- | --- | --- |
| `view_turno` | Permiso estándar: ver turno | Permite acceder al listado de turnos programados o de demanda. |
| `change_demanda` | Permiso estándar: cambiar formulario de demanda | Autoriza modificar la información registrada durante la atención de demanda espontánea. |
| `delete_turno` | Permiso estándar: eliminar turno | Permite anular turnos cuando corresponde. |
| `view_turnoestadolog` | Permiso estándar: ver historial de estados de turno | Habilita consultar el historial de cambios de estado de un turno. |
| `can_cancel_turno` | Puede cancelar un turno | Permite marcar un turno como cancelado desde la interfaz operativa. |
| `can_assign_turno_demanda` | Puede asignar turno demanda | Autoriza otorgar turnos inmediatos a pacientes que se presentan por demanda espontánea. |
| `can_assign_turno_programado` | Puede asignar turno programado | Permite reservar un turno futuro dentro de la agenda programada. |
| `can_reserve_turno_programado` | Puede reservar turno programado | Habilita dejar un turno en estado reservado mientras se confirma con el paciente. |
| `can_confirm_turno_programado` | Puede confirmar turno programado | Permite pasar un turno reservado a estado confirmado. |
| `DEMANDA_ATENCION` | Atender Turno Demanda | Autoriza abrir y finalizar atenciones de guardia/demanda. |
| `PROGRAMADO_ATENCION` | Atender Turno Programado | Permite gestionar la atención de turnos previamente asignados. |
| `view_atencion` | Permiso estándar: ver atención | Permite consultar los registros de atenciones realizadas. |
| `can_view_list_atencion_demanda` | Puede ver lista atencion demanda | Habilita el acceso a la pantalla que muestra las atenciones de demanda en curso. |
| `can_view_list_atencion_programados` | Puede ver lista atencion programados | Permite visualizar la grilla de atenciones programadas. |
| `can_view_list_turno_reservado` | Ver lista de turnos reservados | Autoriza ingresar al listado operativo de turnos que quedaron en estado reservado. |
| `VER_TURNEROS` | Ver Pantallas de llamados | Permite acceder a las pantallas de turneros que anuncian pacientes. |
| `NUEVO_TURNERO` | Alta Pantalla de llamados | Autoriza crear nuevas pantallas de llamado de pacientes. |
| `EDITAR_TURNEROS` | Editar Pantallas de llamados | Permite modificar pantallas de turneros existentes. |
| `ELIMINAR_TURNERO` | Eliminar Pantallas de llamados | Habilita borrar pantallas de turneros. |

## Internación y gestión clínica

| Código | Nombre visible | ¿Qué permite? |
| --- | --- | --- |
| `INTERNACION` | Visualizar Internacion | Permite acceder al módulo de internaciones y revisar las camas ocupadas. |
| `INTERNACION_LISTADO` | Ver Lista de internaciones | Habilita el listado consolidado de internaciones activas. |
| `INTERNACION_ASIGNAR` | Internar Paciente | Autoriza iniciar una internación asignando cama y servicio. |
| `INTERNACION_ASIGNAR_FECHA` | Internacion con fecha historica | Permite cargar internaciones con fecha retroactiva (por ejemplo, para regularizar datos). |
| `CERRAR_FORMULARIO` | Cerrar Formulario | Autoriza cerrar formularios clínicos de internación una vez completos. |
| `CONTROL_FORMULARIO` | Controlar Formulario | Permite revisar y controlar los formularios de internación cargados por otros usuarios. |
| `add_epicrisis` | Permiso estándar: agregar epicrisis | Autoriza crear la epicrisis (resumen de alta). |
| `view_epicrisis` | Permiso estándar: ver epicrisis | Permite consultar las epicrisis existentes. |
| `delete_epicrisis` | Permiso estándar: eliminar epicrisis | Habilita eliminar una epicrisis (por ejemplo, si se cargó con error). |
| `add_indicacion` | Permiso estándar: agregar indicación | Permite registrar indicaciones médicas o de enfermería. |
| `view_indicacion` | Permiso estándar: ver indicación | Habilita revisar las indicaciones cargadas. |
| `delete_indicacion` | Permiso estándar: eliminar indicación | Autoriza quitar indicaciones cargadas por error. |
| `add_auditoriainternacion` | Permiso estándar: agregar auditoría de internación | Permite cargar auditorías clínicas o administrativas sobre internaciones. |
| `view_internacion` | Permiso estándar: ver internación | Permite consultar la ficha detallada de una internación. |
| `view_forminternacion` | Permiso estándar: ver formulario de internación | Autoriza ver los formularios clínicos asociados a una internación. |
| `change_forminternacion` | Permiso estándar: cambiar formulario de internación | Permite editar los datos generales del formulario de internación. |
| `change_forminternacionobservaciones` | Permiso estándar: cambiar observaciones de internación | Autoriza modificar las observaciones clínicas registradas. |
| `change_forminternacionegreso` | Permiso estándar: cambiar egreso de internación | Permite editar la información del egreso (por ejemplo, fecha o motivo). |
| `delete_forminternacionegreso` | Permiso estándar: eliminar egreso de internación | Habilita borrar un registro de egreso incorrecto. |
| `delete_forminternacionestudios` | Permiso estándar: eliminar estudios vinculados a internación | Permite retirar estudios adjuntos asociados al formulario. |
| `delete_forminternacionexamenfisico` | Permiso estándar: eliminar examen físico de internación | Autoriza borrar un examen físico cargado en el formulario. |
| `INGRESAR_POSTIT_GENERAL` | Ingresar Postit general | Permite cargar recordatorios o notas internas visibles para el equipo. |
| `delete_postit` | Permiso estándar: eliminar postit | Autoriza quitar un post-it que ya no corresponde. |

## Reportes y análisis

| Código | Nombre visible | ¿Qué permite? |
| --- | --- | --- |
| `report_turnos_emitidos_edad` | Resumen mensual de pacientes con turnos emitidos por edad | Permite ejecutar el reporte estadístico que agrupa turnos emitidos por rango etario. |
| `report_turnos_general` | Consulta mensual de turnos | Habilita el informe general mensual de turnos otorgados. |
| `report_turnos_atendidos` | Consulta mensual de turnos atendidos | Permite generar el reporte mensual de turnos efectivamente atendidos. |
| `report_turnos_hoja2_1_especialidad` | Consulta mensual hoja 2.1 especialidad | Autoriza el reporte oficial (hoja 2.1) segmentado por especialidad. |
| `report_turnos_hoja2_1_subespecialidad` | Consulta mensual hoja 2.1 subespecialidad | Permite obtener la versión por subespecialidad. |
| `report_turnos_hoja2_demanda` | Consulta hoja 2 demanda | Habilita el reporte operativo de atenciones por demanda. |
| `report_turnos_hoja2_programados` | Consulta hoja 2 programados | Permite generar la hoja 2 con turnos programados. |
| `report_internacion_dias_estada` | Consulta internacion dias estada | Autoriza el análisis de días de estadía de pacientes internados. |
| `report_internacion_censo_mensual` | Consulta internacion censo mensual | Permite emitir el censo mensual de internaciones. |
| `report_internacion_censo_all_centros` | Consulta internacion censo general | Habilita el censo de internación consolidado entre todos los centros. |
| `report_internacion_ingreso_egreso` | Consulta internacion por ingresos y egresos | Permite revisar ingresos y egresos en un período. |
| `report_internacion_medicacion_utilizada` | Consulta de medicación utilizada en internaciones | Autoriza el reporte de medicamentos utilizados durante internaciones. |

## Resumen rápido

- Los permisos marcados como *permiso estándar* son generados automáticamente por Django para cada modelo y otorgan acceso
  básico (crear, editar, ver o eliminar registros).
- Los permisos en mayúsculas corresponden a funcionalidades heredadas del sistema legacy de SiTu y controlan accesos específicos
  (turneros, internación, post-it, etc.).
- Combine estos permisos dentro de grupos (por ejemplo, "Administrativos", "Médicos" o "Estadísticas") para simplificar la
  asignación de roles a su equipo.
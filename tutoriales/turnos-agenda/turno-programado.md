---
title: Asignar un turno programado
description: Cómo dar un turno para un día y una hora en el consultorio de un profesional
published: false
date: 2026-12-02T00:00:00.000Z
tags: turnos, programado, asignar, agenda, consultorio
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Asignar un turno programado

Un turno programado reserva un día y una hora en el consultorio de un profesional.

**Disponible en:** menú **Turnos Programados → Asignar Turno** (en la barra superior: **Asignar turno programado**).

La pantalla **Asignar Turno Programado** tiene cuatro pasos. Arriba se ve en cuál estás: **Selección paciente**, **Selección consultorio**, **Selección fecha y hora** y **Confirmar datos**.

## Paso 1: Seleccionar el paciente

1. Completá el tipo y el número de documento y hacé clic en **Buscar**.
2. Si hay varios resultados, elegí el paciente de la lista.
3. Se muestra una ficha con sus datos: fecha de nacimiento, edad, domicilio, teléfono y **Cobertura**. Revisá que sea la persona correcta.
4. Hacé clic en **Siguiente**.

<!-- CAPTURA: paso 1 con la ficha del paciente encontrado -->

Si el paciente no aparece (*Paciente no encontrado*), hacé clic en **Alta** para registrarlo. Ver [Dar de alta un paciente](/tutoriales/pacientes/nuevo-paciente).

## Paso 2: Seleccionar el consultorio

1. Usá el buscador de la tabla para encontrar el consultorio por especialidad, subespecialidad, profesional o alias.
2. Hacé clic en el **check verde** del consultorio.
3. Si el consultorio tiene **etiquetas** (por ejemplo, *primera vez* o *control*), elegí la que corresponda. Con **Quitar selección** la sacás.
4. Hacé clic en **Siguiente**.

<!-- CAPTURA: paso 2 con la tabla de consultorios y el check verde -->

## Paso 3: Seleccionar fecha y hora

1. En el calendario, hacé clic en una de las fechas disponibles del consultorio.
2. Se abre **Horarios Disponibles**. Cada horario muestra su estado: **Disponible** o **Asignado** (a quién).
3. Hacé clic en **Seleccionar** en el horario que quiere el paciente.
4. Hacé clic en **Siguiente**.

<!-- CAPTURA: ventana "Horarios Disponibles" -->

## Paso 4: Confirmar los datos

1. Revisá el resumen: paciente, especialidad, profesional, etiqueta, fecha, hora y cobertura.
2. Hacé clic en **Asignar**.
3. Se abre **Turno Asignado** con los datos del turno. Informáselos al paciente.

<!-- CAPTURA: ventana "Turno Asignado" -->

> **El día del turno, cuando el paciente llega, hay que confirmarlo.** Ver [Confirmar la llegada del paciente](/tutoriales/turnos-agenda/confirmar-turno).
{.is-info}

## Turnos reservados

Los turnos que los pacientes piden por canales externos quedan **reservados** hasta que el centro los asigna. Para verlos, entrá a **Turnos Programados → Turnos Reservados**.

1. Filtrá por consultorio, alias, especialidad o subespecialidad y hacé clic en **Buscar**.
2. Cada fila muestra el paciente, la **Fecha Turno**, la **Fecha Creación** y el consultorio.
3. Con **Turno** abrís el detalle. Ahí están los botones **Asignar Turno** y **Cancelar Turno**.

<!-- CAPTURA: listado de turnos reservados -->

Si un turno reservado no se asigna antes de su fecha, SiTu lo elimina automáticamente.

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| *"Debe seleccionar un paciente antes de continuar."* | Buscá y elegí el paciente en el paso 1. |
| *"Debe seleccionar un consultorio antes de continuar."* | Hacé clic en el check verde de un consultorio. |
| *"Debe seleccionar una fecha y horario disponibles."* | Elegí una fecha del calendario y un horario **Disponible**. |
| *"El paciente ya tiene un turno asignado para el consultorio seleccionado el ..."* | El paciente ya tiene un turno pendiente en ese consultorio. Usá ese turno o cancelalo antes de dar otro. |
| No aparecen fechas en el calendario | El consultorio no tiene agenda abierta para esos días, o los días están bloqueados por licencia o feriado (ver [Ausencias y días festivos](/tutoriales/administracion/ausencias-feriados)). Consultá con el administrador. |
| *"No se pudo determinar el centro de su sesión..."* | Volvé a elegir el centro en la barra superior e intentá de nuevo. |
| No veo el menú **Asignar Turno** | Te falta el permiso *Puede asignar turno programado*. Consultá con el administrador. |

---

**Ver también:** [Confirmar la llegada del paciente](/tutoriales/turnos-agenda/confirmar-turno) · [Cancelar o eliminar un turno](/tutoriales/turnos-agenda/cancelar-eliminar-turno)

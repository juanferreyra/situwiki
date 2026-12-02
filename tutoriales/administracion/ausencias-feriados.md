---
title: Ausencias y días festivos
description: Cómo cargar licencias de profesionales, feriados y días sin atención, y cómo SiTu deja de ofrecer turnos esos días
published: false
date: 2026-12-02T00:00:00.000Z
tags: ausencias, licencias, vacaciones, feriados, asuetos, agenda, consultorios, turnos
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Ausencias y días festivos

Cuando un profesional se toma licencia o vacaciones, o hay un feriado o asueto, hay que cargarlo en SiTu. Así **el sistema deja de ofrecer turnos esos días** y nadie le da un turno a un paciente para un día sin atención.

**Para quién es esta guía:** administradores con el permiso *Administrar Feriados* (ver [Permisos y grupos](/tutoriales/administracion/permisos)).

**Disponible en:** menú **Administracion → Ausencias y días festivos**.

## Tres formas de bloquear días

| Qué querés bloquear | Dónde se carga | A qué afecta |
|---|---|---|
| **Licencia o vacaciones** de un profesional | Ausencias y días festivos → **Nueva licencia** | Todos los consultorios de ese profesional. |
| **Feriado o asueto** | Ausencias y días festivos → **Nuevo día festivo** | **Todos los centros y consultorios**, salvo los que atienden feriados. |
| Un día sin atención en **un solo consultorio** | Edición del consultorio → pestaña **Fechas excluidas** | Solo ese consultorio. |

## La pantalla Ausencias y días festivos

<!-- CAPTURA: pantalla "Ausencias y días festivos" con el calendario y el listado -->

La pantalla tiene:

- **Filtrar por profesional:** muestra solo las licencias del profesional elegido. Los feriados se ven siempre.
- Los botones **Nueva licencia** y **Nuevo día festivo**.
- **Vista mensual:** un calendario con las ausencias cargadas. Las **licencias** se ven en **azul** y los **feriados** en **rojo**.
- **Detalle en listado:** una tabla con **Fecha**, **Tipo**, **Profesional / ámbito** y **Acciones**. Solo se listan los registros **de hoy en adelante**.

## Cargar una licencia o vacaciones

1. Hacé clic en **Nueva licencia**. Se abre **Licencias / Vacaciones**.
2. En **Profesional**, elegí al profesional. Se listan los profesionales del centro en el que estás trabajando.
3. Completá **Fecha inicio** y **Fecha fin**. Para un solo día, poné la misma fecha en las dos.
4. Hacé clic en **Guardar licencia**.

<!-- CAPTURA: ventana "Licencias / Vacaciones" -->

La licencia aparece en el calendario y en el listado, **un registro por cada día** del período.

> **Límites:** no se pueden cargar fechas anteriores a hoy, y un mismo período no puede superar los **seis meses**. Para una licencia más larga, cargala en dos tramos.
{.is-info}

## Cargar un feriado o asueto

1. Hacé clic en **Nuevo día festivo**. Se abre **Día festivo o asueto**.
2. Elegí la **Fecha**.
3. Hacé clic en **Guardar día festivo**.

<!-- CAPTURA: ventana "Día festivo o asueto" con el aviso -->

> **El feriado afecta a todos los centros y consultorios de la institución**, no solo al centro en el que estás trabajando. Para cerrar un solo centro o consultorio, usá las **Fechas excluidas** del consultorio.
{.is-warning}

En el listado, los feriados aparecen como **Feriado general (todos los centros)**.

## Cerrar un solo consultorio un día

Para un día en que **un consultorio** no atiende, por ejemplo por una capacitación o una mudanza:

1. Entrá a **Administracion → Consultorios** y hacé clic en **Modificar consultorio** (botón celeste con el lápiz).
2. En la pestaña **Fechas excluidas**, elegí la **Fecha** y hacé clic en **Agregar**. Podés agregar varias fechas.
3. Hacé clic en **Guardar**.

<!-- CAPTURA: pestaña "Fechas excluidas" del consultorio -->

Los consultorios de demanda no tienen fechas excluidas.

## Cómo omite SiTu los turnos

Cuando alguien asigna un turno, SiTu muestra en el calendario **solo los días en que el consultorio atiende**. Para armar esa lista revisa, día por día:

1. **¿El consultorio tiene ese día en Fechas excluidas?** Si lo tiene, el día no se ofrece.
2. **¿Hay un feriado ese día?** Si lo hay, el día se ofrece solo si el consultorio tiene **Disponible Feriados** en *Sí*. Si no, se omite.
3. **¿El profesional del consultorio tiene licencia ese día?** Si la tiene, el día no se ofrece, **aunque el consultorio atienda feriados**.

Si el día pasa los tres controles, aparece en el calendario con sus horarios.

<!-- CAPTURA: calendario de "Asignar Turno Programado" sin el día del feriado -->

Esto se aplica a:

- [Turnos programados](/tutoriales/turnos-agenda/turno-programado): el día no aparece en el calendario del paso 3.
- [Grupos y talleres](/tutoriales/turnos-agenda/grupos-talleres): la sesión de ese día no aparece. Si a un paciente se le asignan varias sesiones (campo **Sesiones**), esa semana se saltea y la sesión pasa a la siguiente fecha disponible.
- Los turnos que los pacientes piden por canales externos: no se puede reservar ese día.

Los [turnos de demanda](/tutoriales/turnos-agenda/turno-demanda) no se bloquean, porque se dan en el momento a pacientes que ya están en el centro.

> **Los turnos que ya estaban dados no se cancelan solos.** Si cargás una licencia o un feriado para un día que ya tiene pacientes con turno, buscalos y [cancelá sus turnos](/tutoriales/turnos-agenda/cancelar-eliminar-turno) o avisales para darles otro turno. Lo ideal es cargar las ausencias con la mayor anticipación posible.
{.is-danger}

### El consultorio atiende feriados

En la edición del consultorio, la opción **Disponible Feriados** indica si ese consultorio atiende los días festivos (por ejemplo, una guardia). Con *Sí*, los feriados siguen apareciendo en su calendario. Con *No*, se omiten.

## Eliminar una ausencia

1. En **Detalle en listado**, buscá el registro. Podés usar **Filtrar por profesional**.
2. Hacé clic en el **ícono de tacho** de la columna **Acciones**.

El registro se borra en el momento, sin pedir confirmación, y el día vuelve a estar disponible para dar turnos. Las licencias se cargan día por día, así que para acortar una licencia eliminá solo los días que sobran.

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| *"No se permiten fechas anteriores a hoy."* | Las ausencias solo se cargan de hoy en adelante. |
| *"La fecha de fin debe ser igual o posterior a la inicial."* o *"La fecha de inicio no puede ser posterior a la fecha de fin."* | Revisá el orden de las fechas. |
| *"El rango no puede superar los seis meses."* | Dividí la licencia en dos períodos. |
| *"El feriado ya fue cargado previamente."* | Ese feriado ya existe. No hace falta volver a cargarlo. |
| *"La fecha de excepción ya fue cargada."* | Esa fecha ya está en las Fechas excluidas del consultorio. |
| El profesional no aparece en la lista | Solo aparecen los profesionales habilitados del centro en el que estás trabajando. Cambiá de centro o revisá que el profesional esté habilitado. |
| Un día con feriado sigue apareciendo para dar turnos | El consultorio tiene **Disponible Feriados** en *Sí*. Si no debe atender, cambialo o agregá la fecha en **Fechas excluidas**. |
| Cargué la licencia pero el profesional tiene pacientes ese día | Los turnos existentes no se cancelan solos. Cancelalos o reprogramalos. |
| No veo **Ausencias y días festivos** en el menú | Te falta el permiso *Administrar Feriados*. Consultá con el administrador. |

---

**Ver también:** [Asignar un turno programado](/tutoriales/turnos-agenda/turno-programado) · [Cancelar o eliminar un turno](/tutoriales/turnos-agenda/cancelar-eliminar-turno) · [Permisos y grupos](/tutoriales/administracion/permisos)

---
title: Grupos y talleres
description: Cómo asignar pacientes a un grupo o taller, confirmar su asistencia y registrar la atención
published: false
date: 2026-12-02T00:00:00.000Z
tags: turnos, grupo, taller, asistencia, atención grupal, cupo
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Grupos y talleres

Los grupos y talleres son actividades con varios pacientes a la vez y un **cupo** máximo. Cada día y franja horaria del grupo es una **sesión** independiente, con su propio cupo.

El trabajo con grupos tiene tres momentos, cada uno con su opción en el menú **Grupo**:

| Momento | Menú | Quién lo hace normalmente |
|---|---|---|
| Anotar pacientes en una sesión | **Grupo → Asignar Turno** | Recepción |
| Marcar quiénes vinieron | **Grupo → Confirmar Asistencia** | Recepción o coordinador del grupo |
| Registrar la atención en la historia clínica | **Grupo → Registrar Atención** | Profesional a cargo |

Las tres pantallas empiezan igual: **Paso 1**, elegí el grupo con el **check verde** y hacé clic en **Siguiente**; **Paso 2**, elegí la fecha y la franja horaria (la sesión) y hacé clic en **Siguiente**.

## Asignar pacientes a una sesión

**Disponible en:** **Grupo → Asignar Turno** (en la barra superior: **Asignar grupo / taller**).

1. Elegí el grupo. La columna **Cupo** indica cuántas personas admite.
2. Elegí la fecha y la franja horaria. Cada franja muestra su ocupación (*asignados / cupo base*) y, entre paréntesis, los **cupos adicionales** disponibles. Los colores indican:
   - **Celeste:** dentro del cupo.
   - **Amarillo:** usando cupos adicionales.
   - **Rojo:** completo.

   <!-- CAPTURA: calendario del grupo con las franjas de colores -->

3. En **Buscar paciente**, buscá a cada paciente y hacé clic en él para agregarlo. SiTu consulta su cobertura en el PUCO automáticamente.

   Si el grupo permite repetir sesiones, al lado de cada paciente agregado aparece el campo **Sesiones**: indicá cuántas sesiones semanales seguidas querés asignarle (mismo día y franja). Las semanas con feriado o licencia se saltean.
4. En **Pacientes del grupo** ves tres listas: **Ya asignados**, **A asignar** (los que acabás de agregar) y **A cancelar**.
5. Para sacar a un paciente que ya estaba asignado, hacé clic en su botón **Cancelar turno**. Pasa a la lista **A cancelar**.
6. Hacé clic en **Guardar cambios del grupo**. Aparece el mensaje *"Grupo asignado."*

<!-- CAPTURA: paso 3 con las listas "Ya asignados", "A asignar" y "A cancelar" -->

> **Los cambios se aplican recién al hacer clic en Guardar cambios del grupo.** Si salís antes, no se anota ni se cancela a nadie.
{.is-warning}

## Confirmar la asistencia

**Disponible en:** **Grupo → Confirmar Asistencia**.

1. Elegí el grupo y la sesión **de hoy**.
2. Se listan los pacientes asignados a la sesión. **Marcá los que asistieron.** Cada marca se guarda en el momento.

<!-- CAPTURA: paso 3 de "Confirmar asistencia" con los pacientes marcados -->

> **Solo se puede confirmar la asistencia de las sesiones de hoy.** Los pacientes que no marques quedan pendientes, y pasadas 24 horas SiTu los marca como ausentes automáticamente.
{.is-info}

## Registrar la atención del grupo

**Disponible en:** **Grupo → Registrar Atención**.

1. Elegí el grupo y la sesión. Además de las de hoy, aparecen como **pendientes** las sesiones de días anteriores que todavía no se registraron.
2. Completá el **Detalle general de la atención / taller**: lo que se trabajó en la sesión. Este texto se registra para todos los pacientes que asistieron.
3. En **Pacientes que asistieron**, podés agregar un comentario particular para cada paciente (opcional). También tenés accesos a su **Ficha del paciente** y al **Resumen historial de atenciones**.
4. En **Pacientes ausentes** ves quiénes no vinieron. A ellos no se les registra atención.
5. Hacé clic en **Registrar atención**. Aparece el mensaje *"Atención registrada."*

<!-- CAPTURA: paso 3 de "Registrar atención" con el detalle general y la lista de pacientes -->

La atención queda en el **Historial de atenciones** de cada paciente que asistió.

> Solo aparecen en **Pacientes que asistieron** los pacientes con la asistencia confirmada. Si falta alguno, primero confirmá su asistencia.
{.is-info}

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| *"Se alcanzó el cupo máximo del grupo."* | La sesión está completa (incluidos los cupos adicionales). Elegí otra fecha o franja. |
| *"El paciente ya está en el grupo."* | Ese paciente ya está anotado en la sesión. |
| *"Debe agregar al menos un paciente para asignar o marcar un turno para cancelar."* | No hiciste ningún cambio. Agregá o cancelá pacientes antes de guardar. |
| *"Sólo se puede confirmar la asistencia de sesiones del día de hoy."* | Elegí la sesión de hoy. |
| *"No hay pacientes con asistencia confirmada en esta sesión."* | Confirmá la asistencia en **Grupo → Confirmar Asistencia** antes de registrar la atención. |
| *"Debe ingresar el detalle general de la atención del grupo."* | Completá el detalle general antes de hacer clic en **Registrar atención**. |
| No aparece el grupo en la tabla | El grupo no está configurado en este centro o terminó su vigencia. Consultá con el administrador. |

---

**Ver también:** [Turnos y agenda](/tutoriales/turnos-agenda/introduccion) · [Ficha del paciente](/tutoriales/pacientes/ficha-paciente)

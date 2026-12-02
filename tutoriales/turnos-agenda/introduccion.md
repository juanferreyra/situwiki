---
title: Turnos y agenda
description: Los tipos de turno de SiTu y los estados por los que pasa un turno
published: false
date: 2026-12-02T00:00:00.000Z
tags: turnos, agenda, programado, demanda, grupo, taller
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Turnos y agenda

En SiTu hay tres tipos de turno. Cada uno tiene su propio menú en la pantalla de inicio.

| Tipo de turno | Cuándo se usa | Menú |
|---|---|---|
| **Programado** | El paciente pide un turno para un día y una hora determinados. | **Turnos Programados** |
| **Demanda** | El paciente llega sin turno y se atiende ese mismo día, por orden de llegada o según su prioridad. | **Demanda** |
| **Grupo / Taller** | Actividades grupales con cupo (talleres, grupos terapéuticos, charlas). | **Grupo** |

<!-- CAPTURA: menú de inicio con los menús "Turnos Programados", "Demanda" y "Grupo" -->

## Guías de esta sección

- [Asignar un turno programado](/tutoriales/turnos-agenda/turno-programado)
- [Confirmar la llegada del paciente](/tutoriales/turnos-agenda/confirmar-turno)
- [Cancelar o eliminar un turno](/tutoriales/turnos-agenda/cancelar-eliminar-turno)
- [Asignar un turno de demanda](/tutoriales/turnos-agenda/turno-demanda)
- [Grupos y talleres](/tutoriales/turnos-agenda/grupos-talleres)

## Estados de un turno programado

Un turno pasa por distintos estados. Los ves en el detalle del turno, en **Cronología de Estados del Turno**, junto con la fecha y el usuario que hizo cada cambio.

| Estado | Qué significa |
|---|---|
| **Reservado** | El turno se pidió por un canal externo y el centro todavía no lo asignó. |
| **Asignado** | El turno está dado. El paciente todavía no llegó. |
| **Confirmado** | El paciente llegó y se anunció. Queda en espera para ser atendido. |
| **Atendido** | El profesional registró la atención. |
| **Cancelado** / **Eliminado** | El turno se dio de baja. |
| **No asistido** | El paciente no vino. SiTu lo marca automáticamente después de la fecha del turno. |

> **Los turnos vencidos se actualizan solos.** Si pasa la fecha de un turno *Asignado*, queda como *No asistido*; si era *Reservado*, queda *Eliminado*.
{.is-info}

---

**Ver también:** [Buscar un paciente](/tutoriales/pacientes/buscar-paciente) · [Dar de alta un paciente](/tutoriales/pacientes/nuevo-paciente)

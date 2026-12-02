---
title: Asignar un turno de demanda
description: Cómo registrar a un paciente que llega sin turno para atenderse en el día
published: false
date: 2026-12-02T00:00:00.000Z
tags: turnos, demanda, guardia, prioridad, espera
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Asignar un turno de demanda

El turno de demanda es para el paciente que llega **sin turno** y se atiende ese mismo día. No tiene horario: el paciente queda directamente en espera y se atiende por orden de llegada o según su **prioridad**.

**Disponible en:** menú **Demanda → Asignar Turno** (en la barra superior: **Asignar turno demanda**).

La pantalla **Asignar Turno de Demanda** tiene tres pasos: **Selección paciente**, **Selección consultorio** y **Confirmar datos**.

## Paso 1: Seleccionar el paciente

1. Completá el tipo y el número de documento y hacé clic en **Buscar**.
2. Revisá los datos del paciente y su **Cobertura**.
3. Hacé clic en **Siguiente**.

Si el paciente no aparece, hacé clic en **Alta**. Ver [Dar de alta un paciente](/tutoriales/pacientes/nuevo-paciente).

## Paso 2: Seleccionar el consultorio y la prioridad

1. Buscá el consultorio y hacé clic en su **check verde**.
2. Si el consultorio tiene **etiquetas**, elegí la que corresponda.
3. En **Prioridad de atención**, elegí la prioridad del paciente. Por defecto es **Normal**; con **Restablecer a normal** volvés a esa opción.
4. Hacé clic en **Siguiente**.

<!-- CAPTURA: paso 2 con el consultorio seleccionado y "Prioridad de atención" -->

## Paso 3: Confirmar los datos

1. Revisá el resumen: paciente, especialidad, profesional, etiqueta, prioridad y cobertura.
2. Hacé clic en **Asignar**.
3. Se abre **Turno Asignado**. Hacé clic en **Cerrar**.

El turno de demanda queda **confirmado** desde el principio: el paciente aparece en **Demanda → Pacientes en Espera** para que el profesional lo atienda.

<!-- CAPTURA: ventana "Turno Asignado" de demanda -->

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| *"El paciente tiene asignado un turno para el consultorio seleccionado."* | El paciente ya tiene un turno pendiente en ese consultorio (en espera o asignado para otro día). Si está en espera, no hace falta darle otro turno. Si es un turno programado de otro día, cancelalo primero o usá ese turno. |
| *"Debe seleccionar un consultorio antes de continuar."* | Hacé clic en el check verde de un consultorio. |
| *"Seleccione un centro para asignar turnos de demanda."* | Elegí el centro en la barra superior y volvé a entrar. |
| No veo el menú **Demanda** | Te falta el permiso *Puede asignar turno demanda*. Consultá con el administrador. |

---

**Ver también:** [Asignar un turno programado](/tutoriales/turnos-agenda/turno-programado) · [Turnos y agenda](/tutoriales/turnos-agenda/introduccion)

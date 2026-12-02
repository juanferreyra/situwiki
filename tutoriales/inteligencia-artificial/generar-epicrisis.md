---
title: Generar la epicrisis con IA
description: Cómo usar la IA para redactar el borrador de la epicrisis al alta de una internación
published: true
date: 2026-12-02T16:26:24.888Z
tags: ia, inteligencia artificial, internación, epicrisis, alta
editor: markdown
dateCreated: 2026-12-02T16:26:14.508Z
---

# Generar la epicrisis con IA

Al dar el alta a un paciente internado, la IA puede redactar un **borrador de la epicrisis**. Completa los campos **Resumen** y **Tratamiento al alta** a partir de la información registrada durante la internación. Después, el profesional lo revisa, lo corrige y lo guarda.

**Disponible en:** formulario de **Internación**, en **Salida → Epicrisis**.

## Requisitos

El botón **Generar con IA** se habilita solo cuando la internación cumple estas dos condiciones:

1. **El egreso del paciente ya está registrado** (menú **Salida → Egreso**).
2. **Hay al menos 3 evoluciones** cargadas en la internación.

Si falta alguna, el botón aparece deshabilitado y en la ventana se muestra un aviso amarillo que indica qué falta. Por ejemplo: *"Debe registrar el egreso del paciente antes de generar la epicrisis con IA."*

## Paso a paso

1. Abrí el formulario de internación del paciente.
2. Verificá que el **egreso** ya esté cargado.
3. En el menú lateral, dentro de **Salida**, hacé clic en **Epicrisis**.

   <!-- CAPTURA: menú lateral de internación con "Salida" → "Egreso" y "Epicrisis" -->

4. Se abre la ventana **Alta Epicrisis**, con los campos **Resumen** y **Tratamiento al alta**.
5. *(Opcional)* Si querés orientar a la IA, escribí primero algunas indicaciones o datos importantes en esos campos. La IA los tiene en cuenta al redactar.
6. Hacé clic en **Generar con IA**.

   <!-- CAPTURA: ventana "Alta Epicrisis" con el botón "Generar con IA" -->

7. El botón muestra **Generando...** mientras la IA trabaja. Esperá a que termine; puede demorar algunos minutos.
8. Cuando termina, los campos **Resumen** y **Tratamiento al alta** se completan con el texto generado (reemplazan lo que hubiera escrito) y el botón cambia a **Generada con IA**.

   <!-- CAPTURA: ventana con Resumen y Tratamiento al alta completados por la IA -->

9. **Leé y corregí ambos campos.** Verificá especialmente diagnósticos, medicación, dosis e indicaciones.
10. Cuando todo esté correcto, hacé clic en **Aceptar**. La epicrisis se guarda y se muestra lista para imprimir.

> **Una vez guardada, la epicrisis no se puede volver a generar.** Al hacer clic en **Aceptar** queda registrada en la internación. Revisá bien el texto antes de guardar.
{.is-danger}

## Para tener en cuenta

- **Se puede generar una sola vez por ventana.** Si querés volver a intentarlo, cerrá la ventana con **Cerrar** (sin guardar) y abrila de nuevo desde **Salida → Epicrisis**.
- **Si la IA no pudo responder,** se muestra un mensaje en rojo arriba de los campos y el botón se vuelve a habilitar para reintentar.
- **Revisá siempre el resultado.** La epicrisis es un documento clínico y legal; su contenido es responsabilidad del profesional que la firma.
- El menú **Epicrisis** aparece solo en los servicios de internación configurados para generar epicrisis.

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| No veo el botón **Generar con IA** | No tenés el permiso para usar esta función o no está activada. Consultá con el administrador de SiTu. |
| *"Debe registrar el egreso del paciente antes de generar la epicrisis con IA."* | Cargá primero el egreso desde **Salida → Egreso**. |
| *"La internación debe tener al menos 3 evoluciones para generar la epicrisis con IA..."* | Hacen falta más evoluciones registradas. Podés escribir la epicrisis a mano. |
| *"No fue posible consultar el servicio de IA."* | Esperá unos minutos y volvé a hacer clic en **Generar con IA**. Si se repite, avisá al soporte de SiTu. |
| *"El servicio de IA no devolvió contenido para completar la epicrisis."* | Volvé a intentarlo. Si se repite, completá la epicrisis a mano. |

---

**Ver también:** [Inteligencia artificial en SiTu](/tutoriales/inteligencia-artificial/introduccion) · [Consultar a la IA sobre una atención](/tutoriales/inteligencia-artificial/consulta-ia-atencion) · [Reescribir una evolución con IA](/tutoriales/inteligencia-artificial/reescribir-evolucion)

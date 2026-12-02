---
title: Consultar a la IA sobre una atención
description: Cómo hacer preguntas clínicas a la IA sobre el paciente que estás atendiendo
published: true
date: 2026-12-02T16:26:24.888Z
tags: ia, inteligencia artificial, demanda, internación
editor: markdown
dateCreated: 2026-12-02T16:26:09.242Z
---

# Consultar a la IA sobre una atención

Mientras atendés a un paciente, podés hacerle preguntas clínicas a la IA. Por ejemplo, pedirle diagnósticos diferenciales, estudios a considerar o un resumen de la evolución. La IA responde teniendo en cuenta la información que ya está cargada en la atención.

**Disponible en:** formularios de atención de **Demanda** e **Internación**.

Hay dos maneras de consultar:

- **Consulta rápida:** una ventana para hacer una pregunta sin salir del formulario.
- **Chat completo:** una pantalla aparte con todas las consultas de la atención y los datos del paciente.

## ¿Qué información usa la IA?

No hace falta copiar datos en la pregunta. SiTu le envía automáticamente a la IA:

- El **motivo de consulta** o de ingreso.
- Las **evoluciones** registradas en la atención. En Demanda, las observaciones privadas de otras especialidades **no** se envían.
- En Internación, además, los **estudios**: laboratorio, diagnóstico por imágenes y otros estudios cargados.

> **Cada pregunta se responde por separado.** La IA no recuerda las preguntas anteriores del chat. Si querés repreguntar, escribí la consulta completa. Por ejemplo, en lugar de *"¿y en un paciente diabético?"*, escribí *"¿Qué cambiaría en el tratamiento de esta neumonía si el paciente es diabético?"*.
{.is-warning}

## Opción 1: Consulta rápida

1. Abrí el formulario de atención del paciente (Demanda o Internación).
2. En el menú lateral, buscá la sección **Inteligencia artificial** y hacé clic en **Consulta rápida**.

   <!-- CAPTURA: menú lateral con "Inteligencia artificial" → "Consulta rápida" y "Chat completo" -->

3. Se abre la ventana **Consulta rápida a IA**. Escribí tu pregunta en el campo **Pregunta**.

   <!-- CAPTURA: ventana "Consulta rápida a IA" con una pregunta escrita -->

4. Hacé clic en **Enviar**.
5. Vas a ver el mensaje *"Procesando la consulta, esto puede demorar unos minutos..."*. Cuando la IA termina, la respuesta aparece debajo de la pregunta.

   <!-- CAPTURA: ventana con la respuesta de la IA -->

6. Para ver todas las consultas de esta atención, hacé clic en **Ver chat completo**. Si no, hacé clic en **Cerrar**.

> Si cerrás la ventana mientras la IA está procesando, la consulta **no se pierde**: la respuesta queda guardada y la podés ver después en el **Chat completo**.
{.is-info}

## Opción 2: Chat completo

1. En el menú lateral del formulario, dentro de **Inteligencia artificial**, hacé clic en **Chat completo**. Se abre en una pestaña nueva.

   <!-- CAPTURA: pantalla completa del chat de IA -->

2. A la **izquierda** vas a ver los datos de la atención:
   - Paciente y número de atención.
   - Centro, tipo de atención y fecha.
   - Motivo de consulta y diagnóstico de egreso (si ya se cargó).
   - Botones **Ver formulario**, **Ficha paciente** y **Resumen atenciones**, para consultar la información sin salir del chat.
3. A la **derecha** está la conversación, con **todas las consultas hechas en esta atención**, incluidas las de otros profesionales. Cada pregunta muestra el nombre de quien la hizo, la fecha y la hora.
4. Escribí tu pregunta en el campo **Escriba su consulta** de abajo y presioná **Enter** o el botón verde de enviar.
5. La respuesta aparece en la conversación cuando la IA termina de procesarla.

   <!-- CAPTURA: conversación con una pregunta y la respuesta del Asistente IA -->

## Ver las consultas de IA de atenciones anteriores

En la historia clínica del paciente (**Historia Clínica → Atenciones**), las atenciones que tienen consultas de IA muestran un botón con el ícono de un robot (**Consultas IA**). Al hacer clic, se abre el chat de esa atención con todas sus consultas.

<!-- CAPTURA: línea de tiempo de atenciones con el botón "Consultas IA" -->

## Límite de consultas por atención

Cada atención tiene una **cantidad máxima de consultas a la IA**. La define la institución; por defecto son 10.

- Las consultas que terminan con error **no cuentan** para el límite.
- Al llegar al límite vas a ver el mensaje: *"Se alcanzó el límite de consultas de IA para esta atención. Solicite a un supervisor autorizado para continuar preguntando sobre el tema."*
- Un **supervisor** con el permiso correspondiente puede seguir consultando. En ese caso, ve un aviso de que está consultando como supervisor autorizado.

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| No veo la sección **Inteligencia artificial** en el menú | No tenés el permiso para usar la IA o la función no está activada. Consultá con el administrador de SiTu. |
| *"No cuenta con permisos para enviar consultas a la IA."* | Podés ver el chat, pero no enviar preguntas. Pedí el permiso al administrador. |
| *"La consulta a la IA no finalizó a tiempo. Intente nuevamente."* | La IA tardó demasiado. Volvé a enviar la pregunta; esta consulta no cuenta para el límite. |
| *"El servicio de IA está atendiendo demasiadas consultas. Intente nuevamente en unos minutos."* | Hay muchas consultas al mismo tiempo. Esperá unos minutos y volvé a intentar. |
| *"No fue posible consultar el servicio de IA."* | El servicio no está disponible. Si se repite, avisá al soporte de SiTu. |

---

**Ver también:** [Inteligencia artificial en SiTu](/tutoriales/inteligencia-artificial/introduccion) · [Reescribir una evolución con IA](/tutoriales/inteligencia-artificial/reescribir-evolucion) · [Generar la epicrisis con IA](/tutoriales/inteligencia-artificial/generar-epicrisis)

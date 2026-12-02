---
title: Catálogo de coberturas
description: Cómo validar las coberturas nuevas y unificar las duplicadas para que los reportes las cuenten una sola vez
published: true
date: 2026-12-02T18:10:47.107Z
tags: coberturas, financiadores, obras sociales, puco, administración
editor: markdown
dateCreated: 2026-12-01T16:59:07.671Z
---

# Catálogo de coberturas

El **catálogo de coberturas** es la lista de obras sociales, prepagas y demás financiadores que usa SiTu. Desde esta pantalla se revisan las coberturas nuevas que llegan automáticamente y se **unifican las duplicadas**, para que cada cobertura aparezca una sola vez en la ficha de los pacientes y en los reportes.

**Para quién es esta guía:** administradores con el permiso para ver o validar el catálogo (ver [Permisos y grupos](/tutoriales/administracion/permisos)).

**Dónde está:** menú **Administración → Coberturas**.

## ¿Por qué aparecen coberturas pendientes?

Cuando SiTu consulta el padrón de coberturas (PUCO) para un paciente, el padrón puede informar una cobertura con un nombre o código que no está en el catálogo. Es común con las obras sociales provinciales. Por ejemplo, el padrón informa **"O.S.P. BUENOS AIRES (IOMA)"** y en el catálogo ya existe **"IOMA – Instituto Obra Médico Asistencial"**.

SiTu trata de reconocerla solo:

- **Si encuentra una cobertura con la misma sigla** (en el ejemplo, *IOMA*), la usa y deja el vínculo **para que lo confirmes**.
- **Si no encuentra ninguna**, crea la cobertura como **pendiente de validar**. No aparece como habilitada hasta que alguien la revise.

Si no se revisan, la misma obra social puede quedar registrada dos veces y los reportes la cuentan como dos coberturas distintas.

## La pantalla del catálogo

<!-- CAPTURA: pantalla del catálogo de coberturas con las pestañas -->

Arriba a la derecha hay un **buscador** por nombre, sigla o código. La información está organizada en pestañas; cada una muestra cuántas coberturas tiene:

| Pestaña | Qué muestra | Qué hacer |
|---|---|---|
| **Pendientes de validar** | Coberturas nuevas sin revisar, con un **posible equivalente** sugerido y la cantidad de pacientes que la tienen. | Decidir si es una cobertura nueva o si ya existía. |
| **Vínculos por sigla a confirmar** | Coberturas que SiTu reconoció por la sigla. | Confirmar si el reconocimiento es correcto. |
| **Habilitadas** | Las coberturas en uso. | Unificar si encontrás duplicados. |
| **Todas** | El catálogo completo. | Consulta. |
| **Unificadas** | Las coberturas duplicadas que ya se unificaron en otra. | Consulta. |

Al entrar, la pantalla abre directamente en **Pendientes de validar** si hay pendientes.

## Revisar una cobertura pendiente

1. Abrí la pestaña **Pendientes de validar**.
2. Para cada cobertura, mirá la columna **Posible equivalente** y la cantidad de **Pacientes**.

   <!-- CAPTURA: pestaña "Pendientes de validar" con la columna "Posible equivalente" -->

3. Elegí una opción:
   - **Es nueva:** la cobertura no existía en el catálogo. Confirmá el mensaje *"¿Validar ... como cobertura nueva y habilitarla?"*. La cobertura pasa a **Habilitadas**.
   - **Es la misma que…:** la cobertura ya existía con otro nombre. Se abre la pantalla de unificación (ver más abajo).

## Confirmar un vínculo por sigla

1. Abrí la pestaña **Vínculos por sigla a confirmar**.
2. Cada fila muestra el nombre **Informada por la fuente**, el **Código** y la cobertura a la que quedó **Vinculada a**.

   <!-- CAPTURA: pestaña "Vínculos por sigla a confirmar" con los botones -->

3. Elegí una opción:
   - **Es correcto:** el vínculo queda confirmado. La próxima vez que el padrón informe ese código, se usará directamente esa cobertura.
   - **No corresponde:** el reconocimiento fue un error. El código pasa a una **cobertura nueva pendiente de validar**, junto con los pacientes que la recibieron por ese código. Después revisala en **Pendientes de validar**.

## Unificar dos coberturas

Se llega desde **Es la misma que…** en una pendiente, o desde el botón **Unificar con otra cobertura** en una habilitada.

1. Arriba se muestran los datos de la cobertura duplicada: origen, códigos y **pacientes con esta cobertura vigente**.
2. En **¿En qué cobertura se unifica?**, elegí una de las **Sugerencias** o buscá otra en **Otra cobertura habilitada** (mínimo 3 letras del nombre o la sigla).

   <!-- CAPTURA: pantalla de unificación con sugerencias y buscador -->

3. Hacé clic en **Unificar** y confirmá el mensaje.

Al unificar, **todo lo que tenía la cobertura duplicada pasa a la elegida**: los pacientes, sus turnos, sus internaciones y los códigos del padrón. Si un paciente ya tenía las dos, le queda una sola. La duplicada se deshabilita y pasa a la pestaña **Unificadas**. Desde ese momento, los reportes la cuentan una sola vez.

> **La unificación no se puede deshacer desde la pantalla.** Antes de confirmar, verificá que las dos coberturas sean realmente la misma.
{.is-danger}

## Para tener en cuenta

- Para **ver** el catálogo se necesita el permiso *Can view Cobertura*; para **validar, confirmar y unificar**, *Can change Cobertura*.
- Revisá las pendientes con frecuencia, sobre todo las que tienen **muchos pacientes**: son las que más afectan los reportes.
- Ante la duda entre *Es nueva* y *Es la misma que…*, buscá la cobertura en la pestaña **Todas** por su sigla o código.

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| No veo **Coberturas** en el menú de Administración | Te falta el permiso para ver el catálogo. Pedíselo al administrador. |
| Veo el catálogo pero no los botones de acción | Te falta el permiso para validar (*Can change Cobertura*). |
| *"Elegí la cobertura en la que se unifica."* | No seleccionaste ninguna cobertura de destino. Elegí una sugerencia o buscala. |
| No encuentro la cobertura de destino en el buscador | Solo aparecen coberturas **habilitadas**. Si la que buscás está pendiente, validala primero con **Es nueva**. |
| Unifiqué por error | Contactá al soporte de SiTu. |

---

**Ver también:** [Permisos y grupos](/tutoriales/administracion/permisos)

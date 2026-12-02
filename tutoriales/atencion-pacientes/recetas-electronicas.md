---
title: Recetas electrónicas
description: Cómo preparar tu cuenta y registrar recetas electrónicas y otras prescripciones desde SiTu
published: false
date: 2026-12-02T00:00:00.000Z
tags: recetas, prescripciones, mi cuenta, matrícula, demanda
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Recetas electrónicas

Desde SiTu podés emitir **recetas electrónicas** durante la atención de un paciente. Hay dos tipos:

- **Receta de medicamentos:** se buscan los medicamentos en el vademécum y se indica cantidad y posología.
- **Otras prescripciones:** indicaciones en texto libre, por ejemplo estudios, prácticas o insumos.

Este tutorial tiene dos partes:

1. **Preparar tu cuenta** (Paso 1): es obligatorio y se hace una sola vez.
2. **Registrar la receta** (Pasos 2 y 3) desde la atención del paciente.

> **Antes de tu primera receta tenés que completar tus datos personales y tu matrícula en "Mi cuenta".** Sin esos datos, SiTu no puede emitir la receta y vas a ver un error al enviarla.
{.is-warning}

---

## Paso 1: Completar tus datos en "Mi cuenta"

La receta electrónica se emite a nombre del profesional, con su documento y su matrícula. Por eso, antes de empezar, revisá que tus datos estén completos.

### 1.1. Entrar a "Mi cuenta"

1. Hacé clic en tu **nombre de usuario**, arriba a la derecha de la pantalla.
2. En el menú que se despliega, elegí **Mi cuenta**.

   <!-- CAPTURA: menú de usuario arriba a la derecha con la opción "Mi cuenta" -->

3. Vas a ver tus datos organizados en **Datos de acceso**, **Datos personales** y **Datos profesionales**.
4. Hacé clic en **Editar**.

   <!-- CAPTURA: pantalla "Mi cuenta" con el botón "Editar" -->

### 1.2. Completar los datos personales

En la sección **Datos personales**, completá como mínimo:

| Campo | ¿Obligatorio para recetar? |
|---|---|
| **Tipo de documento** | Sí |
| **Número de documento** | Sí |
| Nombre y apellido | Sí. Se toman de tu usuario y no se pueden editar desde aquí. Si están vacíos o mal escritos, pedile al administrador que los corrija. |
| CUIL, sexo, fecha de nacimiento, teléfonos | Recomendado |

<!-- CAPTURA: sección "Datos personales" en modo edición -->

### 1.3. Completar los datos profesionales (matrícula)

En la sección **Datos profesionales**:

1. Ingresá tu **Matrícula nacional** y/o tu **Matrícula provincial**. Cargá al menos una; si tenés las dos, cargá ambas.
2. Verificá tus **especialidades**.
3. En **Firma**, subí una imagen de tu firma (por ejemplo, una foto o un escaneo en formato JPG o PNG). Esta firma se incluye en las recetas que emitas.

   <!-- CAPTURA: sección "Datos profesionales" con matrícula nacional, provincial y firma -->

4. Hacé clic en **Guardar cambios**. Vas a ver el mensaje *"Los datos se actualizaron correctamente."*

> Si en **Datos profesionales** aparece *"No tenés datos profesionales asociados."*, tu usuario todavía no está vinculado a un profesional. Pedile al administrador de SiTu que lo configure.
{.is-info}

---

## Paso 2: Registrar una receta de medicamentos

Las recetas se emiten desde el formulario de atención del paciente (**Demanda**).

### 2.1. Abrir la receta

1. Abrí la atención del paciente.
2. En el menú lateral, buscá la sección **Prescripciones** y hacé clic en **Registrar receta**.

   <!-- CAPTURA: menú lateral de la atención con la sección "Prescripciones" -->

3. Se abre la pantalla **Registrar receta electrónica**.

### 2.2. Revisar los datos del paciente y del profesional

En la parte superior se muestran:

- **Paciente:** nombre, documento, **Cobertura** y **N.° de afiliado**. Si la cobertura no está cargada o está desactualizada, usá el botón **Cargar cobertura** o **Actualizar cobertura** (se abre en otra pestaña).
- **Profesional:** tu nombre, documento y tus matrículas (**M.N.** y **M.P.**). **Si tu matrícula no aparece, volvé al Paso 1.**

<!-- CAPTURA: encabezado de la receta con los datos de paciente y profesional -->

### 2.3. Elegir el diagnóstico

En **Diagnóstico prescriptivo**, escribí en el campo **Diagnóstico** al menos **4 caracteres** del código o de la descripción (CIE-10) y elegí el diagnóstico de la lista. En la receta de medicamentos, **el diagnóstico es obligatorio**.

<!-- CAPTURA: búsqueda de diagnóstico CIE-10 -->

### 2.4. Indicar la cobertura de la receta

En **Cobertura de la receta**:

1. En **Financiador**, escribí al menos 4 letras del nombre de la obra social o prepaga y elegila de la lista.
2. Completá el **Número de cobertura** (número de afiliado).

Si el paciente tiene una cobertura cargada en SiTu, estos datos aparecen precargados. Revisá que sean correctos.

<!-- CAPTURA: sección "Cobertura de la receta" -->

### 2.5. Agregar los medicamentos

1. En **Agregar medicamento**, escribí el nombre del medicamento y hacé clic en **Buscar** (o presioná **Enter**).
2. En **Resultados**, hacé clic en el medicamento y la presentación que corresponda. Se agrega a la tabla.

   <!-- CAPTURA: búsqueda de medicamento con resultados -->

3. Para cada medicamento de la tabla, completá:

   | Columna | Qué indicar |
   |---|---|
   | **Cantidad** | Cantidad de envases (mínimo 1). Obligatorio. |
   | **Posología** | Dosis, frecuencia y duración. Por ejemplo: *1 comprimido cada 8 horas durante 7 días*. Obligatorio. |
   | **Sustitución** | Marcado (por defecto) si el farmacéutico puede reemplazarlo por otra marca con la misma droga. Desmarcalo si no se permite. |
   | **Observaciones** | Indicaciones adicionales (opcional). |

4. Repetí la búsqueda para agregar más medicamentos. No se puede agregar el mismo medicamento dos veces.
5. Para quitar un medicamento, hacé clic en el botón rojo con el ícono de la papelera.

<!-- CAPTURA: tabla de medicamentos completa -->

### 2.6. Enviar la receta

1. Revisá todos los datos.
2. Hacé clic en **Enviar receta**. El botón muestra *"Enviando..."* mientras se procesa.
3. Si todo es correcto, se abre el listado de recetas de la atención con la receta nueva en estado **Enviada**.
4. Hacé clic en **PDF** para ver, imprimir o compartir la receta con el paciente.

<!-- CAPTURA: listado de recetas con la receta enviada y el botón "PDF" -->

---

## Paso 3 (opcional): Registrar otras prescripciones

Para indicaciones que no son medicamentos, como estudios, prácticas o insumos:

1. En el menú lateral de la atención, dentro de **Prescripciones**, hacé clic en **Otras prescripciones**.
2. Se abre la pantalla **Registrar otras prescripciones**, con los mismos datos de paciente y profesional.
3. **Diagnóstico** y **Cobertura** son **opcionales** en este tipo de receta. Completalos si corresponde.
4. En **Prescripciones**, hacé clic en **Agregar prescripción** y escribí la indicación. Repetí para agregar más.

   <!-- CAPTURA: pantalla "Registrar otras prescripciones" con prescripciones agregadas -->

5. Hacé clic en **Enviar receta**.

---

## Ver las recetas emitidas

- **Desde la atención:** en el menú lateral, dentro de **Prescripciones**, hacé clic en **Recetas preescriptas**. Se abre el listado de recetas de esa atención.
- **Desde la ficha del paciente:** en el menú lateral, hacé clic en **Recetas electrónicas**. Se abre el listado de todas las recetas del paciente.

El listado muestra cada receta con su **Fecha**, **Estado** y la **Atención** en la que se emitió. En **Acciones**:

- **Detalle:** muestra el contenido completo de la receta.
- **PDF:** abre la receta para imprimir o compartir.

<!-- CAPTURA: listado de recetas electrónicas del paciente -->

### Estados de una receta

| Estado | Significado |
|---|---|
| **Enviada** | La receta se emitió correctamente y está disponible en PDF. |
| **Pendiente de envío** | La receta se está procesando. |
| **Con error** | La receta no se pudo emitir. Ver la sección siguiente. |

---

## Si una receta queda "Con error"

1. En el listado, hacé clic en **Detalle**. Arriba se muestra en rojo el motivo del error.
2. Según el caso:
   - **Editar y reenviar:** abre la receta para corregir los datos (por ejemplo, la cantidad o la cobertura) y volver a enviarla.
   - **Reintentar sin cambios:** vuelve a enviar la misma receta. Sirve cuando el error fue momentáneo, por ejemplo una falla de conexión. Este botón solo aparece si tenés permiso para reintentar.

<!-- CAPTURA: detalle de una receta con error y los botones "Editar y reenviar" y "Reintentar sin cambios" -->

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| *"Debe completar sus datos personales en "Mi Cuenta" antes de enviar recetas electrónicas."* | Completá tus datos personales (Paso 1). |
| *"Debe completar los siguientes datos personales en "Mi Cuenta" para enviar recetas electrónicas: ..."* | El mensaje indica qué dato falta (tipo o número de documento, nombre o apellido). Completalo en **Mi cuenta**. |
| No aparece mi matrícula en la receta | Cargá tu matrícula en **Mi cuenta → Editar → Datos profesionales** y guardá los cambios. |
| *"El usuario autenticado no tiene un profesional asociado."* | Tu usuario no está vinculado a un profesional. Contactá al administrador de SiTu. |
| *"El profesional asociado al usuario se encuentra deshabilitado."* | Tu profesional está deshabilitado en el sistema. Contactá al administrador. |
| *"Debe seleccionar un diagnóstico para la receta."* | Elegí un diagnóstico en **Diagnóstico prescriptivo**. |
| *"Debe agregar al menos un medicamento a la receta."* | Buscá y agregá al menos un medicamento. |
| *"Debe indicar la posología."* o *"Debe indicar la cantidad."* | Completá esas columnas en todos los medicamentos de la tabla. |
| *"El medicamento ya fue agregado a la receta."* | Ese medicamento ya está en la tabla. Modificá la cantidad de esa fila. |
| *"Recentral rechazó la receta: ..."* | El sistema de recetas rechazó algún dato. Leé el motivo, corregilo con **Editar y reenviar** y volvé a enviar. |
| No veo la sección **Prescripciones** en la atención | No tenés permiso para emitir recetas o la receta electrónica no está activada en tu institución. Consultá con el administrador. |

---

**Ver también:** [Inteligencia artificial en SiTu](/tutoriales/inteligencia-artificial/introduccion)

---
title: Ficha del paciente
description: Qué información reúne la ficha del paciente y cómo editar sus datos y coberturas
published: false
date: 2026-12-02T00:00:00.000Z
tags: pacientes, ficha, coberturas, puco, historia clínica, referentes
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Ficha del paciente

La **ficha del paciente** reúne en un solo lugar sus datos personales, domicilios, coberturas, referentes, turnos, internaciones e historia clínica.

**Cómo llegar:** buscá al paciente ([Buscar un paciente](/tutoriales/pacientes/buscar-paciente)) y hacé clic en **Ficha**. También se abre desde los formularios de atención y desde el chat de IA (botón **Ficha paciente**).

<!-- CAPTURA: ficha del paciente completa -->

## Qué muestra la ficha

En la pantalla principal (**Datos filiatorios**) vas a ver:

- **Encabezado:** nombre, documento y CUIL.
- **Datos del paciente:** sexo, fecha de nacimiento, teléfonos, email, si es donante y sus **domicilios** (el principal, destacado).
- **Cobertura principal:** obra social o prepaga, número de afiliado, plan y vigencia.
- **Referentes:** familiares o responsables del paciente.
- **Personas a cargo:** pacientes de los que esta persona es referente (por ejemplo, sus hijos).
- **Turnos:** los turnos del paciente.
- **Internaciones:** las internaciones del paciente.

## Menú de la ficha

A la izquierda, en **Navegar**, están las demás secciones. Cada usuario ve solo las que le permiten sus permisos:

| Opción | Qué contiene |
|---|---|
| **Datos filiatorios** | La pantalla principal de la ficha. |
| **Datos clínicos** | Grupo y factor sanguíneo, peso, altura, hematología y antecedentes personales y familiares. |
| **Historial de atenciones** | Todas las atenciones del paciente (historia clínica). Si una atención tuvo consultas a la IA, se ve el botón **Consultas IA**. |
| **Coberturas** | Todas las coberturas del paciente (ver más abajo). |
| **Referentes** | Ver y administrar familiares y responsables. |
| **Documentos** | Documentos clínicos cargados (estudios, informes escaneados). Solo si la institución usa la carga de archivos. |
| **Programa RemediAR** | Entregas de medicamentos del programa. Solo en centros que usan RemediAR. |
| **Recetas electrónicas** | Las recetas emitidas al paciente. Ver [Recetas electrónicas](/tutoriales/atencion-pacientes/recetas-electronicas). |
| **Registro Perinatal** | Controles del embarazo. Aparece en pacientes mujeres mayores de 13 años. |
| **Odontograma** y **Tejidos blandos bucales** | Registros odontológicos. |

## Editar los datos del paciente

1. En la ficha, hacé clic en **Editar**.
2. Se abre **Modificación de datos filiatorios**, con las mismas secciones que el alta: datos personales, contacto y domicilios.
3. Corregí lo necesario y hacé clic en **Guardar**.

> El **tipo y número de documento no se pueden modificar** desde esta pantalla. Si están mal cargados, consultá con el administrador de SiTu.
{.is-info}

## Coberturas del paciente

### Desde la ficha

En el recuadro de la cobertura principal hay tres botones:

- **Editar cobertura principal:** corregir número de afiliado, plan o fechas.
- **Cargar cobertura principal** (o **Cambiar cobertura principal**): registrar una cobertura nueva como principal.
- **Ver coberturas:** abre la pantalla con todas las coberturas.

### Pantalla Coberturas

<!-- CAPTURA: pantalla "Coberturas" del paciente con el botón "Consultar PUCO" -->

Muestra las coberturas vigentes del paciente con **Cobertura**, **Nro afiliado**, **Plan**, **Fuente**, **Estado** y **Verificada**. Desde acá podés:

- **Consultar PUCO:** consulta en el padrón nacional qué coberturas tiene el paciente y las actualiza en SiTu. Se muestra la fecha de la **Última consulta al PUCO**.
- **Agregar cobertura:** cargar una cobertura a mano.
- **Marcar como principal**, **Editar** o **Dar de baja** cada cobertura, con los botones de la columna **Acciones**.
- **Ver histórico:** muestra también las coberturas que ya no están vigentes.

Al consultar el PUCO, SiTu informa el resultado. Por ejemplo, *"El PUCO informó 2 cobertura(s): ..."* o *"El PUCO no informa coberturas para el paciente."* Si el padrón ya no informa una cobertura que estaba cargada, se da de baja automáticamente.

> Una cobertura con la etiqueta **Pendiente de revisión** llegó del PUCO y todavía no fue validada en el catálogo. Se puede usar igual; el administrador la revisa en el [Catálogo de coberturas](/tutoriales/administracion/catalogo-coberturas).
{.is-info}

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| No veo el botón **Editar** | No tenés permiso para modificar pacientes. Consultá con el administrador. |
| No aparece alguna opción del menú **Navegar** | Depende de tus permisos o de la configuración del centro. Consultá con el administrador. |
| *"La consulta de Coberturas (PUCO) no está habilitada."* | La consulta al padrón no está activada en la institución. Cargá la cobertura a mano con **Agregar cobertura**. |
| *"No se pudo consultar el PUCO (...)"* | El padrón no respondió. Intentá más tarde o cargá la cobertura a mano. |
| El paciente tiene la cobertura duplicada | Dá de baja la que sobra desde **Coberturas**, o avisá al administrador para que unifique las coberturas en el catálogo. |

---

**Ver también:** [Buscar un paciente](/tutoriales/pacientes/buscar-paciente) · [Dar de alta un paciente](/tutoriales/pacientes/nuevo-paciente)

---
title: Dar de alta un paciente
description: Cómo registrar un paciente nuevo en SiTu con sus datos personales, domicilio, cobertura y referentes
published: false
date: 2026-12-02T00:00:00.000Z
tags: pacientes, alta, nuevo paciente, domicilio, cobertura, referentes
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# Dar de alta un paciente

Cuando un paciente no está registrado en SiTu, hay que darlo de alta antes de asignarle un turno o atenderlo.

**Disponible en:** menú **Nuevo paciente**, o botón **Nuevo** en la pantalla de búsqueda.

> **Buscá siempre al paciente antes de darlo de alta** ([Buscar un paciente](/tutoriales/pacientes/buscar-paciente)). Si se registra dos veces, su historia clínica queda dividida.
{.is-warning}

## Paso a paso

La pantalla **Nuevo Paciente** tiene varias secciones. Completalas en orden y al final hacé clic en **Guardar**.

<!-- CAPTURA: pantalla "Nuevo Paciente" completa -->

### 1. Datos Personales

| Campo | ¿Obligatorio? | Detalle |
|---|---|---|
| **Tipo de documento** | Sí | DNI, pasaporte, certificado de nacimiento, etc. |
| **Número de documento** | Sí | Sin puntos. No hace falta con *Interno provisorio* (ver más abajo). |
| **CUIL** | Sí | 11 números, con o sin guiones (ejemplo: 20-12345678-3). No es obligatorio con *Interno provisorio* ni con *Certificado de nacimiento*. |
| **Nombre** y **Apellido** | Completalos siempre | Como figuran en el documento. |
| **Sexo** | Completalo siempre | Se usa en reportes y en la receta electrónica. |
| **Fecha de nacimiento** | Completala siempre | Define si el paciente es menor de edad (ver Referentes). |
| **Nacionalidad** | No | |
| **Donante** | No | |

> **Paciente sin documento:** si el paciente no tiene documento a mano (por ejemplo, ingresa inconsciente por guardia), elegí el tipo **Interno provisorio**. SiTu le genera un número automáticamente. Cuando se conozca el documento real, actualizá los datos.
{.is-info}

### 2. Datos de Contacto

Completá **Telefono**, **Telefono Alternativo** y **Email**. No son obligatorios, pero son necesarios para avisarle al paciente de sus turnos.

### 3. Domicilios

Hay que cargar **al menos un domicilio**.

1. Hacé clic en **Agregar domicilio**.
2. Completá **Tipo**, **Calle**, **Número** y, si corresponde, **Piso**, **Departamento** y **Código Postal**.
3. Elegí en orden **País**, **Provincia**, **Partido** y **Localidad**. Cada lista se habilita después de elegir la anterior.
4. El primer domicilio queda como **Principal**. Si cargás varios, marcá cuál es el principal.

<!-- CAPTURA: sección "Domicilios" con un domicilio cargado -->

### 4. Afiliación (cobertura)

Si el paciente tiene obra social o prepaga, elegí la **Cobertura** y completá **Nro Afiliado** y, si los tenés, **Plan**, **Empresa**, fechas de emisión y vencimiento. Esta cobertura queda como la principal del paciente.

Si no tiene cobertura, dejá la sección sin completar.

### 5. Referentes

Los referentes son familiares o personas a cargo del paciente (por ejemplo, madre, padre o tutor). **Deben estar registrados en SiTu como pacientes.**

1. Elegí el **Tipo de referente**.
2. En **Referente**, buscá a la persona.
3. Agregá un **Comentario** si hace falta.
4. Hacé clic en **Agregar Referente**. Se suma a la tabla de abajo. Podés agregar varios.

<!-- CAPTURA: sección "Referentes" con un referente agregado -->

> **En pacientes menores de 18 años, cargar al menos un referente es obligatorio.** Si el referente no está registrado, dalo de alta primero como paciente.
{.is-warning}

### 6. Guardar

Hacé clic en **Guardar**. Si todo está correcto, se abre la [ficha del paciente](/tutoriales/pacientes/ficha-paciente) recién creada. Si falta algún dato, el sistema indica qué corregir.

## Problemas frecuentes

| Mensaje o situación | Qué hacer |
|---|---|
| *"Debe completar el número de documento."* | Completá el número, o elegí *Interno provisorio* si el paciente no tiene documento. |
| *"Debe completar el CUIL."* | El CUIL es obligatorio salvo con *Interno provisorio* o *Certificado de nacimiento*. |
| *"El CUIL debe tener 11 dígitos."* o *"El CUIL solo debe contener números y guiones."* | Revisá el CUIL. Ejemplo válido: 20-12345678-3. |
| *"Debe cargar al menos un domicilio."* | Hacé clic en **Agregar domicilio** y completalo. |
| *"Primero debe seleccionar un país"* (o provincia, o partido) | Elegí los datos del domicilio en orden: país, provincia, partido y localidad. |
| No se cargan las listas de provincia o localidad | Falta un permiso en tu usuario. Consultá con el administrador (ver [Permisos y grupos](/tutoriales/administracion/permisos)). |
| *"En pacientes menores de edad, debe seleccionar obligatoriamente referentes."* | Agregá al menos un referente en la sección **Referentes**. |
| *"Seleccionó un referente duplicado."* | Esa persona ya está en la tabla de referentes. |
| El sistema indica que el documento o el CUIL ya existe | El paciente ya está registrado. Buscalo y usá esa ficha. |

---

**Ver también:** [Buscar un paciente](/tutoriales/pacientes/buscar-paciente) · [Ficha del paciente](/tutoriales/pacientes/ficha-paciente)

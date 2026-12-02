---
title: Guía para agentes (estructura de la wiki)
description: Reglas internas para crear y organizar tutoriales en la wiki de SiTu
published: false
date: 2026-12-02T00:00:00.000Z
tags: interno
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---

# AGENTS.md

Instrucciones para quien cree o edite guías en esta wiki (personas o agentes de IA).

## Qué es este repositorio

Es el contenido de la **wiki de SiTu** (Wiki.js 2), donde se publican los tutoriales para los clientes del sistema SiTu.

- Wiki.js está conectado a este repositorio con el módulo de almacenamiento **Git**, en modo **bidireccional**, sobre la rama `main`.
- Todo `.md` que llega a `main` se importa como página de la wiki. Lo que se edita en la wiki vuelve al repo como commit (autor "Administrator", mensajes `docs: create/update/rename ...`).
- **La ruta del archivo es la URL de la página**, sin la extensión: `tutoriales/atencion-pacientes/recetas-electronicas.md` → `/tutoriales/atencion-pacientes/recetas-electronicas`. Mover o renombrar un archivo cambia la URL.
- Los tutoriales se basan en el código del sistema, que está en el repositorio **`juanferreyra/turnos`** (Django en `src/django/`, PHP legado en `src/php/`). Antes de escribir una guía, leé las pantallas reales (templates, formularios, vistas y mensajes de error) para usar los nombres exactos de menús, botones y campos.

## Estructura

```
home.md                          ← página de inicio con el índice de todas las guías
documentos-descargas/            ← PDFs descargables
logo.png, logo-dark.png, icono.png
tutoriales/
└── <grupo>/                     ← una carpeta por grupo de guías
    ├── <guia>.md                ← la guía
    └── <guia>/                  ← carpeta con el MISMO nombre que la guía, solo para sus imágenes
        └── <imagen>.png
```

Ejemplo real:

```
tutoriales/
├── primeros-pasos/
│   ├── iniciar-sesion.md
│   ├── iniciar-sesion/
│   │   ├── inicio_sesion.png
│   │   └── seleccion_centro.png
│   ├── menu-principal.md
│   └── menu-principal/
└── ...
```

### Grupos

Los grupos se organizan según **lo que hace el usuario**, no según cómo está programado el sistema. El orden y los nombres de las secciones de `home.md` coinciden con estas carpetas:

| Carpeta | Sección en `home.md` | Qué va acá |
|---|---|---|
| `primeros-pasos/` | Primeros pasos | Lo que usa cualquier usuario: iniciar sesión, recuperar contraseña, menú principal, Mi cuenta, avisos generales (backup nocturno). |
| `pacientes/` | Pacientes | Buscar, dar de alta y editar pacientes, ficha, coberturas del paciente, historia clínica, RemediAR. |
| `turnos-agenda/` | Turnos y agenda | Asignar y confirmar turnos (programados, demanda, grupos/talleres), llamador de sala de espera. |
| `atencion-pacientes/` | Atención de pacientes | Formulario de atención (demanda/consultorio), evoluciones, comentarios privados, recetas electrónicas. |
| `internacion/` | Internación | Internar, censo, evoluciones, estudios, indicaciones médicas, egreso, epicrisis. |
| `inteligencia-artificial/` | Inteligencia artificial | Todas las funciones de IA (aunque se usen dentro de Atención o Internación). |
| `reportes/` | Reportes | Ocupación, giro cama, turnos por centro, tiempos de espera, consumo por cobertura. |
| `administracion/` | Administración | Tareas de administradores: usuarios, permisos, profesionales, especialidades, servicios, agendas, feriados y licencias, camas, sectores, catálogo de coberturas. |

Las carpetas sin guías todavía no existen; se crean al agregar la primera guía del grupo. Si una guía no encaja en ningún grupo, consultar antes de crear uno nuevo.

### Reglas

1. **Toda guía va dentro de un grupo**: `tutoriales/<grupo>/<guia>.md`. No dejar guías sueltas en `tutoriales/`.
2. **Las imágenes de una guía van en una carpeta con exactamente el mismo nombre que el `.md`**, al lado de él. No usar sufijos como `_img`.
3. **Si el grupo necesita una página de presentación**, se llama `introduccion.md` y va dentro de la carpeta del grupo. Nunca crear `tutoriales/<grupo>.md` al lado de la carpeta `tutoriales/<grupo>/`.
4. **Nombres de carpetas y de guías**: en español, minúsculas, palabras separadas con **guion medio** (`recetas-electronicas`), **sin tildes, sin ñ, sin espacios**.
5. **Nombres de imágenes**: minúsculas, sin tildes, sin ñ ni espacios, en el orden de los pasos (por ejemplo `alta_usuario_paso1.png`). Formato PNG o JPG.
6. Los PDFs descargables van en `documentos-descargas/`.

## Formato de cada guía

### Encabezado (front matter)

Wiki.js lee este bloque. Va al principio de cada `.md`:

```markdown
---
title: Recetas electrónicas
description: Una línea que explique para qué sirve la guía
published: false
date: 2026-12-02T00:00:00.000Z
tags: recetas, prescripciones
editor: markdown
dateCreated: 2026-12-02T00:00:00.000Z
---
```

- Las guías nuevas se suben con **`published: false`**: entran como borrador y no las ven los clientes. Se publican desde la wiki cuando ya tienen las capturas.
- El `title` es el nombre visible de la página: con tildes y bien escrito.

### Imágenes

- Referencia **relativa** a la carpeta de la guía: `![Descripción](recetas-electronicas/paso1.png)`.
- Mientras falte una captura, dejar una marca donde va, describiendo qué debe mostrar:
  `<!-- CAPTURA: ventana "Alta Epicrisis" con el botón "Generar con IA" -->`
  El comentario no se ve en la página publicada. Al subir la captura, reemplazarlo por la imagen.

### Enlaces entre páginas

- Absolutos y **sin `.md`**: `[Recetas electrónicas](/tutoriales/atencion-pacientes/recetas-electronicas)`.
- Un enlace no lleva `!` adelante; con `!` es una imagen.
- No usar anclas a títulos (`#...`), porque Wiki.js genera esos identificadores a su manera. Nombrar la sección en el texto ("ver el Paso 1").

### Contenido y estilo

- Escrito **para el usuario final** (profesionales y personal administrativo), no para desarrolladores: nada de nombres de tablas, URLs internas ni código.
- En español rioplatense con **voseo** ("hacé clic", "completá"), igual que la interfaz de SiTu.
- Estructura recomendada:
  1. Qué permite hacer y dónde está (**Disponible en:** …).
  2. Requisitos previos (permisos, datos que hay que cargar antes).
  3. **Paso a paso** numerado, con los nombres exactos de menús, botones y campos en **negrita**, y marcas de captura.
  4. "Para tener en cuenta" (límites, comportamientos importantes).
  5. **Problemas frecuentes**: tabla *Mensaje o situación | Qué hacer*, con los mensajes de error textuales del sistema.
  6. "Ver también" con enlaces a guías relacionadas.
- Usar los avisos de Wiki.js para destacar información: un bloque `>` seguido de una línea `{.is-info}`, `{.is-warning}`, `{.is-danger}` o `{.is-success}`.

## Al agregar, mover o renombrar una guía

1. Respetar la estructura y los nombres de arriba.
2. **Actualizar el índice en `home.md`** (sección "Instructivos disponibles"). Las guías que todavía no existen se listan como *Próximamente*, sin enlace.
3. **Agregar la guía al menú de navegación de Wiki.js** (ver la sección siguiente). El menú no está en el repositorio: se edita a mano en la wiki, así que hay que avisarle a quien la administra.
4. Si se renombra o mueve, actualizar todos los enlaces que apunten a la ruta vieja y mover también la carpeta de imágenes.
5. Verificar que no queden enlaces ni imágenes rotos:

   ```bash
   python3 - <<'EOF'
   import re, os, glob, urllib.parse
   for p in glob.glob('tutoriales/**/*.md', recursive=True) + ['home.md']:
       for m in re.finditer(r'!?\[[^\]]*\]\(([^)\s]+)\)', open(p, encoding='utf-8').read()):
           t = urllib.parse.unquote(m.group(1).split('#')[0])
           if not t or t.startswith('http'):
               continue
           c = t[1:] if t.startswith('/') else os.path.join(os.path.dirname(p), t)
           if not (os.path.exists(c) or os.path.exists(c + '.md')):
               print('ROTO', p, '->', m.group(1))
   EOF
   ```

6. Subir los cambios en una rama y abrir un PR contra `main`. Al hacer merge, Wiki.js los importa en la siguiente sincronización (o con **Force Sync** desde Administración → Almacenamiento → Git).

## Menú de navegación de Wiki.js

La barra lateral de la wiki usa **navegación estática** (Administración → Navegación → modo *Static Navigation*), para que los clientes vean solo los tutoriales y no todas las carpetas del repositorio. Los menús se guardan en la base de datos de Wiki.js, no en este repositorio.

Estructura del menú: un **Encabezado** (*Header*) por grupo, en el mismo orden que `home.md`, y debajo un **Enlace** de tipo *Página* por guía publicada. Las guías con `published: false` se agregan recién cuando se publican.

| Encabezado | Enlaces (título → página) |
|---|---|
| — | Inicio → `home` |
| Primeros pasos | Iniciar sesión → `tutoriales/primeros-pasos/iniciar-sesion` · Recuperar contraseña → `tutoriales/primeros-pasos/recuperar-contrasena` · Menú principal → `tutoriales/primeros-pasos/menu-principal` · Backup nocturno → `tutoriales/primeros-pasos/backup-nocturno` |
| Pacientes | Buscar un paciente → `tutoriales/pacientes/buscar-paciente` · Dar de alta un paciente → `tutoriales/pacientes/nuevo-paciente` · Ficha del paciente → `tutoriales/pacientes/ficha-paciente` |
| Turnos y agenda | Tipos y estados de turno → `tutoriales/turnos-agenda/introduccion` · Turno programado → `tutoriales/turnos-agenda/turno-programado` · Confirmar llegada → `tutoriales/turnos-agenda/confirmar-turno` · Cancelar o eliminar → `tutoriales/turnos-agenda/cancelar-eliminar-turno` · Turno de demanda → `tutoriales/turnos-agenda/turno-demanda` · Grupos y talleres → `tutoriales/turnos-agenda/grupos-talleres` |
| Atención de pacientes | Recetas electrónicas → `tutoriales/atencion-pacientes/recetas-electronicas` |
| Inteligencia artificial | IA en SiTu → `tutoriales/inteligencia-artificial/introduccion` · Consultar a la IA → `tutoriales/inteligencia-artificial/consulta-ia-atencion` · Reescribir evolución → `tutoriales/inteligencia-artificial/reescribir-evolucion` · Generar epicrisis → `tutoriales/inteligencia-artificial/generar-epicrisis` |
| Administración | Usuarios → `tutoriales/administracion/usuarios` · Permisos y grupos → `tutoriales/administracion/permisos` · Catálogo de coberturas → `tutoriales/administracion/catalogo-coberturas` · Ausencias y días festivos → `tutoriales/administracion/ausencias-feriados` |

Los PDFs de Internación no son páginas: se enlazan desde `home.md`. Si se quieren en el menú, usar un enlace de tipo *URL externa* con la ruta `/documentos-descargas/<archivo>.pdf`.

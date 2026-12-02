---
title: Catálogo de Coberturas
description: Como validar el catalogo de coberturas y asociacion de PUCO
published: true
date: 2026-12-02T18:10:47.107Z
tags: coberturas, financiadores
editor: markdown
dateCreated: 2026-12-01T16:59:07.671Z
---

# Catálogo de coberturas — bandeja de validación y unificación

Menú **ADMINISTRACIÓN → Coberturas** (`/financiadores/catalogo/`).

## Problema que resuelve

El PUCO informa cada cobertura con su propio código y denominación. Cuando el
código no está en el catálogo (típico de las obras sociales provinciales, que no
tienen RNOS de la Superintendencia), antes se daba de alta un financiador nuevo
aunque ya existiera: por ejemplo `O.S.P. BUENOS AIRES (IOMA)` (origen PUCO) y
`IOMA – INSTITUTO OBRA MEDICO ASISTENCIAL` (id 155, origen SSSALUD). Así, los
reportes contaban dos coberturas distintas para la misma.

## Cómo se evita

Al resolver el código que informa el PUCO (`financiadores.puco.resolver_obra_social`):

1. Código `PUCO` ya registrado en `obra_social_codigo`.
2. Código `RNAS` importado (comparando solo dígitos).
3. **Sigla** de la denominación (`O.S.P. BUENOS AIRES (IOMA)` → `IOMA`) que
   coincide con el nombre corto de **un único** financiador habilitado: se usa
   ese y el código `PUCO` queda como **vínculo pendiente de confirmar**
   (`obra_social_codigo.revisado = False`).
4. Si no hay coincidencia: alta automática pendiente de validar (`origen=PUCO`,
   `revisado=False`, `habilitado=False`).

Si el financiador encontrado fue unificado en otro, se usa el vigente.

## Bandeja

| Pestaña | Qué muestra | Acciones (`change_obrasocial`) |
|---|---|---|
| Pendientes de validar | Altas sin revisar, con **posible equivalente** (por sigla o por nombre parecido) y cantidad de pacientes | **Es la misma que…** (unificar) · **Es nueva** (valida y habilita) |
| Vínculos por sigla a confirmar | Códigos vinculados automáticamente por sigla | **Es correcto** · **No corresponde** (el código pasa a una cobertura nueva pendiente, con las coberturas de pacientes que llegaron por él) |
| Habilitadas | Coberturas aceptadas en SITU | Unificar con otra · editar en el admin |
| Todas / Unificadas | Todo el catálogo / los duplicados ya unificados | — |

Búsqueda por nombre, sigla o código. Permisos: `financiadores.view_obrasocial`
para ver y `financiadores.change_obrasocial` para validar y unificar
(registrados como Utilizables en `situr_auth.0041`).

## Unificación (`financiadores.catalogo.unificar(duplicado, destino)`)

Todo lo que apunta al duplicado pasa al destino, en una transacción:

- códigos (`obra_social_codigo`), así las próximas consultas al PUCO resuelven
  directo al destino;
- coberturas de pacientes; si el paciente ya tenía vigente el destino, queda una
  sola (se completan los datos vacíos, se conserva la verificación más reciente
  y, si la duplicada era la principal, la que queda pasa a serlo);
- turnos (`turno.idobra_social`), internaciones, coberturas aceptadas por
  consultorio (sin repetir la del destino), vínculo con Recentral (si el destino
  no tiene) y la tabla legacy `reclamo.idobrasocial`.

El duplicado queda deshabilitado, revisado y con `unificada_en` = destino. Como
todos los registros quedan apuntando al mismo financiador, los reportes (Django
y PHP) lo cuentan una sola vez sin cambios en sus consultas.

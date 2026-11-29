# Inventario de pruebas · Sprint 3

Casos de prueba de **HU06 Consultar la información detallada de coleccionista**, **HU07 Crear un álbum** y **HU08 Asociar tracks con un álbum**. Salen de los criterios de aceptación de [#6](https://github.com/manuel-jose-marin/vinilos-mobile/issues/6), [#7](https://github.com/manuel-jose-marin/vinilos-mobile/issues/7) y [#8](https://github.com/manuel-jose-marin/vinilos-mobile/issues/8), con el plan de la sección 2.6 de la [estrategia de pruebas](Estrategia-pruebas-Sprint-3). Cada caso dice qué criterio cubre y cómo se prueba: con Espresso o a mano. El reporte de defectos está en la sección [Defectos del Sprint 3](#defectos-del-sprint-3).

**Entorno:** emulador o dispositivo con Android 5.0 (API 21) o superior y las animaciones del sistema desactivadas para Espresso. El backend es BackVynils en Render (`https://backvynils-grupo5.onrender.com/`) con los datos de `scripts/seed-backvynils.sh`.

**Datos de prueba:**

| Dato | Origen | Casos |
|---|---|---|
| "Manolo Bellon": 3502457896, manollo@caracol.com.co, favorito Rubén Blades, álbum Buscando América ($35 COP, Disponible) y comentarios | Base inicial | HU06-01 a HU06-08 |
| Álbum `E2E <marca de tiempo>`, que la prueba crea y borra al terminar | `AlbumCreateTest` y `AddTrackTest` | HU07-10, HU08-01 a HU08-08 |
| Red cortada | `adb shell cmd connectivity airplane-mode enable` | HU06-09, HU07-11, HU08-09 |

## Resumen

| HU | Casos | Espresso | Unitarias sin Espresso | Manuales |
|---|---|---|---|---|
| HU06 Detalle de coleccionista | 10 | 7 | 1 | 2 |
| HU07 Crear un álbum | 12 | 6 | 3 | 3 |
| HU08 Asociar tracks | 11 | 6 | 3 | 2 |
| **Total** | **33** | **19** | **7** | **7** |

"Unitarias sin Espresso" son casos cuya lógica cubre una prueba unitaria y que, además, se revisan a mano en la interfaz.

## HU06 · Consultar la información detallada de coleccionista

| ID | Criterio | Caso | Pasos | Resultado esperado | Tipo y prueba |
|---|---|---|---|---|---|
| HU06-01 | 1 | Ver los datos del coleccionista | Tocar "Manolo Bellon" en Coleccionistas | Se ven iniciales "MB", nombre, número de álbumes, teléfono y correo | Espresso: `CollectorDetailTest.detailShowsTheCollectorData` |
| HU06-02 | 2 | Llamar desde el detalle | Tocar el teléfono | Se abre el marcador con 3502457896 | Manual |
| HU06-03 | 3 | Escribir un correo desde el detalle | Tocar el correo | Se abre la app de correo con la dirección | Manual |
| HU06-04 | 4 | Ver los artistas favoritos | Abrir el detalle | Rubén Blades aparece con foto y nombre | Espresso: `favoritePerformersShowRubenBlades` |
| HU06-05 | 5 | Abrir un favorito | Tocar Rubén Blades | Se abre el detalle del artista | Espresso: `tappingAFavoriteOpensTheArtistDetail` |
| HU06-06 | 6 | Ver la colección | Desplazarse a la colección | Buscando América con portada, artista, año, $35 COP y "Disponible" con ícono | Espresso: `collectionShowsTheAlbumWithPriceAndStatus` |
| HU06-07 | 7 | Abrir un álbum de la colección | Tocar Buscando América | Se abre el detalle del álbum | Espresso: `tappingAnAlbumOpensItsDetail` |
| HU06-08 | 8 | Ver los comentarios | Desplazarse a los comentarios | Se ven con su calificación, sin campo para escribir | Espresso: `commentsAreShownReadOnly` |
| HU06-09 | 9 | Error sin conexión y reintento | Modo avión, tocar un coleccionista, quitar el modo avión y tocar "Reintentar" | Mensaje de error con "Reintentar"; al reintentar carga el detalle | Unitaria: `CollectorDetailViewModelTest`, y revisión manual |
| HU06-10 | — | Volver al listado (también HU05-07, pendiente del Sprint 2) | Tocar la flecha de regreso | Se vuelve al listado de coleccionistas | Espresso: `backReturnsToTheCollectorList` |

## HU07 · Crear un álbum

| ID | Criterio | Caso | Pasos | Resultado esperado | Tipo y prueba |
|---|---|---|---|---|---|
| HU07-01 | 1 | Abrir el formulario | Tocar "Nuevo álbum" | Formulario con los 6 campos obligatorios marcados con "*" | Espresso: `AlbumCreateTest.newAlbumOpensFormWithRequiredFields` |
| HU07-02 | 2 | Listas de Género y Sello | Abrir cada lista | Se ven los valores que acepta el API | Espresso: `dropdownsShowTheValuesAcceptedByTheApi` |
| HU07-03 | 3 | Vista previa de la portada | Pegar una URL de imagen válida | Se ve la vista previa | Manual |
| HU07-04 | 4 | Portada que no carga | Pegar `https://example.invalid/x.jpg` | "No se pudo cargar la imagen" | Manual |
| HU07-05 | 5 | Campos vacíos | Tocar "Crear álbum" con el formulario vacío | Error bajo cada campo y no se envía | Espresso: `emptyFormShowsAnErrorUnderEachFieldAndIsNotSent`; unitaria: `AlbumFormValidatorTest` |
| HU07-06 | 6 | URL sin `https://` | Escribir `http://…` y crear | "Ingresa una URL válida (https://…)" y no se crea | Espresso: `coverWithoutHttpsShowsErrorAndIsNotSent`; unitaria: `AlbumFormValidatorTest` |
| HU07-07 | 7 | Fecha futura | Elegir mañana y crear | "La fecha no puede ser futura" | Unitaria: `AlbumFormValidatorTest` (ayer, hoy, mañana), y revisión manual |
| HU07-08 | 8 | Límite de la descripción | Pegar un texto más largo que el límite | Se ve el contador y no se supera el límite | Unitaria: `AlbumFormValidatorTest`, y revisión manual |
| HU07-09 | 9 | Sin doble envío | Tocar "Crear álbum" dos veces con datos válidos | "Guardando…", formulario deshabilitado y un solo envío | Unitaria: `CreateAlbumViewModelTest` (doble envío), y revisión manual |
| HU07-10 | 10 | Crear el álbum | Llenar el formulario y crear | Vuelve al listado, "Álbum «X» creado" y el álbum aparece | Espresso: `validFormCreatesAlbumAndShowsItInTheList`; unitaria: `CreateAlbumViewModelTest` |
| HU07-11 | 11 | Error del servidor | Modo avión y crear | Mensaje de error, el formulario conserva los datos y se puede reintentar | Manual; unitaria: `CreateAlbumViewModelTest` (error conserva los datos) |
| HU07-12 | 12 | Cancelar | Tocar "Cancelar" y, en otra prueba, la flecha | Vuelve al listado sin crear | Espresso: `cancelReturnsToTheListWithoutCreating`, `backArrowReturnsToTheListWithoutCreating` |

## HU08 · Asociar tracks con un álbum

| ID | Criterio | Caso | Pasos | Resultado esperado | Tipo y prueba |
|---|---|---|---|---|---|
| HU08-01 | 1 y 2 | Abrir la hoja | En el detalle, tocar "Agregar track" | Hoja inferior con el nombre del álbum y los campos con su texto de ayuda | Espresso: `AddTrackTest.addTrackOpensTheSheetWithTheAlbumNameAndRequiredFields` |
| HU08-02 | 3 | Campos vacíos | Tocar "Agregar" vacío | Error bajo cada campo y no se envía | Espresso: `emptyFormShowsAnErrorUnderEachFieldAndIsNotSent`; unitaria: `TrackFormValidatorTest` |
| HU08-03 | 4 | Nombre de más de 100 caracteres | Escribir 101 caracteres y agregar | Error de longitud máxima | Unitaria: `TrackFormValidatorTest` (99, 100 y 101), y revisión manual |
| HU08-04 | 5 | Duración con formato inválido | Escribir `6.31` y agregar | "Usa el formato mm:ss, por ejemplo 04:15" | Espresso: `durationWithInvalidFormatShowsErrorAndIsNotSent`; unitaria: `TrackFormValidatorTest` |
| HU08-05 | 6 | Segundos mayores a 59 | Escribir `06:75` y agregar | "Los segundos deben estar entre 00 y 59" | Unitaria: `TrackFormValidatorTest`, y revisión manual |
| HU08-06 | 7 | Botón deshabilitado al guardar | Agregar con datos válidos | El botón queda deshabilitado mientras guarda | Unitaria: `AddTrackViewModelTest` (estado guardando), y revisión manual |
| HU08-07 | 8 | Agregar el track | Llenar y agregar | Se cierra la hoja, "Track «X» agregado", y se actualizan la lista y el contador | Espresso: `validTrackIsAddedAndTheListAndCounterAreUpdated`; unitaria: `AddTrackViewModelTest` |
| HU08-08 | 11 | Cancelar | Tocar "Cancelar" | Se cierra sin agregar | Espresso: `cancelClosesTheSheetWithoutAddingTheTrack` |
| HU08-09 | 9 | Error del servidor | Modo avión y agregar | La hoja sigue abierta con los datos y se ve un error | Manual; unitaria: `AddTrackViewModelTest` (error conserva los datos) |
| HU08-10 | 10 | Teclado abierto | Escribir en un campo | "Cancelar" y "Agregar" siguen visibles | Manual (revisado también en la [revisión de accesibilidad](Accesibilidad-Sprint-3)) |
| HU08-11 | 11 | Tocar fuera de la hoja | Tocar fuera del panel | Se cierra sin agregar | Espresso: `cancelClosesTheSheetWithoutAddingTheTrack` cubre el cierre; tocar fuera se revisa a mano |

## Pruebas automatizadas

| Tipo | Clases del Sprint 3 | Pruebas |
|---|---|---|
| Unitarias | `CollectorServiceTest`, `CollectorRepositoryTest`, `CollectorDetailViewModelTest`, `CollectorAlbumTest`, `AlbumServiceTest`, `AlbumRepositoryTest`, `AlbumFormValidatorTest`, `TrackFormValidatorTest`, `CreateAlbumViewModelTest` y `AddTrackViewModelTest` | 175 en total en `develop`, 0 fallos |
| Espresso | `CollectorDetailTest` (7), `AlbumCreateTest` (7), `AddTrackTest` (5), `AccessibilityTest` (9) y `AccessibilityFixesTest` (5) | Más las 21 de los sprints 1 y 2 como regresión |

## Resultados

- **Unitarias:** 175 de 175 pasan en `develop` (`2f72ba3`), ejecutadas el 28 de noviembre de 2026 con `./gradlew testDebugUnitTest`, al compilar el APK del release.
- **Espresso:** cada clase pasó en el PR que la agregó, en el emulador `Medium_Phone_API_37.0` (API 37) contra Render: `CollectorDetailTest` en [#168](https://github.com/manuel-jose-marin/vinilos-mobile/pull/168), `AlbumCreateTest` en [#167](https://github.com/manuel-jose-marin/vinilos-mobile/pull/167), `AddTrackTest` en [#178](https://github.com/manuel-jose-marin/vinilos-mobile/pull/178), y las de accesibilidad en [#175](https://github.com/manuel-jose-marin/vinilos-mobile/pull/175) y [#182](https://github.com/manuel-jose-marin/vinilos-mobile/pull/182) (API 21).
- **Manuales:** los 7 casos manuales y las revisiones manuales de la tabla no tienen todavía un registro de ejecución con evidencia en este inventario. Quedan para la ejecución manual antes de la sustentación.

## Defectos del Sprint 3

| Issue | Historias | Severidad | Defecto | Estado |
|---|---|---|---|---|
| [#169](https://github.com/manuel-jose-marin/vinilos-mobile/issues/169) | HU03, HU04, HU06 | Media | La foto genérica de artista casi no se ve (1.05:1) | Corregido en [#175](https://github.com/manuel-jose-marin/vinilos-mobile/pull/175) |
| [#170](https://github.com/manuel-jose-marin/vinilos-mobile/issues/170) | HU02, HU06 | Baja | Las estrellas de los comentarios tienen 2.83:1 | Corregido en #175 |
| [#171](https://github.com/manuel-jose-marin/vinilos-mobile/issues/171) | HU07 | Media | Las flechas de Género y Sello tienen la misma descripción | Corregido en #175 |
| [#172](https://github.com/manuel-jose-marin/vinilos-mobile/issues/172) | HU06 | Media | Teléfono y correo no dicen la acción | Corregido en #175 |
| [#173](https://github.com/manuel-jose-marin/vinilos-mobile/issues/173) | HU01, HU03, HU05, HU06 | Media | Con texto grande se cortan y enciman los nombres | Corregido en #175 |
| [#174](https://github.com/manuel-jose-marin/vinilos-mobile/issues/174) | HU02, HU04, HU06 | Baja | Los títulos de sección no son encabezados | Corregido en #175 |
| [#181](https://github.com/manuel-jose-marin/vinilos-mobile/issues/181) | HU02, HU04, HU06 | Sin indicar en el issue | Los encabezados no funcionan en Android 5 a 8 y sus pruebas fallan en API 21 | Corregido en [#182](https://github.com/manuel-jose-marin/vinilos-mobile/pull/182) |
| [#183](https://github.com/manuel-jose-marin/vinilos-mobile/issues/183) | HU02, HU04, HU06 | Mejora de desempeño (etiqueta `enhancement`, no `bug`) | Primeros frames lentos al abrir los detalles | Abierto; pasa al backlog |

Ningún defecto es de severidad alta y no queda ningún `bug` abierto, así que nada bloquea el release v3.0.0.

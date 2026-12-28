# Contrato del sitio y de WordPress

## Destino y acceso

- Panel: `https://wp.usinadejusticia.org.ar/wp-admin`.
- Cuenta: la de comunicación, con rol **Editor**. Cada agente usa el acceso que Jair le configuró. Nunca pedir ni mostrar contraseñas en el chat, ni guardarlas en este repositorio.
- Crear siempre una **Entrada** (Entradas → Añadir nueva), nunca una Página.

## Campos a completar

1. **Título** (en español).
2. **Cuerpo**: empieza con la bajada/primer párrafo; no repite el título; intertítulos como H2 reales.
3. **Extracto**: siempre obligatorio. Una o dos oraciones propias que resuman la nota sin copiar literalmente el primer párrafo.
4. **Categoría**: exactamente una de las seis categorías visibles (abajo), o la sección independiente «En los medios» si corresponde.
5. **Etiqueta**: el nombre del medio cuando la nota reseña cobertura periodística (Prensa o En los medios). En el resto, ninguna.
6. **Fecha**: en reseñas de cobertura periodística, la fecha de publicación del artículo original (no la de carga). En un evento viejo, la fecha del evento. En el resto, la de carga.
7. **Imagen destacada**: obligatoria (ver abajo).
8. **Estado**: Publicada si Jair dio el sí explícito para esa nota; si no, Borrador. Nunca «Publicar» sin ese sí.

## Categorías (nombre visible · slug interno → criterio)

Las seis categorías visibles en la web (tabla oficial de Usina, nov. 2026):

- **Historias** · `historias` — Historias de víctimas, sus familiares y sus experiencias.
- **Acompañamiento** · `acompanamiento` — Asistencia, orientación y trabajo directo de Usina con víctimas y familias. Ej.: la nota de Mauro Cubillas.
- **Incidencia** · `incidencia` — Propuestas legislativas, reclamos institucionales, reformas y acciones ante autoridades.
- **Prensa** · `prensa` — Entrevistas, apariciones en medios y repercusiones periodísticas. Ej.: las notas de NewsDigitales sobre la entrevista a Daniel Roggero.
- **Institucional** · `institucional` — Actividades, encuentros, reconocimientos, convenios y novedades de la organización.
- **Archivo de publicaciones** · `observatorio` — Estadísticas, informes, investigaciones y análisis basados en evidencia. En la web se muestra como «Archivo de publicaciones»; el identificador interno en el código y en WordPress sigue siendo `observatorio`. Al hablar con Jair o en textos públicos, usar el nombre visible.

## Sección independiente: En los medios

«En los medios» (`en-los-medios`) es una sección aparte, dedicada a la cobertura que hacen terceros sobre Usina. No es una de las seis categorías ni aparece entre las tarjetas principales. Las entrevistas y apariciones de integrantes de Usina van en **Prensa**. Si una nota parece encajar tanto en Prensa como en En los medios, proponer Prensa y marcarlo en la alerta editorial para que Jair decida. Nunca marcar una categoría y además En los medios sin su indicación.

Ante dos opciones plausibles, decidir por el objeto principal de la nota. La categoría es taxonomía, no tono.

## Imagen destacada (obligatoria)

- **Buscarla en internet.** No tomar sin más la primera imagen del link de origen: suele ser inadecuada, sobre todo con caras de víctimas.
- Criterios: respetuosa y contextual (lugar, institución, tribunal, fiscalía, marcha, símbolo, retrato institucional de un funcionario). Sin contenido gráfico, sin menores, sin escenas del crimen. Foto de la víctima solo si la familia o el uso público institucional la vuelven claramente apropiada, y nunca de la escena del hecho.
- Preferir fuentes con uso permitido (prensa institucional, organismos públicos, Wikimedia Commons con licencia, material de Usina). Registrar fuente y crédito.
- Escribir texto alternativo factual y breve, y el crédito en el epígrafe. Si es una ilustración hecha con IA, decirlo.
- Subirla en «Imagen destacada» de la Entrada para que se muestre con el texto; completar el alt en la biblioteca de medios.
- Si no hay una imagen adecuada: decirlo en una alerta y **no guardar la nota sin imagen**; pedir a Jair que aporte una.

## Lo que el sitio ya hace

El frontend toma las entradas publicadas y se encarga del H1 (desde el título), autor, fecha, tiempo de lectura, datos estructurados, metadatos sociales, sitemap e imagen. No generar código, JSON-LD ni metadatos técnicos. Tras publicar, la nota aparece en el sitio en unos 5 minutos.

## Adjuntos y links

Los documentos de respaldo pueden enlazarse, pero el cuerpo debe explicar lo sustancial. No subir documentos ni imágenes con datos personales de víctimas o menores.

Si el cuerpo se copió a mano, compararlo con el texto aprobado antes de publicar.

# Handoff · Visor de obra v2

[BORRADOR IA — EN REVISIÓN]

Estado al cerrar cada parada. Lo último va arriba.

## Paso previo del plan · Entorno de pruebas (`v2-entorno`, 27–30/11/2026)

- Se hacen los pasos 1, 2, 3, 4, 6 y 7 de la spec 8.
- **El paso 5 (cuentas y permisos) se aplaza hasta que Dirección apruebe la v2.**
  - Hasta entonces, el entorno de pruebas solo lo usa el BIM Manager con su cuenta, que va como JP y en «Equipo» en la hoja de proyectos de pruebas.
  - **Quedan sin verificar** CA-01, CA-02, CA-03, CA-17, CA-27, CA-28, CA-31 y CA-32, y las partes de permisos de CA-24, CA-25 y CA-39 (tabla en la spec 8, «Criterios sin verificar hasta el paso 5»).
  - También la regla de `AGENTS.md` de probar cada función con un usuario sin permiso: la prueba se escribe, pero no se ejecuta hasta el paso 5.
  - **La v2 no se da por terminada sin ellos.**
- **Destino de las copias:** la carpeta de pruebas 08_DESARROLLO › VisorObra. No se usa <carpeta del visor en la unidad compartida>, porque es la de producción: contiene las carpetas del visor de los dos casos, la hoja de proyectos y COMUNICACIONES.
- **Paso 1, copia (27–30/11/2026):** script de Apps Script en un proyecto propio, fuera de git (`.scratchpad/entorno-pruebas/copiar_carpetas.gs`).
  - En el origen solo lee. Escribe con dos llamadas (crear carpeta y `makeCopy`), siempre sobre un destino comprobado dentro de la carpeta de pruebas.
  - Resultado: 1540 archivos y 50 carpetas, 0 saltados, 0 errores. Una primera ejecución se canceló a los 15 s, y la segunda siguió sin duplicar nada.
  - `comparar()` (nombre y tamaño, carpeta a carpeta): CASO-F 0 diferencias. CASO-P solo el tamaño que Drive da al libro antiguo de incidencias; se comprobó celda a celda que el contenido es igual.
- **Paso 2, comprobación (30/11/2026):** listado de las copias con el conector de Drive y `contar_paquete.py`.
  - Coincide con el original: CASO-F 584 láminas y 34 publicaciones válidas (regla v1), y 589 (regla v2); CASO-P 19 láminas y 57 versiones.
  - Las únicas diferencias son 2 archivos (`archivos_en_drive` 1442 → 1444 y `crgeo_en_drive` 38 → 40). Son los 2 `.crgeo` que subió la v1 el 26/11 durante las medidas, después del listado original.
  - Los archivos de control de la copia se emparejaron con los del original por carpeta, nombre y tamaño. Se descargó una muestra de 4 desde la copia (marca, señal «en curso», índice y manifiesto), y es igual byte a byte.
- **Paso 3, libros (30/11/2026):** se corrigen los libros de pruebas del 24/11, no se vuelven a copiar.
  - Comparados celda a celda con producción: CASO-F es igual; CASO-P solo difiere en una marca de lectura del 27/11 (ver más abajo).
  - **Apuntaban a producción:** el JSON de cada comunicación guardaba `com_folder`, `ficha_id` y las capturas con IDs de producción, y lo mismo el enlace «Ficha PDF».
    - El servidor v0.16 escribe en `com_folder` (`Código.gs:420`) y reescribe el archivo de `ficha_id` (`Código.gs:467-468`).
    - Con esos libros, el servidor de pruebas habría sobrescrito las fichas de producción.
  - Se cambiaron 5 celdas, solo en libros de pruebas, por los IDs de las copias: 2 en cada libro de comunicaciones y 1 en la copia del libro antiguo de incidencias de CASO-P.
  - Verificado descargando los libros antes y después: solo cambian esas celdas, con el valor exacto, y no queda ningún ID de producción.
  - En pruebas no hay `_copias` (las copias nocturnas de la v1); las creará el servidor de pruebas.
- **Paso 4, hoja de proyectos de pruebas (30/11/2026):** se corrige la hoja del 24/11 (08_DESARROLLO › VisorObra), que **apuntaba a las carpetas del visor de producción**.
  - «Proyectos»: la columna C apunta a las copias. El BIM Manager va como JP (E) y en «Equipo» (F). Se añaden «Comunidad autónoma» (G, Comunitat Valenciana) y «Municipio» (H, Oropesa del Mar) para los dos casos.
  - «Festivos», 27 filas:
    - los 12 días de la columna Comunitat Valenciana del BOE para 2026 (BOE-A-2025-21667) y para 2027 (BOE-A-2026-21254);
    - los 2 festivos locales de Oropesa del Mar de 2026 (DOGV-C-2025-46326);
    - **2027 local, pendiente**: no se ha podido leer la fuente oficial. Fuentes secundarias citan el BOP de Castellón núm. 136, de 10/11/2026.
  - Las fechas del BOE se leyeron por la posición de cada marca en el PDF, porque el texto de la web pierde las columnas.
  - Verificado exportando la hoja: todas las celdas coinciden con la lista del script.
  - La spec (3.2) dice que los festivos locales no se descuentan. El BIM Manager confirma el 30/11/2026 que se mantiene: los locales y «Municipio» quedan en la hoja solo como dato, y la v2 no los usa.
- **Paso 6, servidor de pruebas (30/11/2026):**
  - Proyecto de Apps Script nuevo, «Visor obra - servidor PRUEBAS», con `Código_pruebas.gs`. Se genera con `.scratchpad/entorno-pruebas/servidor/parchear.py` a partir de la v0.16.
    - No lleva la carpeta de producción por defecto, nunca mueve ni crea la carpeta central, y comprueba el entorno antes de cada petición y de cada tarea.
    - El manifiesto es el mismo que el de producción.
  - Lleva 11 propiedades de pruebas, más `CLIENT_ID`.
    - `comprobarEntorno()` (30/11, 11:42 UTC): 11 OK, todo dentro de 08_DESARROLLO › VisorObra.
  - Client ID de OAuth propio para pruebas, en el mismo proyecto de Google Cloud, con orígenes `http://localhost` y `http://localhost:8765`. El de producción no se toca.
  - Implementación propia (`0.16-pruebas`) y tareas `procesarFichas` y `copiaDiaria` instaladas en el proyecto de pruebas.
  - Copia local de la v1 (`.scratchpad/entorno-pruebas/web/preparar_index.py`): URL y Client ID de pruebas, sin trabajador de servicio y con «[PRUEBAS]» en el título. Se sirve en `http://localhost:8765`.
    - Un vigilante con Playwright comprobó que todas las llamadas van al servidor de pruebas.
  - **Muestra de comunicaciones en la copia de CASO-F**, creada con las mismas llamadas que los botones de la v1 (`.scratchpad/entorno-pruebas/playwright/muestra.js`):
    - COM-0002 incidencia Alta con 2 capturas (En curso), COM-0003 consulta con hilo de 4 mensajes (Respondida), COM-0004 orden (Abierta), COM-0005 envío con adjunto de 9 MB en 2 trozos, COM-0006 aviso (Cerrada), COM-0007 incidencia que pasa por todos los estados (Cerrada) y COM-0008 eliminada por el JP. COM-0001 ya existía.
    - Capturas y adjunto sintéticos, marcados como tales. El token de sesión usado se borró al terminar.
    - Verificado en el libro y en Drive: todo dentro de COMUNICACIONES de pruebas › CASO-F; en <carpeta del visor en la unidad compartida> nada modificado desde las 11:00 UTC.
  - **Defecto de la v1 encontrado:** COM-0008 sigue en «pendiente» de ficha para siempre. La tarea salta las eliminadas, pero no actualiza el libro. Anotado en `como-se-hace-hoy.md` (apartado 7) y como requisito en la spec 3.2, fila «Eliminar».
  - **`quitarTareas()`**, en el servidor de pruebas: quita solo sus dos activadores y dice cuántas fichas quedan pendientes. Se ejecuta cuando no se esté probando; para volver, `instalarTareas()`.
  - **Ejecuciones «En ejecución» de más de una hora** en el panel de Apps Script (30/11, 14:17–15:37, 1–2 s): no pueden seguir ejecutándose, porque Apps Script corta toda ejecución a los 6 min.
    - Hipótesis: el panel no actualizó el estado de ejecuciones con la cola vacía, que terminan en 1–2 s.
    - Se comprueba abriendo cada una (sus registros) y viendo que las siguientes terminan como «Completado». Si una retuviera el bloqueo, las siguientes fallarían con «Lock timeout».
- **Paso 7, nada apunta a producción (30/11/2026):** dos comprobaciones independientes.
  - **Desde dentro**, `comprobarEntorno()` en el servidor de pruebas: sube por los padres de cada ID de las propiedades y de la hoja. Todo dentro de VisorObra y fuera de las `PROHIBIDAS`.
  - **Desde fuera**, `.scratchpad/entorno-pruebas/paso7/comprobar_fuera.py`, con listados del conector de Drive:
    - junta los IDs de las propiedades, de la hoja de proyectos de pruebas y de los dos libros de pruebas (exportados en xlsx), y los cruza con los listados de las copias y con los de producción;
    - 41 usos revisados: todos son de pruebas y ninguno de producción, incluidas las 7 fichas, las capturas y el adjunto de la muestra;
    - `Código_pruebas.gs` y la copia de `index.html` no contienen ningún ID, URL ni Client ID de producción.
  - La pestaña «Registro» de la hoja de pruebas tiene 6 IDs de producción en filas del 20/10/2026. Es historial heredado: el servidor solo añade filas y nunca las lee (`Código.gs:265`). El comprobador fallaría si apareciera uno en una fila posterior al 24/11/2026.
- **RIESGO · reorganización de las carpetas de la unidad compartida:** el entorno de pruebas está bajo `_CEL-RAS_REORGANIZADO › 02_BIM_MANAGER › 08_DESARROLLO › VisorObra`.
  - **Antes de activar la reorganización hay que sacarlo de ahí y actualizar `PROHIBIDAS`**, en el servidor de pruebas y en el script de copia, con las carpetas de producción que resulten.
  - Después, se vuelve a ejecutar `comprobarEntorno()`.
- **Escritura en producción no detectada (27/11/2026):** al medir CASO-P con la v1 a las 10:14, la v1 marcó INC-001 como leída en el libro de producción, y la ficha `INC-001.pdf` de producción se reescribió a las 10:16.
  - Comprobado con la marca de lectura (09:14:39 UTC) y la fecha de modificación de la ficha.
  - Hipótesis del mecanismo: el disparador de fichas, que va cada 5 min. Se comprobaría en el registro del servidor de producción.
  - A partir de ahora, las medidas con la v1 se hacen contra el servidor de pruebas.
- **Pendiente:**
  - festivos locales de 2027 de Oropesa del Mar, cuando se pueda leer el BOP de Castellón;
  - repetir la medida de plano de CASO-P con M19, ahora contra el servidor de pruebas;
  - la v1 nombra cada `.crgeo` con el ID y la fecha del IFC (`Código.gs:747`), así que en las copias volverá a procesar los IFC la primera vez que se abra el modelo.

## Spec aprobada (`v2-spec`, 27/11/2026)

- El BIM Manager aprueba `CR_ESP_VisorObra_PO_v2.0.md`. Sin etiqueta de borrador y con `[REVISADO POR: BIM Manager, 2026-11-27]`.
  - En git va el cargo, no el nombre, porque el repositorio es público.
  - La copia con el nombre del revisor está fuera de git: `.scratchpad/privado/` y la carpeta privada de pruebas de Drive.
- Decisiones de la aprobación:
  - DF externa como comentarista: sí;
  - si la tablet falla el CA-11, usa el modo ligero, sin 3D y con planos solo si se cumple el CA-22 (spec 3.3 y `AGENTS.md`).

**Siguiente:** paso previo del plan (entorno de pruebas, spec 8) y parada 11 (ADR y plan de construcción).

## Parada 8, segunda parte · Puntos ROJO y NARANJA en la spec (`v2-p8.1`, 27/11/2026)

**Hecho**
- Spec y `AGENTS.md`: aplicados los 6 ROJO y los 15 NARANJA del informe; ningún AMARILLO.
- **Decisiones del BIM Manager:**
  - **D-07:** eliminar una lámina la anota en un registro de eliminadas de su publicación, sin mover el PDF. Revit no la vuelve a proponer (comprobado en `script.py:1419-1428`).
  - **D-01:** recuento de CASO-F con la regla de la v2: 589 láminas y 589 versiones (antes 584).
  - **D-02:** copia completa de la carpeta del visor y del libro para las pruebas. Cómo crearla, en la spec 8, «Paso previo del plan».
  - **D-03:** durante el piloto, la v2 escribe en un libro propio; la v1 y la v2 nunca comparten libro.
  - **D-08:** CASO-P vuelve como caso pequeño. Recuento: 19 láminas × 3 versiones, 1 modelo sin vínculos, 3 publicaciones antiguas. Medido en ordenador.
  - **D-16:** los números de comunicación llevan el código del proyecto.
  - **D-20:** el CA-11 falla si la tablet no mejora.
- **Resto, con el arreglo mínimo del informe:**
  - columna «Equipo» (editor de Drive ya no es equipo);
  - lista cerrada de campos a la IA y su registro;
  - CA-12 sin 3D;
  - CA-19 con la fecha de las marcas (27/10/2026);
  - clave del descuento;
  - lámina eliminada con incidencias;
  - «Sin situar»;
  - perder el permiso;
  - conflictos de la cola;
  - dictado solo en los móviles del piloto;
  - contenido del correo;
  - muestra de comunicaciones para el CA-06;
  - documento de Google del acta;
  - archivos procesados comprobados.
  - CA nuevos: del CA-31 al CA-39.
- **`casos/`:**
  - `caso-p.md`;
  - `caso-f.md` con la regla de la v2;
  - recuentos y medidas anonimizados en `datos/`;
  - `contar_paquete.py --eliminadas`;
  - plantilla de dispositivos con CASO-P.
- **Lección 11:** dos casos.

**Medidas de CASO-P en ordenador** (27/11/2026, cable)
- En frío: proyecto 10,6 s; modelo 43,5 s; INC-001 con capturas 2,2 s (referencia para el CA-09).
- El plano M01 (0,3 s) no vale como referencia. Hipótesis: ya estaba abierto al cargar el proyecto.

**Escrituras en producción**
- Medir CASO-P con la v1 escribió filas en «Registro» y la lectura de INC-001. Son las escrituras aceptadas el 26/11.

**Pendiente**
- Paso previo del plan: crear el entorno de pruebas (spec 8).
- Datos del BIM Manager: medidas de iPhone, Android y tablet (ahora también de CASO-P); los tres puntos de control.
- Antes del piloto: el dictado en el dispositivo y las condiciones de datos de la API.
- Repetir la medida de plano de CASO-P con otra lámina (M19).

## Parada 8 · Abogado del diablo (`v2-p8`, 27/11/2026)

**Hecho**
- Un subagente que no escribió la spec la ha revisado. Informe en `.scratchpad/p8_abogado_del_diablo.md` (fuera de git).
- Resultado: 30 puntos (6 ROJO, 15 NARANJA, 9 AMARILLO), cada uno con un ejemplo de fallo y el arreglo mínimo.
- Comprobados en sus fuentes: D-01 (584 frente a 589 láminas), D-03 (numeración COM repetida si conviven dos servidores), D-06 (CA-12 frente a «nunca 3D en el móvil») y D-10 (columna J de «Láminas eliminadas»).
- La spec no se ha cambiado.

**Siguiente**
- El BIM Manager elige qué puntos entran en la spec: «Añade o cambia en la spec los puntos {números}».

## Parada 7 · Cerrar la spec (`v2-p7`, 27/11/2026)

**Hecho**
- Spec `CR_ESP_VisorObra_PO_v2.0.md` cerrada con los 24 acuerdos de la entrevista y las dos decisiones finales:
  - las incidencias de prioridad Alta avisan al momento;
  - crear incidencias desde el móvil se decide con el resultado del prototipo de `.crimg`.
- **Apartado 1.1 corregido:**
  - lo publicado es `sw.js` 0.21 con el servidor v0.16;
  - la v0.23 y el servidor v0.17 se perdieron;
  - los `.crimg` los generaba el visor, no Revit.
- Los «medir en p3» se han sustituido por las cifras de `casos/medidas-ordenador.md`, con cómo se midieron (5.1). Lo que no está medido (móvil, tablet, puntos de control) queda como dato por anotar, sin cifra.
- **CA nuevos, del CA-22 al CA-30:**
  - prototipo de planos en el móvil;
  - avisos al momento y resumen diario;
  - devolver;
  - festivos;
  - eliminar comunicaciones solo el JP;
  - «Personas»;
  - lámina pesada;
  - acta editada en Docs.
- **Riesgos:**
  - el dictado tiene que hacerse en el propio dispositivo antes del piloto;
  - Revit y `_eliminadas`;
  - la DF externa con permiso de editor;
  - el piloto sin usuarios externos;
  - el cupo de correo.
- **`AGENTS.md`:**
  - permisos por nivel de Drive y roles solo para avisar;
  - registro sin audio;
  - excepción del dictado en el dispositivo;
  - CASO-F con 2 modelos y 38 vínculos;
  - planos en el móvil solo si se cumple el CA-22;
  - el paquete de Revit sin `.crimg`.
- `casos/caso-f.md`: C-02 y C-04 resueltos.

**Comprobado en el script de Revit v0.19** (`.scratchpad/v1/revit/script.py`)
- Cada publicación crea su propia carpeta y nunca escribe en las anteriores, así que no toca `_eliminadas`.
- Riesgo: con la opción «nuevas o con revisión cambiada», una lámina cuyo PDF falta en su carpeta se vuelve a proponer para publicar. Hace falta un cambio en Revit, en una tarea aparte.
- El script no genera `.crimg`.

**Pendiente**
- Datos del BIM Manager: medidas de iPhone, Android y tablet; los tres puntos de control.
- Una incidencia con capturas en la copia de pruebas (referencia del CA-09).
- Tareas de Revit aparte: reducir los PDF de más de 30 MB; contar `_eliminadas` como publicado.
- El encabezado de `lecciones.md` sigue citando «v0.23 · servidor v0.17». No se ha cambiado.

**Siguiente: parada 8 (abogado del diablo)**

## Parada 5 · Entrevista sobre la spec (`v2-p5`, 27/11/2026)

**Hecho**
- `docs/entrevista.md`: 24 acuerdos que cierran los PENDIENTE de la spec, las P-05 a P-14 y lo abierto en la REA. Al final, la lista de cambios que hay que hacer en la spec y en `AGENTS.md`.
- `casos/medidas-ordenador.md`: la red de las medidas era el cable del despacho.
- Memoria del asistente: proponer las plantillas de incidencia cuando la v2 esté validada.

**Decisiones que cambian el plan**
- **Permisos:** los tres niveles de Drive de la v1. Los seis roles solo sirven para notificar; los asigna el JP en una pantalla «Personas».
- **Transcripción:** el dictado del teclado, sin audio (cambia el CA-16 y `AGENTS.md`).
- **Planos en el móvil:** se reabren con un prototipo de `.crimg`. Se quedan si abrir IE02-30 tarda menos de 3 s con 4G en móviles reales.
- **Eliminar lámina:** el PDF va a `_eliminadas` y el visor descuenta la eliminación en la marca.
- **Piloto:** solo con cuentas del despacho; las pruebas, solo en la copia de CASO-F.

**Abierto**
- Antes del piloto: comprobar dónde procesan la voz los dictados de Apple y Google (choca con la regla de datos de `AGENTS.md`).
- Confirmar en la parada 7:
  - si las incidencias de prioridad Alta también avisan al momento;
  - cómo se crean incidencias desde el móvil mientras no haya planos.
- Cambio de Revit, en una tarea aparte: reducir los PDF de más de 30 MB.
- La subcarpeta `_eliminadas` la crea el servidor del visor, pero queda dentro del paquete publicado. Hay que comprobar que «Exportar lámina obra» no la toca al volver a publicar.

**Siguiente: parada 7 (cerrar la spec)**

## Parada 4 · REA (`v2-p4`, 27/11/2026)

**Hecho**
- `docs/rea-visor-obra.md`, con la tabla fuente · idea · ¿la adoptamos? · cómo:
  - parte A: Aelion, Dalux Field, Revizto y Autodesk Viewer;
  - parte B: qué se conserva de la v1 (servidor y visor) y qué se reescribe.
- Solo documentación pública, reescrita con nuestras palabras. Sin código.

**Límites**
- Los centros de ayuda de Dalux y Revizto bloquean la lectura automática (403). Lo que se sabe sale de extractos del buscador y de las fichas de App Store.
- De Aelion solo hay una fuente secundaria. No consta que valide antes de guardar.

**Abierto para la parada 5**
- Seis preguntas al final de `docs/rea-visor-obra.md`:
  1. avisos de vencidas;
  2. devolver una respuesta;
  3. incidencias desde el móvil sin plano;
  4. plantillas;
  5. eliminar sin papelera;
  6. `.crimg` en tablet.

**Siguiente: parada 5 (entrevista sobre la spec)**

## Parada 3 · Casos de prueba y medidas de la v1 (`v2-p3`, 26/11/2026)

**Hecho**
- `casos/`: único caso CASO-F. CASO-P se descartó porque su carpeta solo contiene el PROY-X-PE (decisión del BIM Manager).
- Valores esperados de CASO-F sacados de Drive y del libro central, sin usar el código del visor (`casos/scripts/contar_paquete.py`):
  - 584 láminas y 584 versiones;
  - 34 publicaciones válidas de 42;
  - 2 modelos con 38 vínculos y 257 copias;
  - 1 comunicación (COM-0001, envío abierto).
- Medidas en ordenador (Playwright + Edge, 3 en frío y 3 en caliente) en `casos/medidas-ordenador.md`:
  - frío: abrir proyecto 32 s, plano 12,6 s, modelo 9,6 min;
  - caliente: proyecto 0,1 s, plano 2,1 s, modelo 2,9 s.
- Comprobado en pantalla: borrar la lámina 00 dejó ocultas las 6 láminas de la publicación 20261028_1242. No se arregla en la v1 (lo resuelve el BIM Manager desde Revit). Es el requisito CA-21 de la v2 y la lección 23.
- Spec: CA-04, CA-06 y la pregunta 6 de §8 pasan a CASO-F; nuevo CA-21. `AGENTS.md` y la lección 11: único caso CASO-F.
- El repositorio es público: regla nueva en `AGENTS.md`. Se reescribieron `v2-p2` y `v2-p3` con alias (27/11/2026, antes de subir `v2-p3`). La tabla de alias y los originales están en `.scratchpad/privado/`, con copia en la carpeta de pruebas de Drive. El método está en `casos/README.md`, «Datos anonimizados».

**Escrituras en producción aceptadas por el BIM Manager para medir**
- Filas en «Registro».
- Los `.crgeo` de 2 vínculos de CASO-F subidos a `_visor_procesado`.

**Pendiente**
- El BIM Manager anota iPhone, Android y tablet en `casos/medidas-dispositivos.md`.
- Puntos de control plano↔modelo de CASO-F (tabla vacía en `casos/caso-f.md`): los da el BIM Manager.
- Confirmar la red del ordenador en las medidas.
- Medir una incidencia con capturas: COM-0001 no tiene, así que no sirve para CA-09.
- C-02: ¿22 o 21 vínculos? C-04: PDF de 197–260 MB.
- El apartado 1.1 de la spec aún cita la v0.23, el servidor v0.17 y los `.crimg` (para la parada 7).

**Siguiente: parada 4 (REA)**

**Notas**
- Edge solo entra solo con Google una vez cada 10 minutos (hipótesis comprobada solo con los tiempos). `medir_v1.js` separa las repeticiones 11 minutos.
- Listados y descargas de Drive en `.scratchpad/casos-raw/`; Playwright en `.scratchpad/medir/` (fuera de git).
- La primera tanda falló porque Edge se cerró a las 16:40. La causa no está comprobada: no fue el borrado de datos.

## Parada 2 · Cómo se hace hoy (`v2-p2`, 26/11/2026)

**Hecho**
- `docs/como-se-hace-hoy.md`: lista de funciones y reglas de la v1 publicada, con su línea de código, y dudas marcadas como PENDIENTE.
- Apartado 16: funciones de la v0.22–v0.23 que se perdieron y no están en el código (`.crimg` con «range», aviso de versión nueva).
- Lección 22 en `docs/referencia/lecciones.md`: subir a git y a Apps Script el mismo día.

**Decidido por el BIM Manager**
- La base de la v2 es lo publicado: `sw.js` 0.21 y servidor v0.16. La v0.23 y el servidor v0.17 se perdieron.
- Las órdenes solo las emiten la DF y los JP del despacho. El código publicado lo cumple.
- Guardar sin cobertura es un fallo conocido de la v1. No se arregla en la v1; es el CA-10 de la v2.

**Abierto para la parada 5**
- P-05 a P-14 de `docs/como-se-hace-hoy.md`. P-14: ¿hacen falta los `.crimg` solo para la tablet?

**Siguiente: parada 3**
- Medir la v1 publicada (`sw.js` 0.21, servidor v0.16), en ordenador, tablet y móvil, anotando dispositivo, red y hora. (Hecho en la parada 3, solo con CASO-F.)

**Notas**
- `index.html` y `sw.js` de la v1 se leyeron de la raíz de la rama `v2` (iguales a `main`). `Código.gs` está en `.scratchpad/v1/`, fuera de git.
- El encabezado «De la v1 (v0.23 · servidor v0.17 · Revit v0.19)» de `lecciones.md` cita versiones perdidas. No se ha cambiado.
- `.gitignore` estaba en UTF-16 (lo crea así `echo >>` en Windows PowerShell 5.1) y git no ignoraba `.scratchpad/`. Se ha reescrito en UTF-8 y se ha comprobado con `git check-ignore`.
- Git no tenía identidad (nombre y correo) en este equipo, así que la parada 1 se quedó sin commit. El commit de la parada 2 la incluye.

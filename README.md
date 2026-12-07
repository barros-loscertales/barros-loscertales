# Corrector de Exámenes Tipo Test (HTML/JS)

Aplicación 100% local (sin servidor) para corregir exámenes tipo test, gestionar versiones (A/B/C/D) con permutación de preguntas y generar análisis por pregunta y calificaciones.

## Cómo ejecutar
1. Descarga y descomprime el ZIP.
2. Abre `index.html` con tu navegador (Chrome/Firefox/Edge).

> Si tu navegador restringe la lectura de ficheros locales, puedes servirlo con un servidor estático:
> - Python: `python -m http.server 8000` y abre `http://localhost:8000`


## Formatos de entrada (Tab 3)
SI SE OBTIENE UN LISTADO CON LOS "APELLIDOS, NOMBRE DEL ALUMNO" Y EL DNI SEPARADOS POR UN ESPACIO O TABULADOR, SE PUEDE PEGAR EN EL CUADRO O EN UN EDITOR DE TEXTO Y A PARTIR DE AHÍ
INDICAR LA VERSIÓN DEL EXAMEN Y EL VECTOR CON LAS RESPUESTAS A TODAS LAS PREGUNTAS. RECORDAR QUE 0 SIRVE PARA LAS RESPUESTAS EN BLANCO.
### Formato recomendado (con coma + campo de documento de 10 caracteres)
Una línea por estudiante:

`Apellidos, Nombre␠␠[DOC(10 chars)]␠Versión␠Vector`

- El **DOC ocupa exactamente 10 caracteres** (puede incluir espacios; se recorta).
- Si tras el DOC **no hay versión/vector**, el estudiante se marca como **NP** (no presentado).
- El vector debe tener longitud **N** y usar dígitos `0-4` (`0` = en blanco).

Ejemplos (N=5):
- `Pérez López, Ana␠␠12345678X␠A␠13242`
- `García, Juan␠␠          `  (NP: DOC vacío y sin más campos)
- `Martín, Lucía␠␠AB1234567 ␠B␠21342`

### Formato antiguo (compatibilidad)
- `Nombre Apellidos DNI VERSION VECTOR`
- `Nombre Apellidos DNI`  (NP)

## Flujo de uso
1. **Crear plantilla** (Tab 1): formato `pregunta alternativas_correctas` por línea (p.ej. `3 24`).
2. **Configurar versiones** (Tab 2): por cada versión (B/C/D) escribe líneas `posicion_en_version pregunta_original`.
   - Ejemplo: si en B la primera pregunta es la 3 original → `1 3`.
3. **Introducir respuestas** (Tab 3): una línea por estudiante:
   - `Nombre Apellidos DNI VERSION VECTOR`
   - El vector debe tener longitud N y usar dígitos `0-4` (`0` = en blanco).
   - Si alguien no se presenta, puedes poner solo: `Nombre Apellidos DNI`
4. **Análisis** (Tab 4): distribución de respuestas por pregunta ORIGINAL y discriminación U-L (corte 7.5/10).
5. **Calificaciones** (Tab 5): tabla + exportaciones.

## Cambios / mejoras incluidos
- Corrección de bug en tabs (uso seguro de `event`).
- Parsing robusto de líneas de estudiante (evita confundir el vector con el DNI cuando hay >7-8 preguntas).
- Corrección y análisis **por pregunta ORIGINAL** (independiente del orden de cada versión).
- Versiones validadas como permutación 1..N (evita mapeos inconsistentes).
- Exportación de errores considerando versiones.
- Hoja de estilo de impresión básica.

## Archivos
- `index.html` (UI)
- `styles.css` (estilos)
- `app.js` (lógica)


## Cálculo de la nota (penalización por azar)
La nota usa el número de alternativas por pregunta **k** (configurable en la pestaña 1):

**Nota = ((Aciertos − Errores/(k−1)) / N) × 10**, truncada a [0,10].

- k por defecto = 4.
- N = número total de preguntas.
- Blancos (0) no cuentan como error, pero reducen la nota al no sumar acierto.

## Exportaciones
- **Listado notas CSV**: calificaciones y recuentos.
- **Respuestas individuales HTML**: vector coloreado (verde/rojo/gris) en orden de pregunta original.
- **Errores para Excel (CSV)**: filas por error/blanco con columnas Pregunta, Respuesta_alumno, Respuesta_correcta + identificación.
- **Listado de Notas JSON**: exporta plantilla, versiones, estudiantes y k.
- **Imprimir listado (sin nombre)**: versión imprimible sin la columna de nombre.


> Nota: el vector de respuestas codifica alternativas con un dígito por pregunta, por lo que **k debe ser ≤ 9**.


## CSV en Excel y acentos
El archivo "Listado notas CSV" se genera con **UTF-8 + BOM**, lo que mejora la compatibilidad con Excel para mostrar acentos correctamente.

## Guardar/Cargar incluye textos pegados
El archivo de Guardar Datos incluye también:
- El texto pegado en "Plantilla de Corrección"
- El texto pegado en "Respuestas de los Estudiantes"
Al cargar, se restauran automáticamente en sus cuadros de texto.

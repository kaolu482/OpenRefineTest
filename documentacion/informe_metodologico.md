# Informe metodológico
## Limpieza y control de calidad de un catálogo bibliográfico con OpenRefine

### 1. Objetivo

El objetivo de este proyecto fue evaluar la calidad de un conjunto de datos bibliográficos mediante OpenRefine, identificando inconsistencias, variantes de escritura, posibles duplicaciones y campos incompletos.

Se buscó determinar qué modificaciones podían realizarse de manera segura y qué situaciones requerían una verificación adicional antes de intervenir sobre los registros.

### 2. Conjunto de datos

Se trabajó con un conjunto de práctica compuesto por 15 registros bibliográficos.

Los campos analizados fueron:

- Identificador del registro.
- Título.
- Autor.
- Año de publicación.
- Editorial.
- Idioma.

Los datos fueron utilizados con fines didácticos para simular el control de calidad de una exportación de catálogo bibliográfico.

### 3. Herramientas y funcionalidades utilizadas

Se utilizó OpenRefine 3.10.0, aprovechando las siguientes funcionalidades:

- **Facetas:** para examinar la distribución de valores e identificar campos incompletos y variantes.
- **Clustering:** para detectar valores textuales similares que podían representar variantes de una misma forma.
- **GREL:** para transformar y analizar valores mediante expresiones.
- **Expresiones regulares (RegEx):** para identificar patrones y comprobar formatos.
- **Reconciliación con Wikidata:** para contrastar nombres de autores con entidades externas.

### 4. Procedimiento

#### 4.1. Análisis exploratorio

Se examinaron los campos mediante facetas para identificar valores repetidos, variantes de escritura y datos ausentes.

Se detectó un registro sin año de publicación y se observaron distintas variantes en títulos y nombres de autores.

#### 4.2. Normalización

Se utilizaron técnicas de clustering para localizar variantes en los nombres de autores, como diferencias de mayúsculas, acentuación y orden de los elementos del nombre.

También se normalizaron variantes de escritura en los títulos. En la práctica integradora se corrigió la forma «La Invencion de Morel» a «La Invención de Morel».

Las modificaciones se realizaron considerando el contexto de los registros y no únicamente la similitud textual.

#### 4.3. Reconciliación

Se utilizó Wikidata para contrastar nombres de autores con entidades externas.

Los candidatos sugeridos fueron revisados antes de aceptar una correspondencia. Se tuvo en cuenta que una coincidencia de nombre no constituye por sí sola una prueba suficiente de identidad.

#### 4.4. Detección de posibles duplicados

Se identificaron cinco pares de registros con coincidencias en título, autor, año y editorial.

Estos casos se marcaron para revisión, pero no se eliminaron ni fusionaron. Sin información adicional sobre ejemplares, ediciones o historial de catalogación, no era posible determinar si se trataba de duplicaciones accidentales o de registros legítimamente diferenciados.

#### 4.5. Identificación de campos incompletos

Se detectó un registro sin año de publicación.

En lugar de completar el dato mediante una inferencia, se incorporó una observación para indicar que debía verificarse contra una fuente bibliográfica confiable.

#### 4.6. Registro de observaciones

Se agregó una columna auxiliar denominada `observaciones_control` para documentar los casos que requerían intervención posterior.

Esto permitió conservar los registros originales y dejar constancia de los problemas detectados.

### 5. Resultados

Al finalizar el análisis:

- Se conservaron los 15 registros.
- Se identificó un campo de año incompleto.
- Se señalaron cinco pares de posibles duplicados.
- Se corrigió una variante ortográfica en un título durante la práctica integradora.
- Se documentaron los casos que requerían revisión adicional.
- No se eliminaron ni fusionaron registros.

### 6. Criterios y limitaciones

El clustering y la reconciliación se utilizaron como herramientas de asistencia y no como mecanismos de identificación automática definitiva.

La similitud entre valores no garantiza que representen una misma entidad bibliográfica. Del mismo modo, dos registros con campos coincidentes pueden corresponder a ejemplares distintos o a situaciones de catalogación diferentes.

Por este motivo, las decisiones de eliminación, fusión o modificación de datos requieren consultar fuentes adicionales y considerar las políticas institucionales y las normas de catalogación aplicables.

### 7. Reproducibilidad y archivos

Se conservan los siguientes materiales:

- Archivo CSV con los datos procesados.
- Historial de operaciones exportado desde OpenRefine.
- Copia completa del proyecto en formato `.tar.gz`.
- Capturas de pantalla de las distintas etapas del procedimiento.

Estos archivos permiten consultar el resultado del trabajo y revisar las operaciones efectuadas.

---

**Herramienta principal:** OpenRefine 3.10.0  
**Tipo de proyecto:** práctica de limpieza y control de calidad de datos bibliográficos.

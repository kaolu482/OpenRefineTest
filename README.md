# OpenRefineTest
# Limpieza y control de calidad de un catálogo bibliográfico con OpenRefine

## Descripción del proyecto

Este proyecto consiste en el análisis, la limpieza y el control de calidad de un conjunto de datos bibliográficos de práctica mediante OpenRefine.

El objetivo fue identificar inconsistencias en los registros, normalizar variantes de escritura, detectar posibles duplicaciones y señalar campos incompletos que requieren verificación.

## Herramientas utilizadas

- **OpenRefine 3.10.0:** análisis, limpieza y transformación de datos.
- **GREL:** expresiones para el tratamiento y la transformación de valores.
- **Expresiones regulares (RegEx):** identificación de patrones y validación de formatos.
- **Wikidata:** reconciliación de entidades y contraste de autoridades.

## Procedimientos realizados

- Análisis exploratorio de los datos mediante facetas.
- Identificación de variantes en títulos y nombres de autores.
- Agrupamiento de valores mediante clustering.
- Reconciliación de nombres de autores con entidades de Wikidata.
- Normalización de variantes de escritura.
- Detección de registros potencialmente duplicados.
- Identificación de campos incompletos.
- Incorporación de observaciones para los casos que requieren revisión manual.

## Resultados

Se analizaron 15 registros bibliográficos.

- Se identificó un campo de año de publicación incompleto.
- Se detectaron cinco pares de registros potencialmente duplicados.
- Se corrigió una variante ortográfica en un título.
- Se conservaron los 15 registros originales, sin eliminar ni fusionar registros.

Los posibles duplicados se señalaron para su revisión, ya que no se disponía de información suficiente para determinar si correspondían a duplicaciones accidentales, ediciones diferentes o ejemplares asociados a un mismo registro.

## Criterios de trabajo

Las coincidencias textuales y los agrupamientos automáticos se trataron como indicios para la revisión, no como pruebas definitivas de identidad.

Las modificaciones se aplicaron únicamente cuando existía evidencia suficiente. Los casos ambiguos se conservaron para su verificación posterior, teniendo en cuenta la necesidad de respetar los criterios y las políticas de catalogación de la institución.

## Archivos del proyecto

- `capturas/`: capturas de pantalla del proceso.
- `datos/`: archivos de datos originales y procesados.
- `documentacion/`: informe metodológico y capturas del procedimiento.
- `history.json`: historial de operaciones de OpenRefine.
- Archivo `.tar.gz`: copia completa del proyecto de OpenRefine.

Reproducibilidad

Se incluyen el historial de operaciones y la copia del proyecto para permitir la consulta y revisión de las transformaciones realizadas.

Proyecto de práctica realizado con fines de aprendizaje y desarrollo de competencias en gestión y control de calidad de datos bibliográficos.

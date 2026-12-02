# Altimetría Jason-3 y Sentinel-6: laguna Taplacocha

Este repositorio contiene el cuaderno de procesamiento altimétrico y análisis hidrometeorológico de la laguna Taplacocha, ubicada en el Parque Nacional Cajas, Ecuador. Se publica como material complementario de tesis para documentar el procedimiento y facilitar la consulta del código.

## Archivo principal

`Altimetria_J3_S6_Tesis.ipynb`

El cuaderno reúne en un mismo flujo el procesamiento de los productos satelitales y el análisis hidrometeorológico. La segunda parte utiliza directamente las tablas generadas por la primera durante la misma ejecución.

## Contenido

- Descarga y reutilización de productos de Jason-3 y Sentinel-6.
- Selección espacial de observaciones y aplicación de controles de calidad.
- Cálculo de alturas referidas a EGM2008.
- Generación de tablas por muestra y por pasada.
- Comparación entre misiones y elaboración de series mensuales.
- Mapas y gráficas de alturas, correcciones altimétricas y distribución de observaciones respecto a la orilla.
- Análisis de precipitación, temperatura y humedad relativa con registros meteorológicos de ETAPA EP.
- Exportación de resultados, figuras y archivos de auditoría.

## Ejecución

1. Descargar el cuaderno y abrirlo en Google Colab o en un entorno Jupyter con las dependencias necesarias.
2. Revisar las rutas de la configuración inicial.
3. Disponer de los archivos auxiliares requeridos, incluido el polígono de Taplacocha y los registros meteorológicos.
4. En Google Colab, conectar Google Drive cuando se solicite.
5. Completar la autenticación de Earthdata para acceder a los productos de Sentinel-6.
6. Ejecutar las celdas en orden, desde el inicio hasta el final.

En Google Colab, la carpeta principal de trabajo es:

`MyDrive/Altimetria_Cajas_desde_cero`

Las salidas del procesamiento se guardan en:

`resultados_unificados/<identificador_de_ejecucion>/`

El análisis hidrometeorológico utiliza las tablas de esa misma ejecución y guarda sus resultados en:

`uso_restringido_ETAPA/Analisis_Hidrometeorologico_Taplacocha/`

Las gráficas adicionales de series continuas y comparación exploratoria se guardan en:

`exploratorio_series_continuas_ejes_invertidos/`

Las rutas anteriores son relativas a la carpeta de resultados de la ejecución, salvo la carpeta principal de Google Drive.

## Datos y acceso

Este repositorio contiene el código. Su descarga no incluye todos los datos necesarios para ejecutar el análisis.

Los productos satelitales se obtienen mediante las fuentes configuradas en el cuaderno. Algunos accesos requieren autenticación.

Los registros meteorológicos de ETAPA EP están sujetos a restricciones de uso y no se distribuyen en este repositorio. Para reproducir el análisis hidrometeorológico se requiere acceso autorizado a esos archivos.

No deben incorporarse contraseñas, tokens ni otras credenciales al repositorio.

## Consideraciones de interpretación

Las series principales conservan las coordenadas, fechas y alturas de las observaciones aceptadas, sin interpolar los períodos sin datos ni aplicar ajustes entre misiones.

La comparación gráfica con ajuste entre misiones se calcula únicamente sobre una copia y se identifica como exploratoria. No modifica las tablas principales ni las entradas del análisis hidrometeorológico.

Las líneas de las gráficas temporales conectan observaciones disponibles; no representan mediciones durante los intervalos sin datos.

Las relaciones estadísticas con las variables meteorológicas son exploratorias. No constituyen una demostración de causalidad ni una validación hidrométrica independiente de las alturas.

## Estado de la versión

El cuaderno integrado se encuentra en proceso de comprobación mediante una ejecución completa. La versión definitiva asociada a la tesis se identificará mediante una publicación de versión en GitHub una vez revisados los resultados.

## Uso como anexo digital

Este repositorio acompaña la descripción metodológica de la tesis. Para identificar el código consultado, debe indicarse el nombre del cuaderno, la versión publicada y el enlace correspondiente.

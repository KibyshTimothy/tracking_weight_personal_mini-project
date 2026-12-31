# Pipeline y Dashboard de Seguimiento de Peso

[Read in English](README.md)

Un pipeline de datos personal y liviano que transforma registros diarios de peso en un flujo automatizado de Excel → Python → Power BI.

![Dashboard for Tracking Weight Changes](images\weight_dashboard_capture.png)

## Introducción y Problema

Este mini-proyecto nació de una molestia muy concreta: llevar el registro del peso en un bloc de notas del celular durante una dieta se estaba volviendo incómodo, manual y difícil de interpretar. Siendo alguien en transición hacia el análisis de datos, dejar esos datos crudos en un archivo de texto no tenía mucho sentido—así que armé un flujo chico y repetible para seguir las métricas que realmente me interesan.

## Proceso y Arquitectura

1. **Carga inicial y archivo maestro (`weight_log.xlsx`)**  
   Pasé las notas originales del celular a un CSV y lo importé a Excel para crear `weight_log.xlsx` (incluido en el repositorio). En el día a día, este es el archivo con el que más interactúo: solo ingreso el valor de la balanza y el resto de las columnas se calculan solas.

2. **Particionado semanal y validación (`weekly_weight_log_partitioner.ipynb`)**  
   Cuando quiero actualizar los archivos semanales, ejecuto este notebook para leer la hoja `weight_log`, limpiar las exportaciones anteriores en `./generated_excel_files` y generar un archivo de Excel por cada semana (`weight_log_w<N>.xlsx`).  
   - **¿Por qué dividir en archivos semanales?** Aunque Power BI termina combinando la carpeta entera, personalmente me gustó mantener copias semanales en ese formato—sin ningún criterio objetivo estricto, simplemente por preferencia.
   - **Guardián de 7 días completos:** las semanas anteriores se exportan directamente, mientras que la última semana solo se exporta cuando ya tiene los 7 registros diarios. Eso evita que una semana incompleta contamine medidas DAX como la comparación entre el peso inicial y el último promedio semanal.

3. **Capa de visualización (`dashboard.pbix`)**  
   Power BI lee los archivos desde `./generated_excel_files`, los combina y construye el dashboard de arriba usando medidas DAX para la línea de promedio semanal, las tarjetas de variación acumulada/promedio semanal y los promedios de subida y bajada. Al refrescar el informe, los gráficos se actualizan apenas entra una nueva semana completa.

## Hallazgo Analítico Principal: Señal vs. Ruido

Pesarse todos los días genera mucho ruido, y este gráfico demuestra por qué reaccionar a un único dato aislado puede llevar a conclusiones equivocadas. A lo largo de los días aparece un patrón en "serrucho" muy claro: después de 1 o 2 días de subida (generalmente por retención de líquidos, sodio, cambios en el descanso o glucógeno), la siguiente caída suele romper el piso del mínimo anterior. La línea de promedio semanal suaviza esos picos cortos para que el progreso se evalúe por tendencia y no por días sueltos.

## Conclusiones y Reflexiones

Fue un mini-proyecto muy divertido y útil que me permitió conectar Excel, Python y Power BI alrededor de un hábito real que sigo usando hoy en día. No es el dashboard más vistoso ni complejo de un portafolio, ni pretende serlo: muestra exactamente los números que necesito, mantiene la fricción al mínimo y refleja decisiones pragmáticas (como resolver la integridad de los datos en el origen con Python en lugar de pelearme con casos borde en DAX).
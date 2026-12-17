# Desarrollo de una plataforma web educativa para el análisis de datos científicos mediante inteligencia artificial y cómputo de alto rendimiento

**Propuesta de servicio social para tres estudiantes de la Licenciatura en Ciencias de la Computación.** La plataforma está dirigida a estudiantes de licenciatura y posgrado que estudien física de partículas y tengan acceso autorizado al clúster Yuca, aunque no hayan participado en el taller original.

[Descargar la propuesta formal (PDF)](assets/Propuesta-SSU-UNISON-Yuca.pdf) · [Copia en Google Drive (puede requerir acceso)](https://drive.google.com/file/d/1hrXxTzWgiRmitUfWRwTm7AFevt4Md3Ou/view?usp=drivesdk)

La [Licenciatura en Ciencias de la Computación](https://cc.unison.mx/servicio-social/) indica 480 horas por persona en un periodo de seis meses a dos años. Esta propuesta está sujeta al registro y aprobación institucional.

## Plan individual de seis meses

| Etapa | Horas por estudiante | Producto |
| --- | --- | --- |
| Mes 1 | 80 | Diagnóstico con docentes y estudiantes, prototipo y prueba en Yuca |
| Meses 2–5 | 320 | Tres entregas durante 16 semanas de desarrollo |
| Mes 6 | 80 | Taller piloto, evaluación, ajustes, guía e informe individual |

Las semanas de los módulos se cuentan desde el inicio del desarrollo. Distribuye las horas según el calendario autorizado y extiende el cierre si hace falta para completar las 480 horas.

## Tres entregas por participante

| Responsable | Explorador | Procesamiento | Laboratorio de IA |
| --- | --- | --- | --- |
| A · Interfaces | Visor de partículas | Panel de progreso | Comparador de modelos |
| B · Sistemas | Índice de eventos | Ejecución paralela en Slurm | Entrenamiento y registro de métricas |
| C · Análisis y divulgación | Muestra didáctica | Reporte de calidad | Explicación interactiva de anomalías |

Ambos imparten el taller. Evalúen cuántas personas logran explorar un evento e interpretar una gráfica sin ayuda antes y después del taller.

 El [framework de CMS en Python](https://github.com/castaned/ML-integration-CMSSW/tree/opendata_dev) procesa datos en Yuca. La interfaz en GitHub Pages permite explorar eventos, preparar entrenamientos y analizar resultados.

## Cómo conectar la página con el clúster

**Ruta base · GitHub Pages y archivos locales**

1. En el navegador, crea un formulario que genere una configuración YAML descargable. Puedes usar TypeScript, React y Plotly para los controles y las gráficas.
2. En JupyterLab de Yuca, carga y valida el YAML con Python. Envía el trabajo a Slurm. Los nodos de cómputo leen los datos y escriben los resultados en Lustre.
3. Exporta desde Python un resumen JSON o CSV con la etiqueta de corrida, fecha de actualización y datos para las gráficas. Descárgalo desde JupyterLab y ábrelo con **Cargar resultados** en la página. Procesa el archivo en el navegador sin subirlo al repositorio.

[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) sirve la interfaz estática. El panel muestra el último archivo cargado. Para actualizarlo, genera e importa un nuevo resumen.

**Ampliación opcional · Servidor en Yuca**

[ACARUS](https://acarus.unison.mx/software/) ofrece JupyterLab mediante Open OnDemand. Durante el primer mes consulta si admite aplicaciones web propias, acceso autenticado y envío de trabajos desde la sesión. Si ACARUS habilita esa vía, conecta la interfaz a una API de FastAPI dentro de la sesión autorizada para enviar trabajos y consultar el progreso en vivo. Las tres entregas se pueden completar con la ruta base.

## 1. Explorador gráfico de eventos { #p1 }

**¿Cómo se ve una colisión y qué partículas pasaron la selección?**

- **Semanas 1–2** · Envía con Slurm un trabajo de indexación de una muestra WZ en Yuca con Python y ROOT. Exporta una muestra pequeña de eventos indexados a JSON. Pagina los resultados en el navegador. Conserva muestra, archivo, corrida, bloque de luminosidad e identificador del evento.
- **Semanas 3–4** · Construye una tabla con búsqueda y filtros. Al elegir una fila, dibuja electrones, muones y jets en el plano η–φ. Al pasar el cursor, muestra el momento transversal. Añade una vista transversal con una flecha para el momento faltante.
- **Semana 5** · Resalta los candidatos a Z y W según [la selección de CMS](cms-procesamiento.md). Muestra qué ocurre si la búsqueda no devuelve eventos o el JSON está incompleto.

**Demostración** · Busca un evento aceptado y otro descartado. Comprueba los valores de la gráfica contra el NanoAOD y señala el corte que explica la diferencia.

## 2. Procesamiento paralelo con Slurm y reportes { #p2 }

**¿Qué archivos están listos para entrenar y qué contienen?**

- **Semanas 6–7** · Desde JupyterLab, ejecuta la selección NanoAOD como un array en nodos CPU de Yuca. Verifica las salidas y lanza un segundo array para convertir los ROOT seleccionados a HDF5. Guarda la etiqueta `CMS_TAG`, los identificadores de Slurm y las rutas de entrada y salida. Consulta `squeue` y `sacct` desde Python y exporta el estado por tarea con una marca de tiempo.
- **Semanas 8–9** · Diseña una pantalla con progreso por etapa, filtros por estado y detalle de errores. Comprueba los HDF5 y grafica conteos, masa trileptónica y momento transversal faltante por proceso.
- **Semana 10** · Genera un reporte HTML descargable con la configuración, los filtros aplicados, las gráficas y los archivos pendientes. Permite exportar la tabla en CSV.

**Experimento de paralelismo** · Procesa los mismos ocho archivos con una tarea activa a la vez y luego con hasta cuatro simultáneas, según la cuota disponible. Mantén los mismos recursos por tarea y usa carpetas distintas. Muestra en un diagrama de tiempo cuándo comenzó y terminó cada tarea. Compara el tiempo desde la primera tarea iniciada hasta la última terminada, registra aparte la espera inicial y calcula la aceleración dividiendo el tiempo secuencial entre el paralelo. Comprueba que coincidan los conteos por archivo.

**Demostración** · Abre una corrida con un archivo faltante en una copia de prueba. Localiza la tarea desde el panel y comprueba que el reporte y el CSV coincidan con la selección de pantalla.

## 3. Laboratorio web de redes neuronales { #p3 }

**¿Cómo cambia la detección de anomalías al modificar el autoencoder?**

- **Semanas 11–12** · Diseña un formulario para elegir datos, épocas y dimensión latente. Valida los valores en Python y muestra los cambios frente al [benchmark](cms-autoencoder.md). Descarga el YAML y úsalo en JupyterLab para enviar el trabajo a Slurm.
- **Semanas 13–14** · Envía dos entrenamientos independientes a Slurm en Yuca cambiando solo la dimensión latente. Muestra en el panel el identificador, estado, nodo asignado y duración de cada trabajo. Conserva la semilla y los datos. Reserva W′ para evaluación. Exporta el historial por época y reconstruye las curvas al cargarlo en la página.
- **Semana 15** · Compara tiempo, pérdida de validación y AUC. Añade un control de umbral que actualice la fracción seleccionada de WZ y W′. Al pulsar un punto, muestra cuánto aporta cada variable al error de reconstrucción.
- **Semana 16** · Conecta el punto seleccionado con el visor del primer proyecto y exporta la comparación con el generador de reportes del segundo. Usa los identificadores originales para enlazar los eventos.

**Demostración** · Un compañero configura una corrida desde el navegador, consulta su avance y explora una anomalía de una corrida terminada. Debe poder abrir el evento original y descargar el reporte.

## Seguimiento individual

Usa esta plantilla en tu registro individual. Anota las horas y la evidencia cada semana. Conserva las entradas anteriores y revisa el avance con tu asesor cada dos semanas.

| Semana y horas | Módulo | Función web probada | Evidencia en Yuca | Próximo paso |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

En las semanas **5, 10 y 16** entrega el código del frontend y del backend, un archivo de ejemplo exportado desde Yuca, una prueba reproducible y una guía breve para ejecutar la aplicación.

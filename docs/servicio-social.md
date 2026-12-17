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

## Tres líneas de trabajo

Cada estudiante se responsabiliza de una línea y entrega tres productos. Los módulos se integran en esta página. El equipo conserva los identificadores de muestra, evento y ejecución para consultar los datos que originaron cada resultado.

## Cómo conectar la página con el clúster

**Ruta base · GitHub Pages y archivos locales**

1. En el navegador, crea un formulario que genere una configuración YAML descargable. Puedes usar TypeScript, React y Plotly para los controles y las gráficas.
2. En JupyterLab de Yuca, carga y valida el YAML con Python. Envía el trabajo a Slurm. Los nodos de cómputo leen los datos y escriben los resultados en Lustre.
3. Exporta desde Python un resumen JSON o CSV con la etiqueta de corrida, fecha de actualización y datos para las gráficas. Descárgalo desde JupyterLab y ábrelo con **Cargar resultados** en la página. Procesa el archivo en el navegador sin subirlo al repositorio.

[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) sirve la interfaz estática. El panel muestra el último archivo cargado. Para actualizarlo, genera e importa un nuevo resumen.

**Ampliación opcional · Servidor en Yuca**

[ACARUS](https://acarus.unison.mx/software/) ofrece JupyterLab mediante Open OnDemand. Durante el primer mes consulta si admite aplicaciones web propias, acceso autenticado y envío de trabajos desde la sesión. Si ACARUS habilita esa vía, conecta la interfaz a una API de FastAPI dentro de la sesión autorizada para enviar trabajos y consultar el progreso en vivo. Las tres entregas se pueden completar con la ruta base.

## 1. Visualización de eventos con herramientas existentes { #p1 }

**1. Comparar visores** · Evaluar iSpy WebGL para eventos CMS y JSROOT para objetos ROOT. Comparar formatos, licencias, integración web y datos que faltan en NanoAOD. Verificar si es viable generar el formato .ig de iSpy antes de elegirlo.

**2. Exportar eventos** · Seleccionar en Yuca uno o varios eventos por muestra, archivo, corrida, bloque de luminosidad y evento. Descargar un archivo ligero con partículas, momentos, cargas, unidades y momento transversal faltante.

**3. Publicar una demostración** · Abrir la selección en la página o enlazar un visor compatible. Si faltan datos para una vista del detector, usar una gráfica de pseudorrapidez y ángulo azimutal. Verificar dos eventos contra el original y permitir descargar la selección.

[Formatos de iSpy](https://github.com/cms-outreach/ispy-analyzers) · [Ejemplos de JSROOT](https://root.cern/js/)

## 2. Procesamiento paralelo y reporte de resultados { #p2 }

**1. Medir el paralelismo** · Procesar ocho archivos en Yuca con Slurm, primero en serie y luego con hasta cuatro tareas simultáneas. Conservar recursos por tarea y registrar esperas, duración, estado, código de salida y conteos por archivo.

**2. Visualizar el procesamiento** · Mostrar en la web una línea de tiempo por tarea, eventos antes y después de la selección e histogramas de masa trileptónica y momento transversal faltante por proceso. Identificar archivos vacíos y fallos de conversión.

**3. Generar el informe** · Exportar HTML y CSV con la configuración, archivos previstos y procesados, fallos y acciones recomendadas. Comparar conteos y dividir el tiempo en serie entre el paralelo para medir la aceleración. Señalar resultados parciales si faltan tareas.

## 3. MLOps y optimización de redes neuronales { #p3 }

**1. Registrar experimentos** · Evaluar MLflow Tracking o un registro JSON por ejecución en Yuca. Guardar identificador, versión del código, datos, partición, semilla, hiperparámetros, curvas de pérdida, duración y referencia al modelo.

**2. Comparar en la web** · Consolidar las corridas en un catálogo JSON. Cargarlo en la página del curso para filtrar experimentos, superponer curvas y graficar pérdida de validación frente a tiempo. Distinguir fallos y separar particiones incompatibles.

**3. Optimizar y verificar** · Probar dos tasas de aprendizaje y dos dimensiones latentes con la misma partición. Repetir con tres semillas y elegir el menor error medio de validación del Modelo Estándar. Mostrar dispersión y coste. Reservar prueba y W′ para la evaluación final de la configuración elegida.

[Documentación de MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/)

**Ejemplo de uso** · Si dos configuraciones tienen pérdidas similares, consulta la variabilidad entre semillas y el tiempo de entrenamiento antes de proponer la siguiente prueba. Reproduce la configuración elegida desde su registro.

## Seguimiento individual

Usa esta plantilla en tu registro individual. Anota las horas y la evidencia cada semana. Conserva las entradas anteriores y revisa el avance con tu asesor cada dos semanas.

| Semana y horas | Módulo | Función web probada | Evidencia en Yuca | Próximo paso |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

En las semanas **5, 10 y 16** entrega el código del frontend y del backend, un archivo de ejemplo exportado desde Yuca, una prueba reproducible y una guía breve para ejecutar la aplicación.

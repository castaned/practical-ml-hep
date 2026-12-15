# Servicio social · Del NanoAOD al modelo de IA

Cada estudiante de Ciencias Computacionales desarrolla **tres proyectos en 16 semanas**. Los tres se conectan en JupyterLab para que un compañero pueda explorar un evento de CMS, seguir su procesamiento en Yuca y entender cómo lo reconstruye una red neuronal.

| Semanas | Proyecto individual | Entrega |
| --- | --- | --- |
| 1–5 | [Visualización de eventos](#p1) | Visor interactivo de NanoAOD |
| 6–10 | [Sistemas y procesamiento](#p2) | Monitor de trabajos Slurm y calidad de HDF5 |
| 11–16 | [Inteligencia artificial](#p3) | Panel de entrenamiento y exploración de anomalías |

Usa el [framework de CMS](https://github.com/castaned/ML-integration-CMSSW/tree/opendata_dev) como punto de partida. Acuerda con el asesor qué función aportarás a cada módulo para que los desarrollos de distintos estudiantes se complementen. Las herramientas sugeridas se pueden adaptar.

## 1. Construye un visor de eventos { #p1 }

**¿Qué pasó en esta colisión y por qué se seleccionó el evento?**

- **Semanas 1–2** · Abre una muestra WZ de Yuca desde JupyterLab. Con Python y ROOT, lee por bloques los electrones, muones, jets y momento transversal faltante. Guarda un índice con la muestra, el archivo, la corrida, el bloque de luminosidad y el número de evento.
- **Semanas 3–4** · Crea controles con ipywidgets para buscar y recorrer eventos. Dibuja las partículas en el plano η–φ con Matplotlib y muestra el momento faltante como una flecha en la vista transversal.
- **Semana 5** · Resalta el par candidato a Z y el leptón asociado a W. Compara los objetos elegidos con la lógica de [`filterNanoAOD.py`](cms-procesamiento.md).

**Demostración** · Abre un evento aceptado y otro descartado. Identifica el corte que explica la diferencia y recupera ambos por su identificador sin cargar el archivo completo en memoria.

## 2. Desarrolla un monitor de procesamiento { #p2 }

**¿Qué archivos ya se pueden usar para entrenar y cuáles requieren atención?**

- **Semanas 6–7** · Ejecuta en nodos CPU de Yuca la [selección y conversión a HDF5](cms-procesamiento.md) de un lote pequeño. Registra la etiqueta `CMS_TAG`, el archivo de entrada, el identificador de cada tarea Slurm y la salida esperada.
- **Semanas 8–9** · Consulta `squeue` y `sacct` desde Python. Construye una tabla con pandas que muestre avance, duración, código de salida y ruta del registro por tarea. Guarda el historial en SQLite en tu espacio personal.
- **Semana 10** · Verifica con h5py los archivos generados. Compara conteos y distribuciones de masa trileptónica y momento transversal faltante. Señala archivos vacíos y eventos sin un único canal válido.

**Demostración** · Usa una copia de prueba con una salida faltante. El panel debe localizar la tarea correspondiente y distinguir entre un trabajo terminado y un archivo listo para entrenar.

## 3. Diseña un laboratorio de IA { #p3 }

**¿Qué hace que el autoencoder considere inusual un evento?**

- **Semanas 11–12** · Crea una interfaz para ajustar épocas y dimensión latente. Muestra los cambios del YAML antes de enviar dos entrenamientos con PyTorch mediante Slurm en Yuca. Cambia solo la dimensión latente y conserva los datos y la semilla. Reserva W′ para evaluación.
- **Semanas 13–14** · Actualiza las curvas de entrenamiento y validación por época. Compara la mejor pérdida de validación, el tiempo y la AUC de ambas corridas con el [benchmark](cms-autoencoder.md).
- **Semana 15** · Añade un control de umbral y una gráfica de error por evento. Al elegir un punto, muestra las variables escaladas, sus reconstrucciones y cuánto aporta cada una al error cuadrático medio.
- **Semana 16** · Conecta los tres proyectos. Recupera el evento en el visor mediante sus identificadores. Si la conversión pierde esa información, conserva una tabla de correspondencias durante el procesamiento.

**Demostración** · Mueve el umbral y compara las fracciones seleccionadas de WZ y W′. Elige una anomalía, verifica su error contra el modelo y abre el evento original en el visor.

??? example "Ampliación opcional · Asistente con IA"
    Integra un asistente en el monitor que explique un fallo a partir del registro y la configuración. Por ejemplo, si faltan HDF5, muestra las rutas consultadas y comprueba si las etiquetas coinciden antes de sugerir una acción.

## Bitácora individual

Cada semana añade una fila a la [bitácora en GitHub](https://github.com/castaned/practical-ml-hep/edit/main/docs/servicio-social.md). Enlaza el código y una evidencia de ejecución en Yuca. Conserva las entradas anteriores para revisar el avance con el asesor cada dos semanas.

| Semana | Estudiante y proyecto | Función probada | Evidencia | Bloqueo o próximo paso |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

Al terminar las semanas **5, 10 y 16**, entrega el código, una guía breve y una prueba reproducible. Otro estudiante debe poder repetir la demostración con una muestra pequeña.

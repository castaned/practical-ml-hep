# Servicio social · Desarrollo web para el análisis de datos de CMS

Tu reto es que otro estudiante pueda **explorar una colisión, procesar datos y entrenar una red neuronal desde el navegador**. El [framework de CMS](https://github.com/castaned/ML-integration-CMSSW/tree/opendata_dev) ya realiza los cálculos en Python. Vas a construir la capa web que permite usarlo y entender sus resultados.

Cada estudiante desarrolla **tres proyectos en 16 semanas**. Comparten una aplicación, de modo que puedas reutilizar los componentes que construyas. Acuerda con tu asesor una función propia para cada entrega.

| Semanas | Aplicación | Qué podrá hacer el usuario |
| --- | --- | --- |
| 1–5 | [Explorador gráfico](#p1) | Buscar eventos y visualizar partículas |
| 6–10 | [Panel de análisis y reportes](#p2) | Monitorear trabajos en Yuca y descargar resultados |
| 11–16 | [Laboratorio de redes neuronales](#p3) | Configurar, entrenar y comparar modelos |

## Del backend en Python al frontend web

Piensa en lo que sucede al pulsar **Ver evento**. El navegador solicita un evento a la API. Python lee del archivo NanoAOD solo lo necesario y devuelve las partículas en formato JSON. El navegador dibuja la colisión y permite explorarla.

| Capa | Qué desarrollarás | Herramientas sugeridas |
| --- | --- | --- |
| Frontend | Formularios, tablas, gráficas y navegación entre vistas | React, TypeScript y Plotly |
| API en Python | Consultas de datos, validación de parámetros y respuestas de error | FastAPI y Pydantic |
| Procesamiento en Yuca | Conexión con los scripts de selección, conversión y entrenamiento | Slurm, ROOT, h5py y PyTorch |
| Historial | Registro de trabajos, configuraciones y resultados | SQLite en el prototipo |

Empieza con una muestra pequeña y respuestas de ejemplo para desarrollar la interfaz localmente. Prueba después el backend con tu cuenta de Yuca. Para la demostración usa una sesión autorizada del clúster o importa los resultados de Yuca en la aplicación local.

## 1. Explorador gráfico de eventos { #p1 }

**¿Cómo se ve una colisión y qué partículas pasaron la selección?**

- **Semanas 1–2** · Lee una muestra WZ en Yuca con Python y ROOT. Diseña una API que liste eventos por páginas y devuelva el detalle de uno. Conserva muestra, archivo, corrida, bloque de luminosidad e identificador del evento.
- **Semanas 3–4** · Construye una tabla con búsqueda y filtros. Al elegir una fila, dibuja electrones, muones y jets en el plano η–φ. Al pasar el cursor, muestra el momento transversal. Añade una vista transversal con una flecha para el momento faltante.
- **Semana 5** · Resalta los candidatos a Z y W según [la selección de CMS](cms-procesamiento.md). Muestra qué ocurre si la búsqueda no devuelve eventos o falla la lectura.

**Demostración** · Busca un evento aceptado y otro descartado. Comprueba los valores de la gráfica contra el NanoAOD y señala el corte que explica la diferencia.

## 2. Panel de análisis y generación de reportes { #p2 }

**¿Qué archivos están listos para entrenar y qué contienen?**

- **Semanas 6–7** · Procesa un lote pequeño de NanoAOD en nodos CPU de Yuca. Guarda la etiqueta `CMS_TAG`, los identificadores de Slurm y las rutas de entrada y salida. Consulta `squeue` y `sacct` desde Python.
- **Semanas 8–9** · Diseña una pantalla con progreso por etapa, filtros por estado y detalle de errores. Comprueba los HDF5 y grafica conteos, masa trileptónica y momento transversal faltante por proceso.
- **Semana 10** · Genera un reporte HTML descargable con la configuración, los filtros aplicados, las gráficas y los archivos pendientes. Permite exportar la tabla en CSV.

**Demostración** · Abre una corrida con un archivo faltante en una copia de prueba. Localiza la tarea desde el panel y comprueba que el reporte y el CSV coincidan con la selección de pantalla.

## 3. Laboratorio web de redes neuronales { #p3 }

**¿Cómo cambia la detección de anomalías al modificar el autoencoder?**

- **Semanas 11–12** · Diseña un formulario para elegir datos, épocas y dimensión latente. Valida los valores en Python y muestra los cambios frente al [benchmark](cms-autoencoder.md). Al confirmar, el backend envía un trabajo predefinido a Slurm y devuelve su identificador.
- **Semanas 13–14** · Entrena dos modelos en Yuca cambiando solo la dimensión latente. Conserva la semilla y los datos. Reserva W′ para evaluación. Actualiza las curvas de pérdida por época y permite recuperar el entrenamiento al recargar la página.
- **Semana 15** · Compara tiempo, pérdida de validación y AUC. Añade un control de umbral que actualice la fracción seleccionada de WZ y W′. Al pulsar un punto, muestra cuánto aporta cada variable al error de reconstrucción.
- **Semana 16** · Conecta el punto seleccionado con el visor del primer proyecto y exporta la comparación con el generador de reportes del segundo. Usa los identificadores originales para enlazar los eventos.

**Demostración** · Un compañero configura una corrida desde el navegador, consulta su avance y explora una anomalía de una corrida terminada. Debe poder abrir el evento original y descargar el reporte.

## Seguimiento individual

Cada semana añade una fila a la [bitácora en GitHub](https://github.com/castaned/practical-ml-hep/edit/main/docs/servicio-social.md). Conserva las entradas anteriores y revisa el avance con tu asesor cada dos semanas.

| Semana | Estudiante y proyecto | Función web probada | Evidencia en Yuca | Próximo paso |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

En las semanas **5, 10 y 16** entrega el código del frontend y del backend, un ejemplo de solicitud y respuesta de la API, una prueba reproducible y una guía breve para ejecutar la aplicación.

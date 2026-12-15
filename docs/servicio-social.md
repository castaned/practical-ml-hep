# Servicio social · Del NanoAOD al modelo de IA

**¿Cómo harías más sencillo el análisis de CMS para alguien que abre un NanoAOD por primera vez?** Elige un paso del [procesamiento](cms-procesamiento.md) o del [entrenamiento](cms-autoencoder.md) y desarrolla una herramienta que otro estudiante pueda usar en JupyterLab.

**NanoAOD → selección de eventos → ROOT → HDF5 → autoencoder → interpretación**

Por ejemplo, al abrir una muestra de WZ podrías ver los leptones de un evento, identificar el par candidato a Z y comprobar si pasó la selección. Después de entrenar, podrías volver al mismo evento para entender qué variables contribuyeron más al error de reconstrucción.

## Ideas de módulos

Son ejemplos abiertos. Puedes proponer otro módulo o combinar funciones si el alcance cabe en **cuatro meses**. Cada fila se despliega para consultar las entregas propuestas.

??? example "SS-01 · Explorador de NanoAOD"
    Elige una muestra y abre un evento sin tener que conocer los nombres de todas las ramas ROOT.

    - **Mes 1** · Lee una muestra pequeña.
    - **Mes 2** · Añade un buscador de variables y unidades.
    - **Mes 3** · Muestra las colecciones de cada evento.
    - **Mes 4** · Localiza un evento por corrida, bloque de luminosidad y número de evento.

??? example "SS-02 · Visor de eventos"
    Dibuja electrones, muones y jets en el plano η–φ. En una vista transversal muestra el momento faltante como una flecha.

    - **Mes 1** · Extrae las coordenadas y los momentos.
    - **Mes 2** · Añade controles para avanzar y retroceder entre eventos.
    - **Mes 3** · Resalta el par candidato a Z y el leptón asociado a W según el filtro.
    - **Mes 4** · Comprueba las posiciones y los candidatos contra el archivo original y la selección.

??? example "SS-03 · Selección paso a paso"
    Sigue un evento a través de `filterNanoAOD.py` y descubre en qué corte se acepta o se descarta.

    - **Mes 1** · Identifica los cortes reales del filtro.
    - **Mes 2** · Registra los conteos después de cada corte.
    - **Mes 3** · Conecta cada etapa con ejemplos de eventos aceptados y rechazados.
    - **Mes 4** · Reproduce el conteo final del filtro en una muestra piloto.

??? example "SS-04 · Monitor de procesamiento"
    Consulta en un panel qué archivos terminaron la selección y la conversión, cuáles fallaron y dónde consultar el error.

    - **Mes 1** · Relaciona archivos, tareas de Slurm y `CMS_TAG`.
    - **Mes 2** · Muestra pendientes, activos y terminados por proceso.
    - **Mes 3** · Enlaza registros y comprueba las salidas ROOT y HDF5.
    - **Mes 4** · Simula una tarea fallida y localiza el archivo pendiente sin repetir el lote.

??? example "SS-05 · Control visual de HDF5"
    Antes de entrenar, compara distribuciones y detecta archivos vacíos, variables ausentes o eventos sin un canal válido.

    - **Mes 1** · Define las comprobaciones por proceso.
    - **Mes 2** · Grafica variables como M3l y MET.
    - **Mes 3** · Permite ir de una alerta al archivo y la fila afectados.
    - **Mes 4** · Detecta un evento sin canal y otro con varios canales en datos de prueba.

??? example "SS-06 · Panel del autoencoder"
    Configura una corrida desde JupyterLab y observa la evolución del entrenamiento.

    - **Mes 1** · Carga el YAML y verifica las rutas de entrada.
    - **Mes 2** · Añade controles para las épocas y la dimensión latente con vista previa de cambios.
    - **Mes 3** · Grafica las pérdidas de entrenamiento y validación mientras avanza el trabajo.
    - **Mes 4** · Recupera una corrida al reabrir el panel e identifica la mejor época de validación.

??? example "SS-07 · Inspector de anomalías"
    Mueve el umbral de reconstrucción, compara WZ con W′ y selecciona un punto para explorar el evento.

    - **Mes 1** · Recupera las entradas escaladas y sus reconstrucciones.
    - **Mes 2** · Grafica el error por evento y las fracciones seleccionadas.
    - **Mes 3** · Desglosa el error por variable y enlaza con el visor si existe la correspondencia.
    - **Mes 4** · Verifica el MSE y los conteos seleccionados contra el programa original.

??? example "SS-08 · Asistente con IA"
    Pregunta por qué falló una etapa o qué representa una variable. El asistente consulta la guía y los registros de la corrida.

    - **Mes 1** · Reúne preguntas frecuentes y errores reproducibles.
    - **Mes 2** · Recupera el párrafo o registro relevante.
    - **Mes 3** · Genera una explicación con la fuente y propone una comprobación.
    - **Mes 4** · Prueba etiquetas distintas, archivos faltantes y consultas sin evidencia. Verifica que reconozca cuándo faltan datos.

## Cómo conectar los módulos

Usa la misma etiqueta `CMS_TAG` en todo el recorrido. Para seguir un evento entre archivos, conserva la muestra, el archivo de origen y sus identificadores. Si se pierde esa relación, indica que el evento original no está disponible. El número de fila puede cambiar al filtrar.

La IA también puede formar parte de cualquier módulo. Por ejemplo, si el entrenamiento busca HDF5 en otra carpeta, el monitor puede comparar las rutas del YAML con los archivos disponibles y pedirle a la IA que explique la diferencia. Muestra las rutas junto a la explicación para que el estudiante pueda comprobarla.

## Seguimiento de 16 semanas

Cada estudiante o pareja acuerda una demostración final con el asesor. Cada semana [actualiza la bitácora en GitHub](https://github.com/castaned/practical-ml-hep/edit/main/docs/servicio-social.md) agregando una fila. Conserva las anteriores para ver el historial. Cada dos semanas revisen juntos una función y registren qué falta para completar el hito mensual.

| Semana | Módulo y responsable | Avance demostrado | Evidencia | Bloqueo o siguiente paso |
| --- | --- | --- | --- | --- |
| — | Por asignar | — | — | — |

En la semana 16, otro estudiante debe poder ejecutar el módulo con una muestra pequeña siguiendo la guía entregada. Incluye el código, una prueba contra el [framework de CMS](https://github.com/castaned/ML-integration-CMSSW/tree/opendata_dev) y una demostración del paso que ahora resulta más sencillo.


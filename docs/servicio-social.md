# Proyectos de servicio social

Estos proyectos permiten mejorar el framework y el curso durante **un semestre de aproximadamente 16 semanas (4 meses)**. Cada estudiante o pareja elige **un proyecto** y acuerda su alcance con el responsable académico. La tabla registra el estado compartido; las casillas de cada proyecto muestran sus entregas mensuales.

## Seguimiento

| Proyecto | Resultado esperado | Responsable | Estado | Evidencia |
| --- | --- | --- | --- | --- |
| [SS-01 · Entorno central](#ss-01-entorno-central-del-curso) | Recetas y pruebas para la instalación administrada | Por asignar | Por iniciar | — |
| [SS-02 · Configuraciones](#ss-02-validacion-de-configuraciones) | Validación de YAML antes de enviar trabajos | Por asignar | Por iniciar | — |
| [SS-03 · Datos CMS](#ss-03-calidad-de-datos-cms) | Reporte de calidad NanoAOD → HDF5 | Por asignar | Por iniciar | — |
| [SS-04 · Trabajos Slurm](#ss-04-seguimiento-de-trabajos-slurm) | Estado y errores claros por tarea | Por asignar | Por iniciar | — |
| [SS-05 · Resultados](#ss-05-procedencia-y-comparacion-de-resultados) | Comparación reproducible de corridas | Por asignar | Por iniciar | — |
| [SS-06 · Pruebas](#ss-06-pruebas-del-framework-y-del-curso) | Pruebas automáticas del flujo del curso | Por asignar | Por iniciar | — |
| [SS-07 · Experiencia de uso](#ss-07-usabilidad-y-accesibilidad) | Instrucciones y controles accesibles | Por asignar | Por iniciar | — |

**Cómo actualizar esta página:** al asignar un proyecto, anotar responsable y fecha de inicio. Cada semana, añadir a la columna «Evidencia» un enlace al *commit*, solicitud de cambios (*pull request*) o reporte; actualizar el estado a **En curso**, **En revisión**, **Bloqueado** o **Terminado**. En cada revisión quincenal, marcar los hitos completados. Una tarea termina cuando cumple el criterio de aceptación y su trabajo está integrado o documentado.

La evidencia técnica se conserva en [ML-integration-CMSSW](https://github.com/castaned/ML-integration-CMSSW/tree/opendata_dev); los cambios de la página, en [practical-ml-hep](https://github.com/castaned/practical-ml-hep). La tabla es el registro común mientras se habilita la creación de incidencias del repositorio.

## SS-01 · Entorno central del curso

**Meta:** preparar para los administradores del clúster una instalación compartida. La instalación central y sus permisos corresponden a los administradores, no a los estudiantes.

Se requieren tres perfiles compatibles con el hardware y el software actual: **ATLAS GPU** (PyTorch con ROCm), **CMS** (ROOT 6.24.08, PyTables y herramientas NanoAOD) y **taller de ROOT** (ROOT 6.40 y PyTorch CPU). Deben estar disponibles en JupyterLab y en trabajos Slurm; los resultados siguen en carpetas personales. La página del curso cambiará a estas rutas solo después de validarlas en Yuca.

- [ ] Mes 1: inventario de dependencias y acuerdo de rutas con administradores.
- [ ] Mes 2: recetas versionadas y pruebas de importación de los tres perfiles.
- [ ] Mes 3: prueba de kernels Jupyter y trabajos CPU/GPU; registrar incidencias.
- [ ] Mes 4: instrucciones de instalación, actualización, reversión y migración del curso.

**Aceptación:** pruebas reproducibles de los tres perfiles, acceso de lectura para estudiantes y autorización técnica de los administradores.

## SS-02 · Validación de configuraciones

**Meta:** detectar errores de YAML y rutas antes de enviar trabajos ATLAS o CMS.

- [ ] Mes 1: reunir YAML y errores frecuentes.
- [ ] Mes 2: crear un validador con mensajes claros y comprobación sin envío.
- [ ] Mes 3: integrarlo en la preparación de corridas y probar etiquetas repetidas.
- [ ] Mes 4: documentar ejemplos y probarlos con estudiantes.

**Aceptación:** detecta campos faltantes, tipos incorrectos, rutas inexistentes y carpetas ocupadas sin modificar el YAML original.

## SS-03 · Calidad de datos CMS

**Meta:** verificar el paso de NanoAOD seleccionados a HDF5 antes del entrenamiento.

- [ ] Mes 1: definir conteos y variables mínimas por proceso y canal.
- [ ] Mes 2: generar reporte de archivos, eventos y valores ausentes.
- [ ] Mes 3: detectar archivos vacíos y eventos sin un único canal válido.
- [ ] Mes 4: validar con una muestra piloto y documentar cómo recuperar fallas.

**Aceptación:** reporte por DYJets, WZ, ZZ y Wprime, con pruebas sobre datos pequeños y una indicación precisa del archivo problemático.

## SS-04 · Seguimiento de trabajos Slurm

**Meta:** mostrar claramente el estado de procesamiento, conversión y entrenamiento.

- [ ] Mes 1: documentar identificadores, estados y registros actuales.
- [ ] Mes 2: resumir `squeue` y `sacct` por corrida y etapa.
- [ ] Mes 3: mostrar rutas de registros y acciones ante fallas habituales.
- [ ] Mes 4: probar trabajos completos, fallidos y cancelados.

**Aceptación:** distingue cada tarea de un *array* y solo informa éxito cuando todas muestran `COMPLETED` y `0:0`.

## SS-05 · Procedencia y comparación de resultados

**Meta:** permitir comparaciones reproducibles de ATLAS y CMS.

- [ ] Mes 1: definir metadatos: configuración, versión de código, entorno, semilla y datos.
- [ ] Mes 2: guardar un manifiesto por corrida sin sobrescribir resultados.
- [ ] Mes 3: crear tabla comparativa de métricas y gráficas principales.
- [ ] Mes 4: verificar con corridas reales y documentar límites de interpretación.

**Aceptación:** cada resultado queda vinculado a su configuración y código; la comparación distingue métricas de entrenamiento y evaluación.

## SS-06 · Pruebas del framework y del curso

**Meta:** descubrir errores antes de que los encuentren los estudiantes.

- [ ] Mes 1: identificar los recorridos esenciales de ATLAS, CMS y ROOT.
- [ ] Mes 2: crear pruebas rápidas con datos pequeños y construcción estricta de la página.
- [ ] Mes 3: comprobar comandos y que cada botón copie su bloque correspondiente.
- [ ] Mes 4: ensayar el curso completo y entregar un reporte de regresión.

**Aceptación:** las pruebas son reproducibles y cada fallo indica el archivo y paso afectado.

## SS-07 · Usabilidad y accesibilidad

**Meta:** facilitar el uso del curso desde JupyterLab y distintos tamaños de pantalla.

- [ ] Mes 1: observar dónde se detienen o confunden estudiantes.
- [ ] Mes 2: proponer cambios concretos en instrucciones, tablas y gráficas.
- [ ] Mes 3: implementar navegación por teclado, contraste y textos alternativos.
- [ ] Mes 4: repetir la prueba con usuarios y comparar resultados.

**Aceptación:** las tareas principales se completan sin ayuda; los controles funcionan con teclado y las gráficas tienen descripciones útiles.

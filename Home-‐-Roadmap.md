<p align="center">
  <img src="images/LOGO.png" alt="Automated SLM Fine-Tuning Tool" width="240">
</p>
Welcome to the Automated-SLM-Fine-Tuning-Tool wiki!


## 🚦 Estado actual y roadmap

Última actualización: 2026-11-17.

El proyecto es un prototipo funcional en evolución. La interfaz activa es `app_ui3.py`; el flujo completo con modelos reales aún necesita validarse en hardware objetivo antes de considerar estable la ruta de producción.

### Avances completados

- [x] Se estableció un único pipeline compartido y un solo trabajo pesado activo a la vez.
- [x] El progreso y la cancelación están aislados por trabajo; los errores producen un estado final y liberan la coordinación global.
- [x] Los checkpoints y exportaciones de cada ejecución usan directorios únicos.
- [x] El fallback CPU resuelve repositorios conocidos de Qwen, Llama, Gemma y Phi; la inferencia usa el dispositivo real de entrada del modelo.
- [x] Se declaró NiceGUI y se elevó el mínimo de TRL para ajustarlo a la API utilizada por el pipeline.
- [x] Se añadieron pruebas de regresión de estabilidad. Las 8 pruebas pasan; también pasan `py_compile` y Ruff.

### Roadmap

#### Fase 1 — Validar el flujo completo en hardware real

**Estado:** pendiente; es el siguiente hito.

- [ ] Ejecutar carga, evaluación inicial, entrenamiento, evaluación final y exportación/registro en Ollama con un dataset pequeño en CPU.
- [ ] Repetir el flujo en una GPU NVIDIA con la ruta Unsloth, si el hardware está disponible.
- [ ] Registrar sistema operativo, Python, versiones de dependencias, modelo, hardware, tiempos y artefactos generados.
- [ ] Confirmar que Ollama puede cargar y ejecutar el modelo exportado en cada perfil validado.

**Criterio de cierre:** al menos un recorrido completo y reproducible por cada perfil que se anuncie como compatible; los artefactos finales arrancan en Ollama y los errores/cancelaciones no dejan bloqueada la aplicación.

#### Fase 2 — Validar datasets y errores de entrada

**Estado:** pendiente.

- [ ] Definir y documentar el esquema soportado: `messages`, roles permitidos y contenido requerido.
- [ ] Añadir pruebas para JSON/JSONL válido, JSON malformado, ejemplos vacíos, campos ausentes y datasets pequeños sin split de evaluación.
- [ ] Comprobar que los mensajes de error identifican el archivo y la causa sin ocultar la excepción original.

**Criterio de cierre:** las entradas válidas se preparan con resultados esperados; las inválidas fallan antes del entrenamiento con errores accionables y pruebas de regresión.

#### Fase 3 — Reproducibilidad y compatibilidad de dependencias

**Estado:** pendiente.

- [ ] Probar una instalación limpia usando `requirements.txt` en cada sistema operativo/perfil de hardware que se quiera soportar.
- [ ] Confirmar una matriz compatible de Python, PyTorch, Transformers, TRL, PEFT y Unsloth; no anunciar combinaciones que no se hayan probado.
- [ ] Generar un lockfile por perfil cuando las versiones verificadas estén acordadas.
- [ ] Mantener en este README los comandos de instalación e inicio de CLI y UI alineados con el entorno probado.

**Criterio de cierre:** una instalación limpia puede iniciar la UI y completar las pruebas automatizadas con dependencias reproducibles para cada perfil publicado.

#### Fase 4 — Resiliencia y ciclo de vida de los trabajos

**Estado:** pendiente.

- [ ] Probar carga, entrenamiento, evaluación y exportación concurrentes desde varias pestañas; una segunda operación debe rechazarse claramente mientras la primera está activa.
- [ ] Probar éxito, fallo y cancelación para confirmar que el bloqueo se libera y el siguiente trabajo puede comenzar.
- [ ] Medir memoria y comprobar el estado del modelo tras fallos, cancelaciones y cambio de dataset.
- [ ] Evitar capturas globales de `stdout` para resultados de trabajos y preferir resultados/logs ligados a cada ejecución.

**Criterio de cierre:** pruebas de integración cubren el ciclo de vida completo y no hay mensajes cruzados, bloqueos huérfanos ni resultados mezclados entre trabajos.

#### Fase 5 — Preparación de una versión utilizable

**Estado:** pendiente.

- [ ] Publicar una tabla de perfiles probados con hardware, limitaciones y tiempos observados.
- [ ] Documentar rutas de salida, retención de checkpoints y comportamiento al registrar un nombre de Ollama existente.
- [ ] Revisar la guía de instalación, solución de problemas y licencia antes de etiquetar una versión.

**Criterio de cierre:** una persona nueva puede instalar, ejecutar un ejemplo, encontrar los resultados y entender las limitaciones sin depender de instrucciones externas.

---
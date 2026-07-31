# Guion para video demo - duración máxima 3 minutos

## 0:00 a 0:20 - Presentación

“Este proyecto se llama Gestión de Briefs Creativos. Integra Airtable como base de datos, Make como orquestador, OpenAI como motor de IA y Gmail como canal de salida.”

Mostrar brevemente el diagrama de arquitectura o el escenario 01 completo.

## 0:20 a 0:50 - Trigger y datos de entrada

Abrir Airtable y mostrar un brief en la vista `pendientes`.

Explicar que el registro contiene producto, objetivo, público, tono, canal e idea semilla, y que esos campos se mapean dinámicamente al prompt.

## 0:50 a 1:25 - Escenario 01

Mostrar la ejecución exitosa en Make:

- Detectar briefs pendientes.
- Generar propuesta creativa.
- Guardar propuesta para revisión.
- Registrar ejecución exitosa.
- Notificar al revisor.

Volver a Airtable y mostrar la propuesta generada y el estado `En revisión humana`.

## 1:25 a 1:55 - Aprobación humana

Explicar que la automatización se detiene antes del contacto con el cliente.

Cambiar o mostrar el estado `Aprobado por humano` y señalar que esta decisión habilita el escenario 02.

## 1:55 a 2:20 - Escenario 02

Mostrar:

- Trigger sobre la vista `aprobados`.
- Filtro `Estado = Aprobado por humano`.
- Envío por Gmail con destinatario, ID, producto y propuesta dinámicos.

## 2:20 a 2:40 - Camino infeliz

Mostrar la evidencia de la prueba controlada de error y el registro en Airtable con:

- Mensaje de error.
- Modelo GPT-5 mini.
- Tokens 0.
- Costo 0.

## 2:40 a 3:00 - Dashboard y cierre

Mostrar los indicadores de briefs y ejecuciones.

Cierre sugerido:

“La solución reduce tareas manuales, conserva la aprobación humana antes de la acción crítica y registra tanto los resultados exitosos como los errores para mantener trazabilidad.”

## Seguridad durante la grabación

- No abrir Credentials ni conexiones.
- No mostrar API keys, tokens o contraseñas.
- Evitar enlaces de edición.
- Usar únicamente datos de prueba.

# Gestión de Briefs Creativos

Proyecto final de automatización IA para una agencia creativa. El ecosistema recibe briefs en Airtable, genera una propuesta con OpenAI mediante Make, registra la ejecución, solicita revisión humana y solo después de la aprobación envía la propuesta final al cliente por Gmail.

## Arquitectura

- Base de datos: Airtable.
- Orquestación: Make.
- Motor de IA: OpenAI, modelo GPT-5 mini.
- Salida: Gmail.
- Control: Human-in-the-loop antes del envío al cliente.
- Resiliencia: ruta de error con registro en Airtable y detención del flujo.

![Arquitectura](diagramas/arquitectura.png)

## Enlaces de lectura

- [Base Airtable](https://airtable.com/appCNigSN0CYSA3r4/shrgN2TmyUfSFVvYj)
- [Dashboard Airtable](https://airtable.com/appCNigSN0CYSA3r4/shrHX5pOBQHKVhYOY)

## Archivos principales

- `documentacion/Documentacion_Tecnica_Gestion_Briefs_Creativos.pdf`: diagrama, modelo de datos, lógica, costos, seguridad y resultados.
- `evidencias/Evidencias_Make_Airtable.pdf`: capturas consolidadas de Make y Airtable.
- `blueprints/01_generacion_propuesta_revision.blueprint.json`: escenario de generación, revisión y manejo de error.
- `blueprints/02_envio_final_aprobacion.blueprint.json`: escenario de envío tras aprobación humana.
- `evidencias/capturas/`: capturas individuales para revisión rápida.
- `VIDEO_DEMO.md`: guion de la demostración de 3 minutos.
- `CHECKLIST_ENTREGA.md`: control final antes de enviar el repositorio.

## Flujo funcional

1. Airtable detecta un brief en estado pendiente.
2. Make mapea las variables del brief hacia un prompt dinámico.
3. GPT-5 mini genera una propuesta con concepto, descripción, mensaje, llamado a la acción y justificación.
4. Airtable guarda la propuesta y registra la ejecución.
5. Gmail notifica a la persona revisora.
6. La revisión humana aprueba o rechaza el brief.
7. El segundo escenario filtra únicamente `Aprobado por humano`.
8. Gmail envía la propuesta final al email dinámico del cliente.

## Pruebas realizadas

- Cinco ejecuciones exitosas del escenario 01.
- Ejecución exitosa del escenario 02.
- Prueba controlada del camino infeliz.
- Registro del error, modelo, tokens y costo en Airtable.
- Dashboard con briefs, aprobaciones, ejecuciones y tasa de error.

## Decisiones técnicas y alcance

### Max Tokens

El módulo utilizado no quedó con un límite explícito de salida. La extensión se controla mediante un prompt estructurado que solicita cinco secciones. Airtable registra los tokens utilizados. Como mejora productiva, se recomienda mapear tokens de entrada y salida por separado y establecer un límite explícito de salida cuando el módulo lo permita.

### Thread ID de Gmail

Los mensajes son notificaciones transaccionales independientes, no respuestas dentro de una conversación previa. Por eso no se utiliza Thread ID. Si el alcance evoluciona hacia intercambios sucesivos, deberá almacenarse y reutilizarse el identificador del hilo.

### Costos

GPT-5 mini fue seleccionado por su equilibrio entre calidad, latencia y costo. La documentación técnica incluye la matriz vigente y la fórmula de cálculo. El costo exacto por ejecución queda como mejora porque actualmente se registra el total de tokens, no el desglose entre entrada y salida.

## Seguridad

- No publicar API keys, tokens ni contraseñas.
- Mantener únicamente enlaces de lectura en el repositorio.
- Ocultar credenciales durante la grabación del video.
- Usar datos de prueba y minimizar datos personales.
- Desactivar los enlaces públicos cuando finalice la evaluación si contienen información sensible.

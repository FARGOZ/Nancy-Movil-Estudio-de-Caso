# Pruebas e investigación

[Inicio del caso](README.md) · [Pantallazos](galeria/README.md)

## Escenario de demostración

La prueba renderiza pantallas de Flutter a tamaño de teléfono y prepara una sesión de asesora y una ficha de aspirante ficticias. El registro se incorpora a una base SQLite aislada para observar la cola, el detalle y el historial. El servicio bajo prueba recibe una conectividad simulada y una respuesta de prueba del CRM.

| Escenario local | Comprobación |
| --- | --- |
| Sin señal | La ficha permanece en pendiente y el servicio no inicia el envío. |
| Interrupción durante el envío | La ficha permanece disponible después del primer intento. |
| Reintento con confirmación | Se envía el mismo UUID. La ficha sale de la tabla de aspirantes y queda una entrada en el historial. |
| Presentación | Se renderizan el formulario, la lista de pendientes, el detalle, el panel de sincronización y el historial. |

La ejecución se realizó con el motor de pruebas de Flutter. Las interacciones con el dispositivo y con NANCY Web son un alcance distinto de verificación.

## Pregunta de investigación aplicada

¿Cuánto trabajo de admisiones puede completarse durante una visita con señal intermitente? Una evaluación de campo podría medir el porcentaje de fichas guardadas en el primer intento, el tiempo hasta la confirmación y cuántos registros requieren intervención después de recuperar conectividad. Este estudio documenta el mecanismo y su prueba local. La medición en campo queda planteada como trabajo futuro.

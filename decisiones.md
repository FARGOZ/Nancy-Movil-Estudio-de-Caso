# Decisiones técnicas

[Inicio del caso](README.md) · [Arquitectura](arquitectura/README.md)

## Guardar antes de tener red

En una visita de campo, la señal puede faltar durante toda la entrevista. Guardar la ficha en SQLite permite terminar la captura y consultar la cola en el dispositivo. La sesión habilitada y la disponibilidad previa de catálogos forman parte de la preparación de la jornada.

## Mantener el identificador entre intentos

La respuesta puede perderse después de un envío. El cliente conserva el UUID y lo incluye en cada reintento para que el CRM pueda reconocer el registro si ya lo recibió. La verificación independiente de ese comportamiento corresponde al servicio central.

## Actualizar la cola y el historial juntos

Una confirmación remota dispara una transacción de SQLite que guarda el resultado técnico y retira la ficha de la tabla de aspirantes. El historial conserva la referencia, la fecha y el número de intentos, junto con las referencias de usuario y sede. Los registros del historial con más de 30 días se depuran al consultarlo.

## Delimitar el acceso en el dispositivo

La captura utiliza una sesión con rol autorizado. La consulta local de aspirantes que hace una asesora se filtra por la identidad que creó el registro. Los permisos y las sedes de una sesión también intervienen en la selección de la oferta.

[Pruebas e investigación](validacion.md)

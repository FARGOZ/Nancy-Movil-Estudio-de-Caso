# Arquitectura de NANCY Móvil

Siete diagramas del registro en campo, la persistencia local y la frontera de integración con NANCY Web.

[Inicio del caso](../README.md) · [Pantallazos](../galeria/README.md)

## Contexto

NANCY Móvil captura prospectos para admisiones. NANCY Web gestiona el CRM institucional y provee la oferta de sedes y programas.

![Asesora, aplicativo Flutter, dispositivo y CRM institucional.](contexto.svg)

## Componentes

Las pantallas consumen el estado y los repositorios. El servicio de sincronización consulta la cola y delega el intercambio al cliente HTTP.

![Componentes del aplicativo Flutter, repositorios SQLite y cliente HTTP.](componentes.svg)

## Estados de la cola

Una ficha guardada se marca como pendiente. Ante una falla de conexión durante el envío, el servicio devuelve la ficha a pendiente. Otros errores de envío quedan disponibles para revisión y reintento.

![Estados de la cola con confirmación, error e interrupción de conectividad.](estados.svg)

## Secuencia de sincronización

El cliente mantiene el UUID del registro en cada intento. La confirmación del CRM activa el registro del historial y el retiro de la ficha local.

![Mensajes de sincronización entre la asesora, el motor de envío, SQLite y NANCY Web.](secuencia.svg)

## Geografía y catálogos

El formulario combina la jerarquía territorial consultada en el dispositivo con sedes y programas disponibles para la sesión.

![Dos orígenes de datos confluyen en el formulario móvil.](catalogos.svg)

## Persistencia después del envío

Una transacción de SQLite registra el resultado y retira la ficha de la tabla de trabajo. El historial guarda la referencia del envío, los intentos y los datos técnicos asociados.

![El historial técnico y la retirada de la ficha local se registran juntos.](datos.svg)

## Entorno de validación

La demostración utiliza pantallas Flutter, una base local de prueba y una respuesta del CRM simulada. El flujo de compilación institucional genera un APK para Android.

![Alcance de la demostración local y referencia a la compilación del APK.](alcance.svg)

[Decisiones técnicas](../decisiones.md) · [Pruebas e investigación](../validacion.md)

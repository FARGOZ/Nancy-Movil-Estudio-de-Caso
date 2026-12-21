<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="NANCY Móvil · Captación de aspirantes en campo. Ilustración de un teléfono y una cola de envío.">
</picture>

<h1 align="center">¿Cómo registrar a un aspirante donde no hay señal?</h1>

<p align="center">NANCY Móvil acompaña al equipo de admisiones del Instituto de Enseñanza y Capacitación de la Costa (IDECO). Permite conservar los registros en el teléfono durante la jornada de campo y enviarlos al CRM de NANCY Web cuando vuelve la conexión.</p>

<p align="center"><a href="galeria/README.md">5 pantallazos</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">7 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

## Equipo del proyecto

| Integrante | Rol |
| --- | --- |
| [Eunice de la Rosa Basilio](https://github.com/eunydelarosa-ux) | Desarrolladora |
| [Farley Giovanni González Londoño](https://github.com/FARGOZ) | Desarrollador |
| [Leider Ferney Mesa](https://github.com/ferneymesa) | Asesor técnico |

## Una jornada de captación en campo

Antes de salir, la asesora cuenta con una sesión habilitada y con los catálogos necesarios en el dispositivo. En campo registra el interés de **Marina Solís**, una aspirante ficticia, en **Gestión ambiental aplicada**. El teléfono conserva la ficha pendiente en SQLite.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Recorrido de NANCY Móvil. Guarda la ficha, envía al recuperar señal y conserva el recibo.">
</picture>

<p align="center"><img src="galeria/pendientes.png" width="328" alt="Lista de aspirantes pendientes con la ficha ficticia de Marina Solís."></p>

## Del teléfono al CRM

Cuando la asesora recupera conexión, la aplicación puede volver a intentar el envío con el mismo identificador. Tras recibir la confirmación, SQLite registra una constancia técnica y retira la ficha de aspirantes locales en una transacción. La asesora puede consultar el resultado desde el historial.

<p align="center">
  <img src="galeria/sin-conexion.png" width="295" alt="Panel de sincronización con un registro pendiente y sin conexión.">
  <img src="galeria/historial.png" width="295" alt="Historial con la confirmación simulada DEMO-001.">
</p>

*Pantallas de Flutter renderizadas en local con datos ficticios y confirmación simulada.*

## Implementación

**Flutter y Dart** para las pantallas, **Provider** para el estado, **SQLite** para la persistencia en el dispositivo y una **API HTTP con JSON** para intercambiar datos con NANCY Web. La compilación del APK de Android está automatizada con **GitHub Actions** en el repositorio del producto.

![Contexto de NANCY Móvil en campo y su integración con NANCY Web.](arquitectura/contexto.svg)

[Recorrer los pantallazos](galeria/README.md) · [Explorar la arquitectura](arquitectura/README.md) · [Revisar lo probado](validacion.md)

El aplicativo es de uso interno de IDECO. Este estudio de caso reúne documentación técnica y pantallas de demostración para el portafolio.

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Portafolio profesional · Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>

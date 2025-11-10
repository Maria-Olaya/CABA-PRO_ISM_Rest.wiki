## Mejoras de usabilidad e internacionalización

El sistema ha incorporado mejoras importantes en la experiencia de usuario:

- **Optimización de formularios:** Se mejoró la disposición y validación de los formularios para facilitar la entrada de datos y reducir errores.  
- **Internacionalización (i18n):** La plataforma ahora soporta dos idiomas: español e inglés, permitiendo a los usuarios cambiar el idioma en la interfaz según su preferencia.  


## Servicio de noticias (nuevo)

El sistema incorpora un módulo de noticias externas:

- Obtiene noticias actualizadas sobre baloncesto y deportes desde [NewsData.io](https://newsdata.io).
- Los administradores pueden configurar la frecuencia de actualización y filtrar por palabras clave, liga o país.
- Los usuarios pueden visualizar las noticias dentro del panel de CABA Pro, sin salir del sistema.
- Permite interacción limitada, como marcar favoritos o compartir enlaces, manteniendo la centralización de la información.

## Beneficios adicionales con noticias

- Mantener a árbitros y administradores informados sobre novedades del baloncesto.
- Enriquecer la experiencia del usuario con contenido actualizado y relevante.
- Centralizar información útil dentro de la misma plataforma, sin depender de portales externos.

## Tests unitarios

Se implementaron pruebas unitarias para garantizar el correcto funcionamiento de los módulos principales de CABA Pro:

- **Modelo de noticias:** `NewsArticleTest.java`  
- **Servicios de partidos:** `PartidoServiceTest.java`  
- **Aplicación completa:** `CabaproApplicationTests.java`  

Estas pruebas ayudan a detectar errores de manera temprana y asegurar la estabilidad del sistema ante cambios futuros.


## Nueva API REST

Se creó una **API REST** para CABA Pro que replica todas las funcionalidades principales del sistema web, permitiendo integración con aplicaciones externas y servicios automatizados.  

### Estructura principal
- **Configuración:** `LocaleConfig.java`, `SecurityConfig.java`, `SwaggerConfig.java`, `WebMvcConfig.java`  
- **Controladores:** Formularios (`ArbitroForm.java`, `PartidoForm.java`, etc.) y REST (`ArbitroRestController.java`, `PartidoRestController.java`, `NewsController.java`, etc.)  
- **Servicios:** `ArbitroService.java`, `PartidoService.java`, `LiquidacionService.java`, `NoticiasApiProvider.java`, `MailService.java`, entre otros.  
- **Modelos y DTOs:** `Administrador.java`, `Arbitro.java`, `Partido.java`, `NewsArticle.java`, `TarifaCalculoRow.java`, etc.  
- **Repositorios:** Para todos los modelos persistentes, incluyendo `ArbitroRepository.java`, `PartidoRepository.java`, `NewsArticleRepository.java` (si aplica), etc.  
- **Scheduler:** `PartidoScheduler.java` para actualización automática de estados de partidos.  
- **Seguridad:** `ApiKeyAuthFilter.java`, `JwtAuthenticationFilter.java`, `JwtTokenProvider.java`  

### Autenticación y API Keys
- Los **administradores** pueden generar **API Keys** oficiales que se entregan por medios controlados para pruebas o integración.  
- Los **usuarios** que consuman la API REST se autentican mediante **tokens JWT**, asegurando acceso seguro y controlado.  
- El sistema valida cada petición por **API Key** y/o token según corresponda, manteniendo la seguridad de los datos y operaciones.  

### Beneficios de la API REST
- Permite integración con aplicaciones externas y servicios automatizados.  
- Mantiene la consistencia con la plataforma web principal, replicando todas las funcionalidades clave.  
- Mejora la escalabilidad y apertura del sistema sin comprometer seguridad ni control administrativo.  


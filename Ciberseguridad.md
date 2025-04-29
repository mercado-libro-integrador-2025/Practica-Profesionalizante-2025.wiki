## Plan de Ciberseguridad

### Introducción

Este apartado documenta las prácticas de ciberseguridad aplicadas en las aplicaciones Web y Móvil de MercadoLibro, con el objetivo de proteger la información de los usuarios, asegurar la integridad del sistema y cumplir con normativas vigentes.

1. Aplicación Web (SPA)

### Amenazas identificadas:

Accesos no autorizados
Inyección de código (SQL, XSS)
Intercepción de datos en tránsito
Exposición de endpoints sensibles
Errores en control de roles

### Medidas implementadas:

| Medida                    | Descripción                                 |
|---------------------------|---------------------------------------------|
| HTTPS obligatorio         | Navegación segura y cifrada                 |
| Autenticación JWT         | Token seguro y controlado por expiración    |
| Validación y sanitización | En formularios frontend y backend           |
| Control de acceso         | Por roles (usuarios y admins)               |
| Política CORS             | Restringe accesos a dominios autorizados    |
| Logging de eventos        | Auditoría de acciones sospechosas           |

### Gestión de riesgos:

| Acción                    | Frecuencia   | Responsable                 |
|---------------------------|--------------|-----------------------------|
| Validación de formularios | Cada Sprint  | Dev Frontend: Nahir, Romina |
| Verificación de endpoints | Sprint 1 y 2 | Dev Backend: Marcelo, Ivette|
| Auditoría de roles y JWT  | Mensual      | Scrum Master: Ivette        |

2. Aplicación Móvil (Android)

### Amenazas identificadas:

Interceptación de datos por apps maliciosas
Permisos excesivos
Cierre inesperado ante errores no controlados
Persistencia insegura de datos sensibles

### Medidas implementadas:

| Medida                          | Descripción                               |
|---------------------------------|-------------------------------------------|
| HTTPS en peticiones             | Evita intercepción de datos               |
| Manejo de tokens                | Validación y renovación segura            |
| Permisos mínimos                | Sólo los necesarios para ejecutar         |
| Validación local de formularios | Evita fallos y sanitiza inputs            |
| Logs de errores en pruebas      | Registros para control de fallos críticos |

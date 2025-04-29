## Plan de Testing

### Introducción

El siguiente plan contempla la estrategia de pruebas para ambas aplicaciones (web y móvil), con enfoque manual y automatizado, siguiendo criterios ágiles y centrados en el usuario.

### Tipos de pruebas

| Tipo              | Descripción                                     |
|-------------------|-------------------------------------------------|
| Funcionales       | Validación del cumplimiento de requisitos       |
| Exploratorias     | Detección de errores no previstos               |
| Usabilidad/UI     | Facilidad de uso y diseño adaptativo            |
| Caja negra        | Validación desde interfaz sin conocer la lógica |
| Caja blanca       | Validación interna de procesos lógicos          |
| Regresión         | Revalidación tras nuevas funciones              |
| Stress (solo Web) | Carga masiva de acciones                        |

1. Aplicación Web (SPA)

### Estrategia:

Navegación manual (desktop y móvil)

Validación de rutas, formularios, carrito y login

Accesibilidad: contraste, teclado, legibilidad

### Herramientas:

Navegadores (Chrome, Firefox)

DevTools, Postman, Selenium (opcional)

### Evidencias:

Documentación de errores vía Issues en GitHub con capturas de pantalla/logs de consola

2. Aplicación Móvil (Android)

### Estrategia:

Emulador + dispositivo real (Android 5.0+)

Validación de pantallas, navegación, compras

Accesibilidad: tamaño de fuente, navegación táctil

### Evidencias:

Documentación de errores vía Issues en GitHub con capturas de pantalla/logs de consola

### Plantilla de Casos de Prueba (aplicable a ambas apps)
| ID   | Historia de Usuario | Caso de Prueba   | Precondiciones  | Pasos          | Resultado Esperado | Resultado Obtenido | TAGs      | Bugs  |
|------|---------------------|------------------|-----------------|----------------|--------------------|--------------------|-----------|-------|
| TC01 | US01                |Registro correcto |                 |                |                    | ✔ / ✘             | Funcional |#BUG001|
| TC02 | US03                |Agregar al carrito|                 |                |                    | ✔ / ✘             | UI        |       |

### Accesibilidad

1. App Web

Navegación mediante teclado validada

Etiquetas ARIA en botones y formularios

Contraste de color mínimo WCAG cumplido

2. App Móvil

Tipografía adaptable

Botones grandes y accesibles

Evaluación en modo alto contraste


El equipo se compromete a registrar todas las pruebas, errores y sugerencias de mejora de forma trazable y visible en GitHub y en la Wiki. Este documento se irá completando con nuevas evidencias a medida que se avancen los sprints.
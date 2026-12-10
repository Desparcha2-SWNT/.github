# FESTA

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Festa es una aplicación móvil que centraliza el descubrimiento de eventos y planes en Bogotá en un mapa interactivo, resolviendo el problema de que los planes se pierden entre publicaciones de redes sociales sin trazabilidad temporal clara, y de que los comercios pequeños no pueden competir por visibilidad sin pagar pauta. Su diferenciador central es un motor de Inteligencia Artificial Generativa que recomienda eventos personalizados y ayuda a los comercios a redactar automáticamente descripciones atractivas.

## 📚 Documentación

**Sitio del proyecto:** https://desparcha2-swnt.github.io/.github/

Requerimientos, arquitectura y servicios, calidad y cobertura de pruebas, uso de IA (bitácora de prompts), identidad de marca e instalación de la app.

---

## 🧩 Servicios y repositorios

| Repositorio | Responsabilidad |
|---|---|
| [festa-gateway](https://github.com/Desparcha2-SWNT/festa-gateway) | Puerta de entrada única: valida el token de sesión, limita peticiones por usuario y enruta a cada servicio. |
| [festa-auth-service](https://github.com/Desparcha2-SWNT/festa-auth-service) | Registro e inicio de sesión con correo, emisión y validación de JWT. El inicio con Google es versión futura. |
| [festa-user-service](https://github.com/Desparcha2-SWNT/festa-user-service) | Perfiles de personas y comercios, preferencias, consentimientos y verificación de comercios. |
| [festa-event-service](https://github.com/Desparcha2-SWNT/festa-event-service) | Eventos: crear, editar, cancelar, búsqueda geoespacial, filtros y «Parches en Vivo». |
| [festa-booking-service](https://github.com/Desparcha2-SWNT/festa-booking-service) | Confirmación de asistencia, boletos y código QR de un solo uso para el ingreso. |
| [festa-payment-service](https://github.com/Desparcha2-SWNT/festa-payment-service) | Cobro de boletería con Wompi. Versión futura: no se activa en el MVP. |
| [festa-notification-service](https://github.com/Desparcha2-SWNT/festa-notification-service) | Notificaciones push a partir de eventos de RabbitMQ. Android en el MVP; iOS es versión futura. |
| [festa-analytics-service](https://github.com/Desparcha2-SWNT/festa-analytics-service) | Asistentes confirmados y boletos vendidos, para el panel de comercio. |
| [festa-ai-service](https://github.com/Desparcha2-SWNT/festa-ai-service) | Recomendaciones conversacionales y descripciones de eventos con IA generativa. |
| [festa-infra](https://github.com/Desparcha2-SWNT/festa-infra) | Infraestructura compartida: RabbitMQ, PostgreSQL/PostGIS, MongoDB, Redis, monitoreo y despliegue en AWS. |
| [festa-mobile](https://github.com/Desparcha2-SWNT/festa-mobile) | Aplicación móvil en Flutter para Android. iOS es versión futura. |

---

## 👥 Autores — Equipo Desparchados
DIEGO ALEJANDRO JARA ARANGO	y RODRIGO HUMBERTO GUALTERO MARTINEZ
* BRAYAN LOAIZA LEAL
* CARLOS MARIO PIEDRAHITA ARANGO
* ISAAC DAVID PALOMO PERALTA
* JUAN SEBASTIÁN GUAYAZÁN CLAVIJO
* MANUEL ALEJANDRO GUARNIZO GARCIA  
* SEBASTIAN DUQUE CEBALLOS  

Innovación Software Apoyada en Nuevas Tecnologías (ISIS SWNT-1 y SWNT-101, SWNT-2 y SWNT-201, SWNT-3 y SWNT-301)  
Decanatura Ingeniería de Sistemas → Centro de Estudios en Ingeniería de Software y Ciencias de la Computación  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-2   

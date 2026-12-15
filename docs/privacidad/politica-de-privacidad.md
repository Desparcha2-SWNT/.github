# Política de privacidad y autorización de tratamiento de datos personales — Festa

**Versión:** 1.1 (borrador para revisión del equipo), diciembre de 2026
**Normativa:** Ley 1581 de 2012 y Decreto 1377 de 2013 (Colombia)
**Historia de Jira:** [SCRUM-129](https://desparcha2.atlassian.net/browse/SCRUM-129)

> Este texto es un borrador del equipo Desparcha2 para el piloto académico. Antes de usarlo fuera del piloto debe revisarlo quien tenga la responsabilidad legal del tratamiento. Los datos que aún no están definidos aparecen entre corchetes.

## 1. Quién trata tus datos

Festa es una aplicación para descubrir eventos en Bogotá, desarrollada por el equipo Desparcha2 como proyecto del curso Innovación Software Apoyada en Nuevas Tecnologías de la Escuela Colombiana de Ingeniería Julio Garavito.

- **Responsable del tratamiento:** equipo Desparcha2 [razón social o representante por definir].
- **Contacto para consultas y reclamos:** `Desparcha2@pruebacorreoescuelaingeduco.onmicrosoft.com`.

## 2. Qué datos recogemos

| Dato | Cuándo | Para qué |
|---|---|---|
| Correo electrónico y nombre | Al registrarte | Crear y identificar tu cuenta |
| Contraseña | Al registrarte con correo | Iniciar sesión. Solo guardamos una huella cifrada, nunca la contraseña |
| Foto e intereses (cultural, musical, deportivo, gastronómico) | Cuando completas tu perfil | Personalizar el perfil y las recomendaciones |
| Datos del comercio (nombre, ubicación, categoría, descripción) | Si registras un comercio | Verificarlo y mostrarlo a los usuarios |
| Ubicación del dispositivo | Solo si la autorizas en el mapa | Mostrar los eventos cercanos. Si la rechazas, usamos una ubicación predeterminada del piloto |
| Asistencias, entradas y códigos QR | Cuando confirmas tu asistencia | Gestionar tu ingreso al evento |
| Mensajes al asistente de IA | Cuando usas las recomendaciones | Responderte con eventos según lo que pides |
| Reportes de eventos | Cuando reportas un evento | Revisar el reporte y moderar el contenido |

No recogemos datos sensibles ni datos de menores de edad. La app está dirigida a mayores de 18 años: al registrarte confirmas que lo eres.

En esta versión no se cobran entradas, no se inicia sesión con Google y la app no envía notificaciones push. Si esas funciones se activan, esta política se actualizará antes.

## 3. Para qué usamos tus datos

- Crear tu cuenta y mantener tu sesión.
- Mostrarte eventos y recomendaciones acordes a tus intereses y a tu zona.
- Gestionar la asistencia y la validación del código QR.
- Verificar manualmente los perfiles de comercio.
- Atender consultas, reclamos y reportes.
- Cumplir obligaciones legales y proteger la seguridad del servicio.

No vendemos tus datos ni los usamos para fines distintos a estos sin pedirte una nueva autorización.

## 4. Con quién los compartimos

Solo con los proveedores necesarios para que Festa funcione, que los tratan por encargo nuestro:

- Amazon Web Services (AWS), proveedor de la nube donde se despliega el servicio y se guardan las bases de datos, en la región de Virginia del Norte (Estados Unidos) ([ADR 0001](../adr/0001-plataforma-aws.md));
- Mapbox, para mostrar el mapa;
- Groq, como proveedor del modelo de lenguaje de las recomendaciones y de las descripciones con IA ([ADR 0006](../adr/0006-proveedor-llm-groq.md)).

Los organizadores ven el nombre de quienes confirman asistencia a sus eventos, para gestionar el ingreso.

Tus datos se almacenan en servidores de AWS ubicados en Estados Unidos, así que se transfieren fuera de Colombia. Lo mismo puede ocurrir con los demás proveedores cuando operen en otro país. Lo hacemos con las garantías que exige la ley.

## 5. Cómo protegemos tus datos

- Comunicaciones cifradas con TLS.
- El correo y el nombre se guardan cifrados en la base de datos (AES-256).
- Cada servicio tiene su propia base de datos y ninguno lee la base de otro.
- Las contraseñas se guardan con un algoritmo de huella unidireccional.
- Los secretos y claves no se guardan en el código.
- Límite de intentos de inicio de sesión para frenar accesos no autorizados.

### Datos que la app guarda en tu teléfono

Festa es una app nativa y no usa cookies. En el almacenamiento del teléfono guarda solo lo necesario para funcionar: la sesión (en el almacenamiento cifrado del sistema), tu decisión sobre la ubicación y una copia de tus entradas para mostrarlas sin conexión. Se borra al cerrar sesión o al eliminar la cuenta. No usamos herramientas de analítica ni de publicidad que te sigan entre apps.

## 6. Tus derechos como titular

Puedes, en cualquier momento:

1. **Conocer** los datos que tenemos sobre ti.
2. **Actualizar y rectificar** tus datos.
3. **Pedir prueba** de la autorización que nos diste.
4. **Ser informado** del uso que hacemos de tus datos.
5. **Presentar quejas** ante la Superintendencia de Industria y Comercio por infracciones a la ley.
6. **Revocar la autorización y pedir la supresión** de tus datos. En la app, «Mi perfil» > «Eliminar mi cuenta» borra tus datos personales, cierra tus sesiones y avisa a los demás servicios para que también los eliminen.
7. **Acceder gratuitamente** a tus datos.

Para ejercer estos derechos escribe al correo de contacto de la sección 1. Responderemos las consultas en máximo 10 días hábiles y los reclamos en máximo 15 días hábiles, como indica la ley.

## 7. Cuánto tiempo los conservamos

Mientras tu cuenta esté activa. Si la eliminas, borramos tus datos personales. Podemos conservar, de forma anonimizada o por el tiempo que exija la ley, los registros de seguridad.

## 8. Cambios en esta política

Si la política cambia, publicaremos la nueva versión y te lo avisaremos en la app. Guardamos junto a tu cuenta la fecha y la versión de la política que autorizaste.

---

## Texto de la autorización en la app (aviso corto)

Se muestra en la pantalla de registro, junto a una casilla que debe marcarse para poder crear la cuenta. Es el texto que enlaza a esta política:

> **Autorizo el tratamiento de mis datos personales.** Autorizo a Festa a recolectar, almacenar y usar mis datos personales (correo, nombre, perfil, intereses y, si lo permito, mi ubicación) para crear mi cuenta, recomendarme eventos y gestionar mis entradas, según la [Política de privacidad](./politica-de-privacidad.md) (versión 1.1). Puedo conocer, actualizar, rectificar y suprimir mis datos y revocar esta autorización cuando quiera, escribiendo a Desparcha2@pruebacorreoescuelaingeduco.onmicrosoft.com o eliminando mi cuenta en la app.

En la app el aviso corto dice: «Autorizo el tratamiento de mis datos personales según la Política de privacidad de Festa (versión 1.1). Puedo conocerlos, actualizarlos y suprimirlos cuando quiera.», con enlaces a esta política y a los [Términos y condiciones](../legal/terminos-y-condiciones.md). Una segunda casilla, aparte, confirma la mayoría de edad y la aceptación de los términos.

Si la persona no marca la casilla, el registro no se completa (el servicio responde 400). Al registrarse se guardan la fecha y la versión de la política autorizada (SCRUM-126).

## Cambios de versión

- **1.1 (diciembre de 2026):** sin Google ni pagos en esta versión; se agregan los reportes, lo que ve el organizador, los datos guardados en el teléfono, la confirmación de mayoría de edad y la opción «Eliminar mi cuenta» de la app.
- **1.0:** primera versión.

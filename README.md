# Nuestro primer Año Nuevo juntos 💫

Dos apps de una sola página, sin login, para nuestro primer Año Nuevo juntos.

## Las dos apps

| App | Archivo | Para quién |
| --- | --- | --- |
| Carta de amor | `index.html` | Para mi niña hermosa: un recorrido con mensajes de amor que termina con la pregunta **¿Me amas?** (Sí / No + motivo opcional). |
| Buzón del corazón | `para-mi-k7x9q2.html` | Para mí: recibe su respuesta automáticamente y la muestra al momento. |

## Cómo funciona la respuesta

- Las respuestas se guardan en un objeto anónimo y gratuito de [restful-api.dev](https://restful-api.dev) (API pública de prototipado, sin cuentas ni login, con CORS habilitado).
- La URL del objeto vive en `mailbox.js`. La privacidad se basa en que ese identificador es difícil de adivinar; cualquiera que lo conozca podría leer o escribir las respuestas. No guardar ahí información sensible.
- La app de ella envía la respuesta al tocar **Sí** o **No** (lee el objeto, añade la respuesta y lo actualiza). La app mía lo consulta cada 8 segundos.
- Es un servicio gratuito de demostración, sin garantía de conservación de datos. Por eso la app mía guarda además cada respuesta recibida en el `localStorage` del navegador: una vez recibida, no se pierde aunque el servicio borre el objeto.

## Despliegue

El workflow `.github/workflows/pages.yml` publica el sitio en GitHub Pages en cada push a `main`.

URLs:

- Ella: `https://htmlcodes11001.github.io/nuestro-primer-ano-nuevo/`
- Yo: `https://htmlcodes11001.github.io/nuestro-primer-ano-nuevo/para-mi-k7x9q2.html`

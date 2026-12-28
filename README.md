# Nuestro primer Año Nuevo juntos 💫

Dos apps de una sola página, sin login, para nuestro primer Año Nuevo juntos.

## Las dos apps

| App | Archivo | Para quién |
| --- | --- | --- |
| Carta de amor | `index.html` | Para mi niña hermosa: un recorrido con mensajes de amor que termina con la pregunta **¿Me amas?** (Sí / No + motivo opcional). |
| Buzón del corazón | `para-mi-k7x9q2.html` | Para mí: recibe su respuesta automáticamente y la muestra al momento. |

## Cómo funciona la respuesta

- Las respuestas se guardan en un buzón anónimo y gratuito en [jsonblob.com](https://jsonblob.com) (sin cuentas ni login).
- El identificador del buzón vive en `mailbox.js`. La privacidad se basa en que ese identificador es difícil de adivinar; cualquiera que lo conozca podría leer o escribir las respuestas. No guardar ahí información sensible.
- La app de ella envía la respuesta al tocar **Sí** o **No**; la app mía consulta el buzón cada 8 segundos.
- jsonblob elimina buzones tras 30 días sin actividad; el uso normal de las apps lo mantiene activo.

## Despliegue

El workflow `.github/workflows/pages.yml` crea el buzón la primera vez (si `mailbox.js` no existe), verifica que se pueda leer y escribir, lo guarda en el repo y publica todo en GitHub Pages.

URLs:

- Ella: `https://htmlcodes11001.github.io/nuestro-primer-ano-nuevo/`
- Yo: `https://htmlcodes11001.github.io/nuestro-primer-ano-nuevo/para-mi-k7x9q2.html`

# DeliFast · Landing (delifast.es)

Página de presentación de DeliFast para negocios de comida rápida: qué es, capturas de la app y del panel, y un
formulario de contacto. Web estática hecha con **Astro 7** y **Tailwind CSS 4**, pensada para alojarse en **Netlify**.

Los colores y las fuentes (Poppins para títulos, Inter para texto) son los mismos que el panel web
(`DeliFast_Web`). Las capturas salen del archivo de Figma de DeliFast.

## Desarrollo

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # genera dist/
npm run preview   # sirve dist/ en local
```

Requiere Node 22 o superior.

## Estructura

```
src/
  assets/capturas/      capturas exportadas de Figma (Astro las optimiza a WebP)
  components/           Cabecera, Pie, Logo, Telefono, Navegador, FormularioContacto
  layouts/Base.astro    <head>, metadatos SEO/Open Graph, cabecera y pie
  pages/index.astro     la landing
  pages/privacidad.astro
  styles/global.css     tokens de marca (@theme de Tailwind)
public/                 favicon, og.png (imagen al compartir), robots.txt
netlify.toml            build, cabeceras de seguridad y caché
```

## Formulario de contacto (Netlify Forms)

El formulario `contacto` (nombre, email, negocio opcional, mensaje y casilla de privacidad) usa Netlify Forms:

1. En Netlify: **Project configuration → Forms → Enable form detection**.
2. Despliega. Netlify detecta el formulario en el HTML generado.
3. En **Forms → contacto → Form notifications** añade un aviso por email para recibir los mensajes.

Se envía con `fetch` y muestra "✓ ¡Mensaje enviado! Te responderé pronto." sin recargar. Lleva un campo trampa
(`campo-trampa`) contra bots. En local (`npm run dev`) el envío falla porque no hay Netlify detrás: es normal.

## Despliegue en Netlify

1. Sube el repositorio a GitHub.
2. En Netlify: **Add new project → Import an existing project** y elige el repositorio. `netlify.toml` ya indica
   `npm run build` y la carpeta `dist`.
3. **Domain management**: añade `delifast.es` (y `www.delifast.es`) y sigue los pasos de DNS.

## Pendiente antes de publicar

- Completar los datos del responsable (NIF, domicilio, correo) en `src/pages/privacidad.astro`.
- Si quieres, añadir los enlaces de Google Play / App Store cuando la app esté publicada.

# Catalogue PDF Generator

Proyecto mínimo con Astro, React, TypeScript y Heroicons.

Astro usa Vite para el servidor de desarrollo y la compilación. Tailwind CSS v4
está integrado mediante su plugin oficial de Vite; no hace falta instalar Vite
aparte.

## Estructura

```text
public/                  Recursos estáticos
src/
├── components/          Componentes React reutilizables
│   ├── catalogue/       Formulario, lista y fila de producto
│   └── ui/              Campos y botón compartidos
├── layouts/             Estructura compartida de páginas Astro
├── lib/
│   ├── images/          Lectura y validación de imágenes
│   └── pdf/             Documento y exportación PDF
├── pages/               Rutas de la aplicación
├── styles/              Tailwind y estilos base
└── types/               Modelos de catálogo y tipos de terceros
```

La pantalla permite agregar y quitar productos y descargar el catálogo como PDF
directamente en el navegador. El objeto `Catalogue` requiere `currency: string`;
cada producto requiere nombre y precio. La moneda es un código ISO 4217
obligatorio (por ejemplo, EUR o USD). La imagen (JPG/PNG de hasta 5 MB) y la
descripción son opcionales. Los datos no se envían a un servidor ni persisten al
recargar la página.

La interfaz usa utilidades Tailwind CSS v4 para el diseño responsive: paneles
en columnas desde 801 px y apilados en pantallas menores, con campos y filas
compactos en móvil.

Los componentes React separan la coordinación del catálogo (`CatalogueBuilder`),
el borrador del producto (`ProductForm`), la colección y cada fila
(`ProductList` y `ProductListItem`). `InputField`, `TextAreaField` e `ImageField`
encapsulan controles con necesidades distintas; `Button` comparte solo variantes
de estilo y comportamiento comunes.

La transformación está separada de la interfaz:

- `src/types/catalogue.ts`: modelo tipado del catálogo.
- `src/lib/pdf/build-catalogue-document.ts`: transforma el modelo en la
  definición A4 de pdfmake y contiene la función de descarga.
- `src/lib/images/read-image-file.ts`: valida y convierte imágenes locales a
  Data URL para incrustarlas en el PDF.

Los iconos se importan individualmente desde `@heroicons/react/24/outline` o
`@heroicons/react/24/solid`.

## SEO e indexación

El sitio configura la URL pública `https://catalogue-pdf-generator.onrender.com`
en `astro.config.mjs`. Al compilar, la integración oficial `@astrojs/sitemap`
genera `sitemap-index.xml` y el sitemap de las rutas estáticas. `robots.txt`
permite el rastreo y anuncia la URL del sitemap. El layout incluye canonical,
description, Open Graph y Twitter Card.

Para verificar la propiedad URL-prefix en Google Search Console:

1. Añade `https://catalogue-pdf-generator.onrender.com/` como propiedad.
2. Selecciona la verificación mediante etiqueta HTML y copia el valor del
   atributo `content` que proporciona Google.
3. En Render, añade la variable de entorno de build
   `PUBLIC_GOOGLE_SITE_VERIFICATION` con ese valor y vuelve a desplegar.
   El layout emitirá la etiqueta `google-site-verification`.
4. Cuando el despliegue termine, abre
   `https://catalogue-pdf-generator.onrender.com/robots.txt` y
   `https://catalogue-pdf-generator.onrender.com/sitemap-index.xml`; después,
   envía `sitemap-index.xml` desde la sección Sitemaps de Search Console.

La variable de verificación es opcional. No se debe inventar el token: lo genera
Search Console para la propiedad.

## Desarrollo

```sh
npm run dev
npm run build
npm run preview
```

Para priorizar la caché y ver las solicitudes de red detalladas al instalar
dependencias, usa `npm install --prefer-offline --verbose`.

## Documentación

- [Instalar Astro](https://docs.astro.build/en/install-and-setup/)
- [Integración React de Astro](https://docs.astro.build/en/guides/integrations-guide/react/)
- [Tailwind CSS con Astro](https://tailwindcss.com/docs/installation/framework-guides/astro)
- [Heroicons para React](https://github.com/tailwindlabs/heroicons#react)
- [Integración Sitemap de Astro](https://docs.astro.build/en/guides/integrations-guide/sitemap/)
- [Verificar la propiedad en Google Search Console](https://support.google.com/webmasters/answer/9008080)
- [pdfmake: uso en el navegador](https://pdfmake.github.io/docs/0.3/getting-started/client-side/)
- [pdfmake: definición del documento](https://pdfmake.github.io/docs/0.3/document-definition-object/)

# La Esquina de la 24

Sitio web bilingüe (español / inglés) de un emprendimiento familiar ecuatoriano que une una cafetería artesanal
y una florería: portada, nosotros, galería, vista previa del menú, contacto y una página con el menú completo.

**Stack:** Angular 19 (componentes standalone, rutas con carga diferida) · TypeScript · SCSS · sin backend

## Qué muestra
- Contenido del negocio en un solo lugar (`src/app/core/config/site.config.ts`): nombre, descripción, horarios,
  teléfonos y redes. Cambiar un dato no obliga a tocar componentes.
- Menú completo con categorías y precios en USD (`src/app/features/menu/menu.data.ts`).
- Cambio de idioma sin recargar, con SEO base (metadatos y Open Graph) en `src/index.html`.

## Estructura
```
src/app/core/config   configuración central del negocio
src/app/features      home (secciones: hero, nosotros, galería, menú, contacto) y menú
src/app/layout        navegación y pie de página
src/app/shared        modelos, pipes, directivas y servicio de idioma
```

## Ejecutar
```bash
npm install
npm start          # http://localhost:4200
npm run build      # salida en dist/la-esquina-de-la-24/browser
```
Despliegue estático en Vercel con `vercel.json` (reescritura de rutas a `index.html`).

## Siguientes pasos posibles
Pedidos por WhatsApp desde el menú, panel simple para editar el menú y fotos optimizadas por dispositivo.

# Guia Tecnica: UI Neo-Brutalist y Componentes MDX

> **Alcance:** Convenciones practicas de estilos Tailwind CSS v4, plantillas Astro y componentes MDX bajo `src/styles/`, `src/components/` y `src/layouts/` que no cubre el chequeo automatico.

## 1. Cuando Aplica

- Al crear o modificar componentes visuales en `src/components/` o plantillas en `src/layouts/`.
- Al agregar o ajustar renderizadores tipograficos MDX en `src/components/mdx/`.
- Al definir estilos, utilidades o tokens visuales en `src/styles/global.css`.

## 2. Reglas y Convenciones

- **Tokens y utilidades Tailwind v4 en `src/styles/global.css`:** El proyecto usa Tailwind CSS v4 mediante `@tailwindcss/vite` sin `tailwind.config.*`. Reutiliza los tokens de `@theme` (`--color-neo-bg`, `--color-neo-surface`, `--color-neo-primary`, `--color-neo-secondary`, `--color-neo-tertiary`, `--color-neo-container-highest`, `--color-neo-container-lowest`) y las utilidades declaradas con `@utility` (`neo-border`, `neo-shadow`, `neo-shadow-lg`, `neo-card`, `neo-button`) antes de escribir clases arbitrarias equivalentes.
- **Registro centralizado de componentes MDX:** Todo componente tipografico nuevo en `src/components/mdx/` debe exportarse en el mapa `components` de `src/components/mdx/index.ts` para que `src/pages/blog/[slug].astro` lo aplique mediante `<Content components={components} />`.
- **Propagacion de atributos en MDX:** Los componentes en `src/components/mdx/*.astro` deben recibir `Astro.props`, propagarlos con `{...props}` y renderizar `<slot />` para preservar atributos generados por Markdown/Shiki.
- **Importacion de `.astro` desde TypeScript:** Importar componentes `.astro` en archivos `.ts` (como `src/components/mdx/index.ts`) depende de `declare module '*.astro'` en `src/env.d.ts` y de los tipos generados por `astro check` / `astro sync`.
- **Formateo uniforme de fechas:** Usa `src/components/FormattedDate.astro` (`style="long"` o `style="short"`) para mostrar fechas en locale `es-AR` dentro de etiquetas semanticas `<time datetime={...}>`.
- **Servicio de imagenes sin procesamiento nativo:** `astro.config.mjs` configura `passthroughImageService()`. No asumas optimizacion en tiempo de build con `sharp` ni agregues dependencias nativas de imagen.
- **Layout maestro:** Todas las paginas deben envolver su contenido en `src/layouts/Layout.astro` pasando `title`, delegando en el la barra superior, el `Sidebar` y el pie de pagina.

## 3. Patron de Referencia (Ejemplo Real)

Componente MDX (`src/components/mdx/H1.astro`):

```astro
---
const props = Astro.props;
---
<h1 class="text-4xl md:text-5xl font-display font-bold uppercase tracking-[-0.02em] mb-6 mt-8 p-4 bg-neo-primary text-white neo-border neo-shadow" {...props}>
  <slot />
</h1>
```

Registro en `src/components/mdx/index.ts` y consumo en `src/pages/blog/[slug].astro`:

```ts
import H1 from './H1.astro';
export const components = { h1: H1 /* ... */ };
```

```astro
<Content components={components} />
```

## 4. Errores Frecuentes a Evitar

- Evitar crear `tailwind.config.js` o duplicar sombras/bordes con valores arbitrarios -> usar los bloques `@theme` y `@utility` de `src/styles/global.css`.
- Evitar crear un componente en `src/components/mdx/` sin registrarlo en `src/components/mdx/index.ts` -> el elemento Markdown se renderizara sin estilo Neo-Brutalist.
- Evitar formatear fechas manualmente con `toLocaleDateString` en cada pagina -> reutilizar `src/components/FormattedDate.astro`.
- Evitar omitir `{...props}` en componentes MDX -> rompe atributos inyectados por MDX o Shiki (por ejemplo en `Pre.astro`).

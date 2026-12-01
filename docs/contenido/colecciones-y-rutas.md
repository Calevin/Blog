# Guia Tecnica: Colecciones de Contenido y Rutas Estaticas

> **Alcance:** Convenciones practicas para el esquema de contenido Markdown/MDX, sincronizacion de secciones y generacion de rutas estaticas en `src/content.config.ts`, `src/content/blog/` y `src/pages/`.

## 1. Cuando Aplica

- Al crear o editar articulos en `src/content/blog/`.
- Al modificar el esquema de frontmatter o el parsing de fechas en `src/content.config.ts`.
- Al agregar, renombrar o reordenar secciones en `src/pages/[section]/index.astro` o `src/components/Sidebar.astro`.
- Al ajustar generacion de slugs o enlaces internos en `src/pages/blog/[slug].astro`.

## 2. Reglas y Convenciones

- **Content Layer API (`glob`):** La coleccion `blog` en `src/content.config.ts` carga archivos `**/*.{md,mdx}` desde `./src/content/blog` usando `astro/loaders`. El identificador `post.id` determina directamente el parametro `slug` en `src/pages/blog/[slug].astro`.
- **Formato de fechas en frontmatter:** `dateSchema` en `src/content.config.ts` acepta `Date` o cadenas `DD-MM-YYYY` / `DD/MM/YYYY` con hora `HH:mm` opcional (normalizadas a `Date` ISO). Mantener este formato garantiza ordenamiento consistente entre articulos.
- **Sincronizacion en 3 puntos al modificar secciones:** Las secciones no se derivan automaticamente de una unica tabla compartida. Cualquier alta o cambio de nombre exige actualizar en sincronia:
  1. El `z.enum([...])` de `section` en `src/content.config.ts` (en mayusculas, por ejemplo `01_INPUT`).
  2. El arreglo `sections` en `src/pages/[section]/index.astro` (`id` en minusculas para la ruta y `title` en mayusculas para filtrar `post.data.section`).
  3. Los enlaces de navegacion en `src/components/Sidebar.astro`.
- **Ordenamiento determinista de listados:** En `src/pages/[section]/index.astro`, los articulos se ordenan por `pubDate` descendente y se desempata por `post.id.localeCompare` descendente. Preserva el desempate determinista si modificas listados o paginas de indice.
- **Enlaces internos y proxy Nginx:** Los enlaces a articulos usan barra final (`/blog/${post.id}/`). El `Dockerfile` configura `absolute_redirect off;` en Nginx para evitar redirecciones con puerto interno detras de Caddy; evita rutas con host absoluto en plantillas.

## 3. Patron de Referencia (Ejemplo Real)

Esquema y carga en `src/content.config.ts`:

```ts
const blog = defineCollection({
  loader: glob({ pattern: "**/*.{md,mdx}", base: "./src/content/blog" }),
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: dateSchema,
    updatedDate: dateSchema.optional(),
    section: z.enum(["01_INPUT", "02_OUTPUT", "03_MY_SERVER", "04_MY_SETUP", "05_IA"]),
  }),
});
```

Generacion de rutas y renderizado en `src/pages/blog/[slug].astro`:

```ts
export async function getStaticPaths() {
  const posts = await getCollection("blog");
  return posts.map((post) => ({
    params: { slug: post.id },
    props: post,
  }));
}
```

## 4. Errores Frecuentes a Evitar

- Evitar agregar una seccion solo en `src/content.config.ts` -> la ruta `/<seccion>` dara 404 y no aparecera en `Sidebar.astro`.
- Evitar usar `post.slug` (API heredada de Astro v4) -> en Astro 6 con `glob` loader el identificador es `post.id` y el renderizado usa `render(post)` desde `astro:content`.
- Evitar fechas ambiguas en formato estadounidense (`MM-DD-YYYY`) -> `dateSchema` interpreta `DD-MM-YYYY` o `DD/MM/YYYY`.

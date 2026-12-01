<!-- BEGIN seb-harness:managed -->
<!-- BLOQUE GESTIONADO POR seb-harness. NO EDITAR: se actualiza en cada install.sh -->
# Gobernanza del Proyecto (`seb-harness`)

Este repositorio opera bajo **`seb-harness`** (SDD + Verificación Determinista).

## Fuentes de Verdad Base
1. **`docs/constitution.md`**: Ley suprema de arquitectura, stack, dominio y estilo (si no existe, ejecuta `seb-iniciador`).
2. **`MEMORY.md`**: Callejones sin salida, restricciones técnicas y decisiones históricas.

## Enrutamiento Operativo
- **Flujo SDD completo** (features, cambios de arquitectura, contratos públicos, nuevas dependencias o riesgo medio/alto): **lee `.agents/SEB-HARNESS.md` antes de actuar** y delega el control al binario `.seb/bin/seb` (`status`, `help`, `spec-next`, `plan-lock`, `verify`, `oneoff`).
- **Flujo Rápido (`FAST`)** (solo cambios menores de bajo riesgo, `<= 4` archivos y `<= 100` líneas por defecto, sin cambios de arquitectura/contratos/dependencias): **se inicia únicamente invocando el skill `seb-fast-task`** (`.agents/skills/seb-fast-task/SKILL.md`), que genera 2 artefactos acotados sellados y verificados con `.seb/bin/seb`.
<!-- END seb-harness:managed -->

## Instrucciones Propias del Proyecto

### Comandos Esenciales

En NixOS sin `direnv` activo, ejecuta cada comando dentro de `nix develop -c <comando>` (definido en `flake.nix` y `.envrc`).

```bash
npm run dev        # Servidor de desarrollo Astro
npm run check      # Validacion de tipos y colecciones Astro (astro check)
npm run typecheck  # Verificacion TypeScript estricto (tsc --noEmit)
npm run build      # Compilacion estatica a dist/
npm test           # Suite completa: check + typecheck + build
```

### Arquitectura (Vista Macro)

- **Stack:** Astro 6 (SSG), TypeScript estricto, Tailwind CSS v4 (`@tailwindcss/vite`), MDX y Shiki sobre Node.js 22 (`flake.nix`).
- **Estructura raiz:** `src/` (codigo y contenido), `docs/` (constitucion, casos de uso y guias tecnicas), `specs/` (ciclo SDD), `Dockerfile` y `docker-compose.yml` (runtime Nginx tras Caddy).
- **Capas en `src/`:** `content/blog/` y `content.config.ts` (contenido y validacion Zod), `layouts/` y `pages/` (plantilla maestra y rutas estaticas), `components/` y `components/mdx/` (UI y renderizado MDX), `styles/global.css` (tema y utilidades).
- **Estilo arquitectonico:** Generacion estatica pura sin frameworks cliente pesados, bajo sistema visual Editorial Neo-Brutalism.

### Documentacion (Progressive Disclosure)

- **No leas toda la documentacion por adelantado.**
- Consulta unicamente el archivo que corresponda a tu tarea actual segun este mapa:

| Cuándo leer | Ruta |
| :--- | :--- |
| Antes de disenar cambios, tocar arquitectura o agregar dependencias | `docs/constitution.md` |
| Ante errores de entorno (NixOS/Astro) o antes de proponer enfoques tecnicos | `MEMORY.md` |
| Al consultar o modificar comportamiento funcional verificado del sistema | `docs/use-cases/README.md` |
| Al crear o editar estilos Tailwind v4, layouts o componentes MDX | `docs/frontend/ui-y-mdx.md` |
| Al editar articulos, esquema de frontmatter, secciones o rutas estaticas | `docs/contenido/colecciones-y-rutas.md` |

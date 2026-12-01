# Paola Hoyos Collection — instrucciones del proyecto

Marca de ropa de moda de mujer. Sitio web de tienda: la acción principal es **Comprar online**.
Este proyecto es independiente de Método EVR.

## Objetivo
Una página web deslumbrante, de nivel figma.com / x.ai, con aspecto de marca de moda de lujo:
fotografía grande, tipografía editorial, movimiento sutil, cero aspecto genérico de plantilla.

## Cómo trabajar
- Idioma del sitio: español.
- Tipo de página: producto (marca física). Usar la skill `taste-skill` para construir y su `gate.mjs` para verificar.
- Skills instaladas en `.claude/skills/`: `taste-skill`, `impeccable` (usar `/impeccable init`), y las de Emil Kowalski
  (`animate`, `emil-design-eng`, `choreograph`, `review-animations`, ...).
- MCP en `.mcp.json`: Playwright (probar la página en navegador) y Figma (referencias de diseño).
- El sitio vive en `site/` (`site/index.html`, `site/assets/`). Previsualizar: `npm run dev`.
- Sin fotos propias de la marca, usar fotos de ejemplo y marcarlas en el informe como provisionales.
- Nunca inventar reseñas, clientes ni cifras.

# AGENTS.md · react-portfolio-dash

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

Portfolio con React 19, TypeScript, Vite, Tailwind y shadcn/ui, hecho con GitHub Spark.

## Estructura

- `src/pages`, `src/components`: interfaz (`components/ui` es shadcn, no se edita a mano)
- `src/context`, `src/hooks`: estado y datos
- `src/api/mockData.ts`: datos simulados
- `PRD.md`: qué hace el producto

## Comandos

```bash
npm ci
npm run dev
npm run lint
npm run build
npm run test
```

Con Node 24 no pasa hoy: `npm run lint`. Ya fallaba antes de actualizar dependencias.

## Reglas

- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.

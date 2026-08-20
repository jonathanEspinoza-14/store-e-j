# React + TypeScript + Vite

## Base de datos gratuita

La configuración para Supabase Free está en `supabase/schema.sql` y las variables necesarias en `.env.example`.

1. Crea un proyecto gratuito en Supabase.
2. Abre `SQL Editor` y ejecuta `supabase/schema.sql`.
3. Copia `.env.example` como `.env.local`.
4. Sustituye `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` por los valores de `Project Settings > API`.
5. Reinicia Vite con `npm run dev`.

La clave debe ser la `anon public`; nunca uses `service_role` en el navegador. Hasta configurar esas variables, la tienda continúa usando el almacenamiento local.

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.

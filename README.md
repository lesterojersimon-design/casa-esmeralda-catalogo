# Casa Esmeralda

Sitio web de joyería conectado al catálogo de Supabase.

## Editar el catálogo

Abre el [editor de tablas de Supabase](https://supabase.com/dashboard/project/imtskpuyqfnjaoogehyc/editor) y modifica `public.catalog_items`.

- Edita `kind`, `reference`, `weight` o `category` para cambiar una pieza.
- Cambia `active` a `false` para ocultarla sin borrarla.
- Conserva `image_key` para usar la foto original. Para una pieza nueva, deja `image_key` vacío y pega una URL pública `https://` en `image_url`.
- `sort_order` controla la posición de cada pieza.

El sitio solo tiene permiso público de lectura; los cambios se hacen desde el panel de Supabase, no desde una API pública de escritura.

## Base de datos

Proyecto Supabase: `casa-esmeralda-catalogo` (organización Nuxpanel, plan Free). La migración de la tabla está en `supabase/migrations`.

Los 286 productos del archivo original están cargados en Supabase; `supabase/seed.csv` conserva una copia editable de esos datos.

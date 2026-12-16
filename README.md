# Stokka

Stokka es la aplicación de gestión de inventario de los almacenes **Eléctrico** y **Mecánico**
(PWA con Supabase como base de datos y OpenAI para la lectura de facturas y la búsqueda por foto).

- `index.html`: selector de almacén.
- `almacen-electrico/`, `almacen-mecanico/`: cada almacén (manifiesto, service worker, iconos).
- `shared/`: código común.
- `supabase/functions/bright-worker/`: función que hace de intermediaria con OpenAI.
- `SEGURIDAD.md`: notas de seguridad.

Los nombres internos de los almacenes ("Almacén Eléctrico", "Almacén Mecánico") no cambian.

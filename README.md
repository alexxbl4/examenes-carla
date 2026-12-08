# Planning de Carla

App web para organizar el estudio y los exámenes. Funciona en móvil, tablet y ordenador, y se puede añadir a la pantalla de inicio para usarla como una app.

Los datos se guardan en Supabase (proyecto «Cuentas», esquema `planning`). La app solo puede leer y escribir mediante funciones que piden el código de acceso, así que el código no debe subirse nunca a este repositorio.

## Publicarla en GitHub Pages

1. Crea un repositorio (por ejemplo `planning-carla`) y sube todos estos archivos a la raíz.
2. En el repositorio, ve a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En un par de minutos tendrás el enlace: `https://TU-USUARIO.github.io/planning-carla/`

## Instalarla como app

- **iPhone o iPad:** abre el enlace en Safari → botón Compartir → **Añadir a pantalla de inicio**.
- **Android:** abre el enlace en Chrome → menú ⋮ → **Instalar app** o **Añadir a pantalla de inicio**.

La primera vez que se abre en cada dispositivo pide el código de acceso. En iPhone y iPad la app de la pantalla de inicio guarda sus datos aparte de Safari, así que hay que escribir el código dentro de la app una vez.

## Actualizar la app

Si cambias `index.html`, sube también el número de versión de `CACHE` en `sw.js` (por ejemplo `planning-carla-v2`) para que los móviles descarguen la versión nueva.

## Cambiar el código de acceso

En Supabase → proyecto «Cuentas» → SQL Editor:

```sql
update planning.access
set code_hash = extensions.crypt('NUEVO-CODIGO', extensions.gen_salt('bf', 8))
where id = 1;
```

Después habrá que escribir el código nuevo en cada dispositivo.

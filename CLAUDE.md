# App de entrenamiento — contexto del proyecto

PWA personal de seguimiento de entrenamiento de gimnasio. Marta la usa en el
móvil, instalada en la pantalla de inicio. Desplegada en GitHub Pages.

## Qué es y qué NO es

- Un solo fichero `index.html` con HTML + CSS + JS en crudo. **Sin frameworks,
  sin build, sin dependencias, sin npm.** Se abre con doble clic y funciona.
- No hay backend. No hay cuentas. No hay sincronización entre dispositivos.
- Si en algún momento hace falta sincronizar, la opción prevista es Firestore
  encima de lo que ya hay. Ojo: Cloud Storage de Firebase exige plan Blaze
  (tarjeta), así que las imágenes seguirían en local.

## Estructura de ficheros

```
index.html                 toda la app
sw.js                      service worker (caché offline)
manifest.webmanifest       nombre, iconos, standalone
icon-192.png
icon-512.png
icon-512-maskable.png      con margen extra para el recorte redondo de Android
fonts/*.woff2              Barlow / Barlow Condensed (latin), cacheadas por sw.js
PRODUCT.md, DESIGN.md      contexto de producto y sistema visual (impeccable)
.impeccable/               brief de superficie, maquetas de decisión, capturas
```

Rutas siempre relativas (`./`), porque Pages sirve desde un subdirectorio.

## Modelo de datos

Todo el estado es **un único objeto** guardado en IndexedDB: base `gym`,
store `kv`, clave `state`.

```js
{
  config: {
    days: [                        // el orden del array = Dia 1, Dia 2...
      { name: "Dilluns · Push",
        note: "Pit, espatlla lateral i tríceps · RIR 1–2",
        ex: [ { name, target, img } ] }   // img = data URL o ausente
    ]
  },
  weeks: {
    "2026-12-01": {                // clave = LUNES de esa semana (keyOf/monday)
      "0": {                       // índice de día dentro de config.days
        "_d": "2026-12-03",         // fecha real de la sesión (opcional)
        "0": { s, r, w, f, n }      // índice de ejercicio
      }
    }
  }
}
```

- `s` series, `r` reps, `w` peso — **strings**, no números (admiten "32.5" y
  campo vacío). La coma se normaliza a punto al escribir.
- `f` sensación: `"g"` cómodo / `"y"` medio / `"r"` duro. Ausente = sin marcar.
- `n` nota de esa semana para ese ejercicio.
- `_d` convive con los índices numéricos dentro del objeto del día. Cualquier
  recorrido de ejercicios debe iterar sobre `config.days[di].ex`, nunca sobre
  `Object.keys()` del día, o se colará `_d`.

Borrar un ejercicio de `config` **no** borra los registros históricos: los
índices se desplazan. Es un compromiso asumido, no un bug a arreglar a lo
tonto. Si algún día molesta, la solución es dar un `id` estable a cada
ejercicio y migrar `weeks` — no parchear por encima.

## Sincronización (Firebase, dic. 2026)

- Proyecto Firebase `entrenament-guillem` (plan Spark, gratis). Auth correo/contraseña
  + Firestore (default) en europe-west3. Sin SDK: llamadas REST desde `index.html`
  (`fbLogin`, `fbToken`, `fsGet`, `fsPut`, `syncNow`).
- Datos: `users/{uid}/data/state` = {data: JSON sin fotos, mtime}; fotos en
  `users/{uid}/img/{hash}`. Gana el `state.mtime` más reciente.
- Reglas: solo el uid propio y solo el correo de la usuaria (NO se guardan en este
  repo público para no exponer el correo). Para cambiarlas: `firebase deploy --only
  firestore:rules` falla con 400 en este proyecto; se publicaron llamando a la API
  firebaserules (POST rulesets + POST releases `cloud.firestore`).
- Primer arranque en un dispositivo sin sesión: pantalla de inicio de sesión
  (`maybeLogin`/`showLogin`) ANTES de la frase del día; solo una vez por dispositivo
  (`localStorage` `ent_login`). Orden: login → frase → guía.
- La config de Firebase (apiKey, projectId) es pública por diseño; la seguridad está
  en las reglas.

## Imágenes

Se redimensionan a 720 px y se guardan como data URL JPEG (`shrink()`) dentro
del propio `config`. Así la exportación a JSON lo lleva todo y no hay que
gestionar blobs ni URLs. Si las fotos crecen mucho, bajar calidad antes que
cambiar de mecanismo.

## Copia de seguridad

⚙ → Exporta / Importa un `.json` con `{v:1, exported, data:state}`. Es la única
red de seguridad que hay: sin backend, si se pierde el móvil se pierde todo.
Mantener este botón funcionando es prioritario sobre cualquier otra feature.

## Al desplegar

Subir la versión de la constante `C` en `sw.js` (`entrenament-v1` →
`entrenament-v2`) **en cada cambio de código**. Si no, los móviles siguen
sirviendo la versión vieja desde caché y parecerá que el cambio no se ha
aplicado.

```bash
git add . && git commit -m "..." && git push
```

Pages se actualiza solo en un minuto.

## Convenciones

- Interfaz **en catalán**. Nada de inglés en lo que ve el usuario.
- Estética "dorsal de cursa" (rediseño dic. 2026, ver `PRODUCT.md`,
  `.impeccable/surfaces/index-html.md` y `DESIGN.md`): tema claro, franja
  naranja `#ff4b1f`, dorsales Tyvek `#f8f7f2` sobre asfalto `#e9e8e2`, tinta
  `#111214`. Azul `#1d5bd8` SOLO para subidas y rojo `#d6331f` SOLO para bajadas
  (el foco y el cursor van en tinta, nunca en azul).
  Sensaciones sin color: anillo vacío / medio / lleno en tinta (`.fd-g/y/r`).
  El detector de impeccable avisa "cream-palette" por el asfalto: es un valor
  elegido en el contrato de dirección, no se cambia.
- Tipografía Barlow Condensed (cifras, títulos) + Barlow (texto), alojadas en
  `fonts/` — nada de Google Fonts por CDN. Iconos: SVG propios en `ICO`, nunca
  emojis ni caracteres unicode.
- Los dibujos de ejercicios (`ILL` / `ILL_RULES`) se asignan por el nombre.
- Peso de ayuda (asistidas): `isInv(x)` lo deduce del nombre (assist, asistid,
  ajud, ayuda, gravitron, contrap…). En esos ejercicios bajar peso = mejora
  (azul) en `delta`, calendario y gráfica; la flecha sigue la cifra real.
  Nada se guarda en `state`: si se renombra, se recalcula.
- Móvil primero: targets grandes, `max-width:560px`, `inputmode="decimal"`.
- Los inputs **no** re-renderizan la pantalla al escribir (se perdería el
  foco): actualizan el estado y refrescan solo su propia clase.
- Guardado con debounce de 600 ms y un flag de escritura en curso; nunca
  escribir en cada pulsación.

## Rutina de origen

5 días: Dilluns Push (4 ej.) · Dimarts Pull (5) · Dimecres Mobilitat (4) ·
Dijous Torso (5) · Divendres Cames (6). Está cargada como plantilla inicial
(`TPL`) y es editable desde la app — `TPL` solo se aplica la primera vez, con
la base de datos vacía.

## Ideas pendientes

- ~~Gráfica de evolución de peso por ejercicio~~ (hecha, en "Històric")
- ~~Calendario de progreso~~ (hecho: segmento de calendario en la barra de
  días → `renderCal()`; dentro, el segmento pasa a ser una casita `goHome()`).
  Agrupa sesiones por fecha con `sessionsByDate()` (usa `_d` o lunes + día).
- ~~Frase motivacional diaria~~ (hecha: `QUOTES`, `maybeMotiv()`; se muestra
  una vez al día, recordado en `localStorage` clave `ent_motiv`, no en `state`).
  Solo frases con atribución conocida; refranes sin autor.
- ~~Guía de ayuda~~ (hecha: `GUIDE`, `openGuide()`; sale la primera vez en
  cada dispositivo, clave `localStorage` `ent_guia`; botón ? la reabre. Si se
  cambia la interfaz, revisar que los selectores de `GUIDE` sigan existiendo).
- Desde dic. 2026: el primer registro de un día en la semana ACTUAL fija
  `_d` = hoy automáticamente (para que el calendario sea fiel). Semanas
  pasadas siguen con la fecha por defecto.
- Marcar un día como "descanso" sin tener que borrarlo
- Duplicar un día entero para crear variantes

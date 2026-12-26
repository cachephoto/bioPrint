# bioPrint — instrucciones para agentes

bioPrint es la interfaz de una bioimpresora 3D **ficticia**: un prop que se filma
en pantalla para la película *Valle Inquietante*. No es un producto. Importa, en
este orden:

1. **Que se vea bien en cámara** (legible, con brillo, texto siempre en movimiento).
2. **Que no falle en el set**: cero errores en consola, que cada tecla haga lo
   mismo siempre y que cada toma se pueda repetir.
3. **Variantes rápidas**: el director pide cambios en plena jornada.

El director escribe en español. Responde en español.

## Reglas que no se rompen

- **No agregues nombres de personajes** en código, textos de la interfaz,
  comentarios, commits ni archivos. Hay un nombre prohibido en particular; el
  director te lo dirá si hace falta. Antes de entregar, busca en `src/`,
  `index.html`, `SHORTCUTS.html` y `public/configs/` que no haya aparecido.
- **Cada versión va en un solo idioma.** En las versiones en español no puede
  quedar texto de interfaz en inglés, ni al revés. Todo texto visible pasa por
  `T('español', 'english')`. Sólo se quedan igual los comandos de terminal
  (`print --subject …`) y los nombres en latín.
- **Todo se construye en código.** Cada página es una función `build…` registrada
  en `PAGE_BUILDERS`; no dependas de diseños guardados a mano.
- **No borres trabajo existente** (páginas, modelos, variantes) sin que te lo pidan.
- Trabaja en la rama **`CACHE`** (no `main`). El remoto es `origin`
  (cachephoto/bioPrint). El remoto `hermano` es el repo original: no le hagas push.

## Arrancar

```bash
npm install
npm run dev          # Vite en http://localhost:5173
npx vite build       # compilación de producción (usa esto; `npm run build` corre tsc antes y no es necesario)
```

El puerto importa: los ajustes y el perfil viven en `localStorage`, que depende
del puerto. Usa siempre 5173.

## Estructura

- `src/main.js` (~24 000 líneas) es casi toda la app: Three.js r175 dibuja una
  rejilla de paneles en un canvas.
- `src/bioSlots.js`: perfiles y espacios guardados. `src/bioFont.js`: fuentes
  bitmap (ruta relativa `./fonts/bitmap/`).
- `public/models/*.obj`: modelos 3D (maniquí, perro, corazón, hueso…).
  `public/img/`, `public/video/`, `public/fonts/`.
- Las rutas a recursos son **relativas** (`./img/…`, `./models/…`), nunca
  `./public/…` ni absolutas: la app se publica en una subcarpeta.
- `SHORTCUTS.html`: guía de teclas y páginas para el set. **Actualízala** cada vez
  que cambies una tecla o una página.

## Versiones (perfiles)

Cuatro perfiles, guardados en `localStorage['bioPrint_profile']` y
`localStorage['bioPrint_lang']`:

| Perfil | Qué es | Rejilla |
|---|---|---|
| `v1` / `v1en` | **ZENG**, azul, tipografía arcade (ES / EN) | 24 filas |
| `v2` / `v2en` | **BIOPRINT 2.0**, verde, tipografía de terminal (ES / EN) | 50 filas |

Una página se maqueta con `makeMk(gp)` → `mk(x0, x1, y0, y1)` en coordenadas de
diseño (ZENG: 43 de ancho; 2.0: 89 de ancho, y = 0 abajo); `makeMk` lo escala a la
rejilla real.

## Páginas

`PAGE_NAMES` (nombre ES/EN) y `PAGE_BUILDERS` (constructor), por perfil.
`irAPagina(n)` construye la página `n`.

- **ZENG**: 0 acceso · 1 imprimir · 2 hueso (barras de impresión y de material
  orgánico, 100 % → 99.6 %) · 4 catálogo · 5 bienvenida · 6 términos · 7 apps ·
  8 denegado · 9 ajustes.
- **2.0**: 1 arranque · 2 especímenes · 3 archivos · 4 catálogo · 5 redes ·
  6 compras · 7 suscripciones · 8 análisis · 9 perfil · 10 generando · 11 render ·
  12 impresión de la mujer · 13 corazón · 14 tanque · 15 sangre.

Teclas: números `0`–`9`; páginas altas con **Q**=10, **W**=11, **E**=12, **Y**=13,
**O**=14, **D**=15; **H** = home (elegir versión, idioma y página); **C** = panel de
ajustes (brillo, glow, tamaño de letra; se guardan por perfil en
`localStorage['bioPrint_ajustes__<perfil>']`). La app también se maneja tocando la
pantalla.

### Página 12 (impresión), la más delicada

Pop-up **SEND TO PRINT? Y / N** → **ARE YOU SURE? Y / N** (en español ¿ENVIAR A
IMPRESIÓN? / ¿ESTÁ SEGURO? S / N). El botón elegido parpadea hasta ENTER; las
flechas mueven la selección. Luego imprime: barra de impresión y barra de material
orgánico, alerta NEAR EMPTY por debajo del 15 %. **I** = paso intermedio (23 %),
**R** = salto a 98 % (los últimos 2 % tardan 10 s). Final: 140.00 kg en verde 4 s →
glitch → rojo fijo con PRINT COMPLETE y biométricos → 6 s después el peso salta de
golpe a 140.21 kg. El rojo **no** toca el brillo ni el glow que haya puesto el
usuario. Constantes al inicio de esa sección (`PRINT_…`).

## Cómo escribir una página

- Textos vivos: `makeLiveTerminal(panel, { scene, fontSize, align, vAlign, fps, font })`
  con una escena en `V2_SCENES` (función `t => string`). En cada página con texto
  debe haber algo escribiéndose o avanzando.
- Texto fijo: `window.setTextOnPanel(panel, texto, fontSize, align, { font, vAlign })`.
  Fuentes: `'terminal'` (2.0), `'arcade'` (ZENG).
- Barras: `hacerBarra(panel, segmentos)` y luego `panel.dibujarBarra(pct, t)`.
- Modelos: `loadModelToPanel(panel, './models/x.obj', gp.cellSize)` +
  `fitModelInsidePanel(panel)`.
- Empieza con `await prepararPagina()` y termina con `rematarPagina()`.
- Registra la página en `PAGE_NAMES` y `PAGE_BUILDERS`, y la tecla si lleva una.

## Verificar antes de entregar

- `node --check src/main.js` y `npx vite build` sin errores.
- Abre la página en el navegador y comprueba **cero errores en consola** en los
  cuatro perfiles si tocaste algo compartido.
- Con el servidor de desarrollo, `await window.snapshotToFile('nombre')` guarda una
  captura del canvas en `public/shots/nombre.png` (carpeta ignorada por git; bórralas
  al terminar).
- Para tiempos (página 12), `window.v2PrintEstado()` devuelve porcentaje, fase,
  peso y estado del pop-up.

## Commits

Mensajes en español, explicando qué cambia en pantalla y por qué. Haz push a
`origin CACHE` sólo cuando el director lo pida.

## Publicación (sólo desde la Mac del director)

La app se publica en una dirección secreta de cachepost.com desde **otro repo**
(`~/Developer/cachepost`): `./scripts/bioprint-sync.sh` compila esta app y la copia;
luego se compila y se sube ese sitio con su propia receta (ver su `CLAUDE.md`).
Requiere la sesión de Cloudflare del director: desde la nube no se puede publicar.
No publiques sin que te lo pidan.

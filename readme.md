# ScummVM WebAssembly — Setup completo

## Prerequisitos

```bash
sudo apt install -y git python3 cmake ninja-build pkg-config \
  libsdl2-dev libfreetype6-dev libpng-dev zlib1g-dev \
  libjpeg-dev libmad0-dev libvorbis-dev libfaad-dev \
  libmpeg2-4-dev curl nodejs zip \
  scummvm scummvm-tools
```

---

## 1. Compilar el engine WASM

### Clonar el repo de Kuendig

```bash
git clone --recurse-submodules https://github.com/chkuendig/scummvm-demo.git
cd scummvm-demo/scummvm

# Actualizar al latest
git fetch origin && git checkout master && git pull
```

### Añadir soporte FLAC al build.sh

Editar `dists/emscripten/build.sh` en tres sitios:

**1. Variables iniciales** (junto a `_libmpeg2=false`):
```bash
_libflac=false
```

**2. Parsing de opciones** (después del bloque `--enable-mpeg2`):
```bash
  --enable-flac)
    _libflac=true
    CONFIGURE_ARGS+=" --enable-flac"
    ;;
```

**3. Bloque de compilación** (después del bloque de libmpeg2):
```bash
if [ "$_libflac" = true ]; then
  if [[ ! -f "$LIBS_FOLDER/build/lib/libFLAC.a" ]]; then
    echo "building flac-1.4.3"
    cd "$LIBS_FOLDER"
    wget -nc "https://downloads.xiph.org/releases/flac/flac-1.4.3.tar.xz"
    tar -xf flac-1.4.3.tar.xz
    cd "$LIBS_FOLDER/flac-1.4.3/"
    CFLAGS="-Oz" emconfigure ./configure \
      --host=wasm32-unknown-none \
      --prefix="$LIBS_FOLDER/build/" \
      --disable-oggtest --disable-ogg \
      --disable-examples --disable-programs --disable-docs
    emmake make -j 5
    emmake make install
  fi
  LIBS_FLAGS="${LIBS_FLAGS} --with-flac-prefix=$LIBS_FOLDER/build"
fi
```

### Compilar (tarda ~1-2h en N100)

```bash
screen -S scummvm-build
bash dists/emscripten/build.sh build --verbose \
  --enable-mad --enable-faad --enable-mpeg2 --enable-flac

# Si falla el paso dist por falta de zip:
sudo apt install zip -y
bash dists/emscripten/build.sh dist --verbose
```

---

## 2. Preparar el engine

```bash
mkdir -p ~/scummvm-arcade/engine/data

# Copiar ficheros compilados
cp build-emscripten/scummvm.js ~/scummvm-arcade/engine/
cp build-emscripten/scummvm.wasm ~/scummvm-arcade/engine/
cp -r build-emscripten/data/* ~/scummvm-arcade/engine/data/

# Arreglar estructura anidada si existe
mv ~/scummvm-arcade/engine/data/data/* ~/scummvm-arcade/engine/data/ 2>/dev/null
rmdir ~/scummvm-arcade/engine/data/data/ 2>/dev/null

# Generar fonts.dat
python3 devtools/make-fonts-archive.py gui/themes/fonts/ gui/themes/fonts.dat

# Añadir fuentes a los temas (necesario para que el GUI funcione)
cp helvB12.bdf /tmp/helvb12.bdf
zip -j ~/scummvm-arcade/engine/data/scummremastered.zip \
    /tmp/helvb12.bdf \
    gui/themes/fonts/LiberationSans-Bold.ttf \
    gui/themes/fonts.dat
zip -j ~/scummvm-arcade/engine/data/scummclassic.zip /tmp/helvb12.bdf
```

---

## 3. Descargar el launcher

```bash
wget -O ~/scummvm-arcade/launcher.js \
    https://raw.githubusercontent.com/RawSmokeTerribilus/UNIT3D_NO_BS/main/public/js/scummvm-launcher.js
```

### Vaciar PLUGINS en launcher.js

Los engines van compilados dentro del WASM, no como `.so` externos. Editar `launcher.js` y dejar:

```javascript
var PLUGINS = [
    // engines compilados en el wasm - no necesario
];
```

---

## 4. Preparar los juegos

Los juegos deben estar **descomprimidos** (no en ZIP) en:

```
/mnt/games/roms/scummvm/<Nombre del juego>/
```

### Detectar juegos con ScummVM nativo

```bash
# detect_games.py
import subprocess, os, json

GAMES_DIR = "/mnt/games/roms/scummvm"
results = {}

for game_dir in sorted(os.listdir(GAMES_DIR)):
    full_path = os.path.join(GAMES_DIR, game_dir)
    if not os.path.isdir(full_path):
        continue
    try:
        out = subprocess.check_output(
            ["scummvm", "--detect", f"--path={full_path}"],
            stderr=subprocess.DEVNULL, timeout=10
        ).decode("utf-8")
        for line in out.splitlines():
            line = line.strip()
            if not line or line.startswith("-") or line.startswith("User"):
                continue
            parts = line.split(None, 1)
            if len(parts) >= 1 and ":" in parts[0]:
                engine, scumm_id = parts[0].split(":", 1)
                description = parts[1].strip() if len(parts) > 1 else ""
                results[game_dir] = {
                    "gameId": game_dir,
                    "scummId": scumm_id,
                    "engineId": engine,
                    "description": description,
                    "fullId": parts[0]
                }
                break
        else:
            results[game_dir] = None
    except:
        results[game_dir] = None

with open("games_map.json", "w") as f:
    json.dump(results, f, indent=2, ensure_ascii=False)
```

### Limpiar detecciones erróneas

```bash
python3 -c "
import json
with open('games_map.json') as f:
    data = json.load(f)
for k, v in data.items():
    if v and ('/' in v['scummId'] or '.' in v['scummId']):
        data[k] = None
with open('games_map.json', 'w') as f:
    json.dump(data, f, indent=2)
print('Limpiado')
"
```

### Generar HTMLs por juego

```bash
# generate_htmls.py
import json, os

GAMES_DIR = "/mnt/games/roms/scummvm"
OUTPUT_DIR = "/home/pi/scummvm-arcade/games"
os.makedirs(OUTPUT_DIR, exist_ok=True)

TEMPLATE = """<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>{description}</title>
<style>
body {{ margin: 0; background: #000; }}
canvas#canvas {{ position: absolute; top: 0; left: 0; width: 100%; height: 100%; }}
#gaming-loading {{ position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%); color: #fff; font-family: sans-serif; text-align: center; }}
#gaming-play-overlay {{ position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); display: flex; align-items: center; justify-content: center; }}
#gaming-play-btn {{ font-size: 2em; padding: 20px 40px; cursor: pointer; background: #821d06; color: #fff; border: none; border-radius: 8px; }}
</style>
</head>
<body>
<canvas id="canvas" oncontextmenu="event.preventDefault()" tabindex="-1"></canvas>
<div id="gaming-loading" style="display:none">
  <div id="gaming-loading-text">Cargando...</div>
  <div id="gaming-status-text"></div>
  <div id="gaming-save-status"></div>
</div>
<div id="gaming-play-overlay">
  <button id="gaming-play-btn">▶ Jugar</button>
</div>
<div id="gaming-debug-panel" style="display:none">
  <pre id="debug-log" style="color:#0f0;background:#000;font-size:10px;height:200px;overflow:auto"></pre>
  <span id="debug-status-badge"></span>
  <button id="debug-clear-btn">Clear</button>
</div>
<button id="gaming-fullscreen-btn" disabled title="Pantalla completa">⛶</button>
<button id="gaming-reset-btn">Reset</button>
<div id="download-modal" style="display:none">
  <div id="download-modal-title"><h3></h3></div>
  <div id="download-modal-content">
    <div id="download-modal-progress"><div id="download-modal-progress-fill"></div></div>
    <p id="download-modal-progress-text"></p>
    <p id="download-modal-speed-text"></p>
  </div>
</div>
<textarea id="output" style="display:none"></textarea>
<script id="gaming-config" type="application/json">
{config_json}
</script>
<script src="/launcher.js"></script>
</body>
</html>"""

with open("games_map.json") as f:
    games_map = json.load(f)

generated = skipped = 0

for game_dir, info in games_map.items():
    if not info:
        skipped += 1
        continue
    game_path = os.path.join(GAMES_DIR, game_dir)
    files = [f for f in os.listdir(game_path) if os.path.isfile(os.path.join(game_path, f))]
    scumm_ini = (
        f"[scummvm]\nsave_slot=-1\n\n"
        f"[{info['scummId']}]\n"
        f"description={info['description']}\n"
        f"gameid={info['scummId']}\n"
        f"path=/games/{game_dir}\n"
        f"savepath=/saves\n"
        f"speech_mode=3\n"
        f"subtitles=true\n"
    )
    config = {
        "gameId": game_dir,
        "scummId": info["scummId"],
        "engineId": info["engineId"],
        "engineVersion": "",
        "files": files,
        "syncUrl": "",
        "saves": [],
        "csrfToken": "",
        "scummIni": scumm_ini
    }
    html_filename = game_dir.replace("/", "_") + ".html"
    html = TEMPLATE.format(
        description=info["description"],
        config_json=json.dumps(config, indent=2, ensure_ascii=False)
    )
    with open(os.path.join(OUTPUT_DIR, html_filename), "w") as f:
        f.write(html)
    generated += 1

print(f"Generados: {generated}, Saltados: {skipped}")
```

---

## 5. Docker nginx

### docker-compose.yml

```yaml
services:
  scummvm-arcade:
    image: nginx:alpine
    container_name: scummvm-arcade
    restart: unless-stopped
    volumes:
      - ./scummvm-arcade/engine:/usr/share/nginx/html/engine
      - ./scummvm-arcade/scummvm.html:/usr/share/nginx/html/index.html
      - ./scummvm-arcade/nginx.conf:/etc/nginx/conf.d/default.conf
      - ./scummvm-arcade/launcher.js:/usr/share/nginx/html/launcher.js
      - ./scummvm-arcade/games:/usr/share/nginx/html/games_html
      - /mnt/games/roms/scummvm:/usr/share/nginx/html/games
    ports:
      - 18085:80
```

### nginx.conf

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    autoindex on;

    location /data/ {
        alias /usr/share/nginx/html/engine/data/;
        add_header Cross-Origin-Opener-Policy same-origin;
        add_header Cross-Origin-Embedder-Policy require-corp;
    }

    location / {
        add_header Cross-Origin-Opener-Policy same-origin;
        add_header Cross-Origin-Embedder-Policy require-corp;
    }

    types {
        application/wasm wasm;
        application/javascript js;
        text/html html;
    }
}
```

---

## 6. Acceso

Cada juego accesible en:

```
http://localhost:18085/games_html/<Nombre del juego>.html
```

Añadir `?debug` a la URL para activar el panel de debug del launcher.

---

## Notas

- Los juegos con audio comprimido en `.sof` (FLAC) requieren el WASM compilado con `--enable-flac`. Los que tienen `.sou` funcionan directamente.
- El tema `scummremastered` requiere `helvb12.bdf` y `LiberationSans-Bold.ttf` añadidos manualmente al zip.
- El engine WASM tiene todos los engines compilados dentro — no se necesitan `.so` externos.
- Para activar voces + subtítulos: `speech_mode=3` y `subtitles=true` en el `scummIni`.

# Canal Espacio

Material de un canal de documentales cortos sobre exploración espacial: guiones para leer en voz alta, notas de investigación y prompts de redacción.

La carpeta `vuza` es una copia local de [VUZA](https://github.com/AliRash3ed/VUZA-Free-AI-Video-Creator-and-Pinterest-Video-Scraper) (MIT, AliRash3ed). Sirve para armar video a partir de un guion. No es código de este canal. Su licencia y su explicación están en `vuza/LICENSE` y `vuza/README.md`.

## Cómo se usa

Los guiones están en `guiones/`. Cada texto trae la duración aproximada y la lista de fuentes. `investigacion/` guarda las notas de respaldo. `prompts/` fija cómo debe escribir el guionista y cómo debe investigar.

Para usar VUZA en este equipo:

```powershell
cd vuza
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

## Requisitos

- Los guiones se leen con cualquier editor de texto.
- VUZA pide Python 3.8 o superior y las dependencias de `vuza/requirements.txt`.

## Estructura

| Ruta | Para qué sirve |
| --- | --- |
| `guiones/` | Textos listos para narrar |
| `investigacion/` | Notas de respaldo de cada tema |
| `prompts/` | Instrucciones de redacción e investigación |
| `vuza/` | Herramienta de video de terceros |

No se suben el entorno virtual, las descargas ni los videos generados.

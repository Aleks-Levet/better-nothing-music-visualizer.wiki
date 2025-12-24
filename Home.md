# Welcome to the better-nothing-music-visualizer wiki!

***

# How to use `MusicViz.py`

## First time setup

Make sure you have **Python** and **ffmpeg** installed.

Then install the required Python packages:

```bash
pip install numpy scipy pydub
```
You can also install the dependencies with the `requirements.txt` file:
```bash
pip install -r requirements.txt
```

## Role of each file

```
Input/       → Drop your audio files here.
Output/      → Final .ogg compositions appear here.
Nglyph/      → Generated .nglyph files are saved here.
zones.config → Required configuration file.
```

---

## ⚙️ zones.config (not accurate pls remind me)

`zones.config` defines how frequencies map to phone LED zones and amplitude settings.

It can contain multiple phone models, like:

```json
{
  "amp": { "min": 0.5, "max": 2.0, "target": 3000 },
  "np1": {
    "phone_model": "PHONE1",
    "decay-alpha": 0.9,
    "zones": [[50, 120], [120, 300], [300, 600], [600, 1200]]
  },
  "np2a": {
    "phone_model": "PHONE2A",
    "decay-alpha": 0.88,
    "zones": [[60, 150], [150, 400], [400, 1000], [1000, 2000]]
  }
}
```

---

## ▶️ Usage

### Normal

```bash
python musicViz.py --np1
```

Processes all files in `Input/` using the `np1` config.

### Help

```bash
python musicViz.py
```

If no arguments are given, it shows available phone configs listed in 
`zones.config`.

### Update GlyphModder automatically

```bash
python musicViz.py --update
```

Downloads the latest **GlyphModder.py** from SebiAI’s GitHub repo if missing or outdated.

### Generate NGlyph only (no OGG and GlyphModder)

```bash
python musicViz.py --nglyph
```

Only produces `.nglyph` files inside `Nglyph/` and skips `GlyphModder.py`.

---

## The NGlyph Format

The output `.nglyph` file is a JSON file containing:

* `VERSION`: format version (currently `1`)
* `PHONE_MODEL`: which Nothing phone it’s for (`PHONE1`, `PHONE2A`, etc.)
* `AUTHOR`: the frame-by-frame light intensity data
* `CUSTOM1`: metadata for the dots in the *Glyph Composer* app.

Example:

```json
{
    "VERSION": 1,
    "PHONE_MODEL": "PHONE2A",
    "AUTHOR": [
        "0,0,0,0,4095,4095,0,",
        "0,0,0,4095,4095,4095,0,"
    ],
    "CUSTOM1": ["1-0", "150-1"]
}
```

For full format details, see [`10_The NGlyph File Format.md`](./10_The%20NGlyph%20File%20Format.md).

---

## Flags/arguments

| Flag                                           | Description                                              |
| ---------------------------------------------- | -------------------------------------------------------- |
| `--update`                                     | Force re-download of `GlyphModder.py` from SebiAI’s repo |
| `--nglyph`                                     | Only make `.nglyph` files (skip audio processing and `GlyphModder.py`)        |
| `--np1`, `--np1s`, `--np2`, `--np2a`, `--np3a` | Selects which glyph config to use                        |
| *(no args)*                                    | Shows a available glyph configs and a short description of what each do.               |

---

## 💡 Example Workflow

1. Place `mysong.mp3` inside `Input/`.
2. Run:

   ```bash
   python musicViz.py --np2a
   ```
3. Wait for the FFT and processing.
4. Your results:

   ```
   Output/mysong.ogg
   Nglyph/mysong.nglyph
   ```

## Troubleshooting

* **Missing zones.config** → Create or download it from the repo.
* **GlyphModder not found** → Use `--update` to fetch it.
* **No Input files** → Add your songs in `/Input` first.

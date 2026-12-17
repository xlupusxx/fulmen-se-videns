# fulmen se videns · a map of my writing

I built this project to analyze my own texts (their content, their form and when I wrote them) and
compare them with philosophers, playwrights and dark writers: which themes show up in what I write,
whom I resemble, and how that changes over time. My texts are in Spanish, so the analysis runs in
Spanish: authors who wrote in other languages are translated first (step 3).

> **How I made it.** I built it in collaboration with Claude (Anthropic), an AI assistant. The
> questions, the authors, the method decisions and the review of the results are mine; Claude wrote a
> good part of the code with me, and I have been reviewing and studying it to understand it in depth.

## Another project of mine: networks vs. the brain

The NeuroAI experiment that used to live in this repository (`redes_objetivos/`) now has its own
repo: [xlupusxx/neural-comparisons](https://github.com/xlupusxx/neural-comparisons). There I train 42 vision
networks (CNN, ResNet and ViT) with six different objectives and compare them with each other using CKA,
and with neurons from mouse and macaque visual cortex. Its full history is in that repo.

## Installation (once)

Requires a Mac with Apple Silicon (the LLM runs with MLX and the embeddings on the `mps` GPU).

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

My writings are not in the repository: step 1 reads them from my document (`DOCUMENTO` in
`src/config.py`). The letter greetings to strip go in `destinatarios.txt`, one per line, also outside
the repository. If I address one person in several ways, the variants are grouped with
`greeting = name` (e.g. `s. = sandra`).

## How to run it

```bash
for p in p1_cargar p2_explorar p3_espanol p4_temas p5_parecido p6_graficas p7_tiempo; do python src/$p.py || break; done
```

Run from the repository folder, with the environment active (`source .venv/bin/activate`), in order. If
`python` is not the environment's, use `.venv/bin/python`; if Gutenberg fails with
`CERTIFICATE_VERIFY_FAILED`, first export `SSL_CERT_FILE=/opt/homebrew/etc/ca-certificates/cert.pem`.

| Step | Script | What it does | Time |
|---|---|---|---|
| 1 | `src/p1_cargar.py` | Reads my RTF (converts it to text if it changed) → table of texts | seconds |
| 2 | `src/p2_explorar.py` | When I write and how long my texts are | seconds |
| 3 | `src/p3_espanol.py` | Downloads and splits the authors into fragments; translates with the LLM whatever isn't in Spanish | 1st time: ~20 min; then seconds |
| 4 | `src/p4_temas.py` | Cleans, computes the content and form vectors, and trains the unsupervised network that discovers my themes | 1st time: ~2 min |
| 5 | `src/p5_parecido.py` | Form + content → similarity between authors, overall and theme by theme, with confidence intervals | ~30 s |
| 6 | `src/p6_graficas.py` | Plots: themes per author, similarity (overall and per theme) and the network's map | seconds |
| 7 | `src/p7_tiempo.py` | My themes and my closest authors period by period, with intervals | ~15 s |

Everything expensive (downloads, translations, embeddings) is stored in `data/cache/` and never repeated.
If you change the catalog or the way fragments are cut, step 3 translates again whatever isn't cached
(about 10 s per fragment).

## The themes: an unsupervised neural network

I don't define the themes. A self-organizing map (Kohonen network, `src/red.py`) is trained only on my
texts and arranges them on a grid where similar texts end up close together. The regions of the map are
the themes: the network chooses how many there are (the best silhouette within `TEMAS_RANGO`) and each one
is named after its most distinctive words. The authors don't train the network: they are placed on my map
afterwards (`figs/mapa_red.png`), with their own signature removed; on the map, each author appears at the
neuron where most of their fragments land.

## How to read the similarity

- It ranges from −1 to 1 and is relative to the group of authors: 0 = like the average, negative = more
  different than the average.
- Every similarity to me comes with a 95% interval (bootstrap, `data/parecido_contigo_ic.csv`). If it
  crosses 0, it can't be told apart from chance: in `figs/parecido_contigo_por_tema.png` those are grey.
- Over time (step 7) months are grouped into periods of at least `MIN_TEXTOS_PERIODO` texts, because almost
  all my texts are from 2025–2026. The date is that of the entry in my document.
- The 25% of texts most tied between two themes (`FRACCION_DOBLE`) count in both.

## Where to change things

- `src/config.py` — weight of form (`PESO_FORMA`), minimum texts per theme (`MIN_TEXTOS_TEMA`), range of themes (`TEMAS_RANGO`), authors with their signature removed (`CENTRAR_AUTORES`), theme ties (`FRACCION_DOBLE`), resamples (`BOOTSTRAP`), excluded types, models, fragment size and number
- `src/catalogo.py` — which authors are included and from which books (each book can have its own language)

## Support modules

- `src/limpieza.py` — strips form (line breaks, stage directions, character names in plays) and old spelling; detects language
- `src/rasgos_forma.py` — form features (stylometry) that survive translation
- `src/red.py` — the unsupervised neural network (Kohonen map), its regions and their names
- `src/utiles.py` — downloads, fragments, cached models, length correction, plot style

## Outputs

- `data/textos.parquet` — one row per text (mine and the authors') with theme and extra data
- `data/temas.json`, `data/red.npz` — the themes and the trained network
- `data/similitud*.csv`, `data/temas_por_autor.csv`, `data/parecido_contigo_ic.csv`
- `figs/` — plots (`.png`) and interactive versions (`.html`: hover to see each number)

Not committed to git: `data/` (my texts and the cache), `destinatarios.txt`, `.venv/` and the `_viejo/` folders.

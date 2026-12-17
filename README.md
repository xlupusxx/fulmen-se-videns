# fulmen se videns · mapa de mis escritos

Hice este proyecto para analizar mis propios textos (su contenido, su forma y el momento en que los
escribí) y compararlos con filósofos, dramaturgos y escritores oscuros: qué temas aparecen en lo que
escribo, a quién me parezco y cómo cambia eso con el tiempo.

> **Sobre cómo lo hice.** Lo construí en colaboración con Claude (Anthropic), un asistente de IA. Las
> preguntas, los autores, las decisiones de método y la revisión de los resultados son míos; Claude
> escribió buena parte del código conmigo, y lo he ido revisando y estudiando para entenderlo a fondo.

## Otro proyecto mío: redes frente al cerebro

El experimento de NeuroAI que antes vivía en este repositorio (`redes_objetivos/`) ahora tiene su propio
repo: [xlupusxx/redes-objetivos](https://github.com/xlupusxx/redes-objetivos). Ahí entreno 42 redes de visión
(CNN, ResNet y ViT) con seis objetivos distintos y las comparo entre sí con CKA y con neuronas de la
corteza visual de ratón y de mono. Su historial completo está en ese repo.

## Instalación (una vez)

Requiere un Mac con Apple Silicon (el LLM corre con MLX y los embeddings en la GPU `mps`).

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

Mis escritos no están en el repositorio: el paso 1 los lee de mi documento (`DOCUMENTO` en
`src/config.py`). Los encabezados de carta que se quitan van en `destinatarios.txt`, uno por línea,
también fuera del repositorio. Si a una persona la encabezo de varias formas, junta las variantes con
`encabezado = nombre` (p. ej. `s. = sandra`).

## Cómo correrlo

```bash
for p in p1_cargar p2_explorar p3_espanol p4_temas p5_parecido p6_graficas p7_tiempo; do python src/$p.py || break; done
```

Desde la carpeta del repositorio, con el entorno activo (`source .venv/bin/activate`), en orden. Si `python`
no es el del entorno, usa `.venv/bin/python`; si Gutenberg falla con `CERTIFICATE_VERIFY_FAILED`, exporta antes
`SSL_CERT_FILE=/opt/homebrew/etc/ca-certificates/cert.pem`.

| Paso | Script | Qué hace | Tarda |
|---|---|---|---|
| 1 | `src/p1_cargar.py` | Lee mi RTF (lo convierte a texto si cambió) → tabla de textos | segundos |
| 2 | `src/p2_explorar.py` | Cuándo escribo y qué tan largos son mis textos | segundos |
| 3 | `src/p3_espanol.py` | Descarga y fragmenta a los autores; traduce con el LLM lo que no está en español | 1ª vez: ~20 min; luego segundos |
| 4 | `src/p4_temas.py` | Limpia, calcula los vectores de contenido y forma, y entrena la red no supervisada que descubre mis temas | 1ª vez: ~2 min |
| 5 | `src/p5_parecido.py` | Forma + contenido → parecido entre autores, en general y tema por tema, con intervalo de confianza | ~30 s |
| 6 | `src/p6_graficas.py` | Gráficas: temas por autor, parecido (general y por tema) y el mapa de la red | segundos |
| 7 | `src/p7_tiempo.py` | Mis temas y mis autores más cercanos periodo por periodo, con intervalos | ~15 s |

Todo lo caro (descargas, traducciones, embeddings) se guarda en `data/cache/` y no se repite.
Si cambias el catálogo o la forma de fragmentar, el paso 3 traduce de nuevo lo que no tenga en caché
(unos 10 s por fragmento).

## Los temas: una red neuronal no supervisada

Yo no defino los temas. Un mapa autoorganizado (red de Kohonen, `src/red.py`) se entrena solo con
mis textos y los acomoda en una rejilla donde lo parecido queda junto. Las regiones del mapa son los
temas: la red elige cuántas hay (la mejor silueta dentro de `TEMAS_RANGO`) y cada una se nombra con
sus palabras más distintivas. Los autores no entrenan la red: se ubican después en mi mapa
(`figs/mapa_red.png`), sin su huella; en el mapa, cada autor aparece en la neurona donde caen más de
sus fragmentos.

## Cómo leer el parecido

- Va de −1 a 1 y es relativo al grupo de autores: 0 = como el promedio, negativo = más distinto que el promedio.
- Cada parecido conmigo trae un intervalo del 95% (bootstrap, `data/parecido_contigo_ic.csv`). Si cruza el 0,
  no se distingue del azar: en `figs/parecido_contigo_por_tema.png` esos salen en gris.
- En el tiempo (paso 7) los meses se juntan en periodos de al menos `MIN_TEXTOS_PERIODO` textos, porque
  casi todos mis textos son de 2025–2026. La fecha es la de la entrada en mi documento.
- El 25% de textos más empatados entre dos temas (`FRACCION_DOBLE`) cuenta en los dos.

## Dónde cambiar cosas

- `src/config.py` — peso de la forma (`PESO_FORMA`), mínimo de textos por tema (`MIN_TEXTOS_TEMA`), rango de temas (`TEMAS_RANGO`), autores sin su huella (`CENTRAR_AUTORES`), empate de temas (`FRACCION_DOBLE`), remuestreos (`BOOTSTRAP`), tipos excluidos, modelos, tamaño y número de fragmentos
- `src/catalogo.py` — qué autores entran y de qué libros (cada libro puede tener su propio idioma)

## Módulos de apoyo

- `src/limpieza.py` — quitar forma (saltos, acotaciones, nombres de personaje en teatro) y ortografía antigua; detectar idioma
- `src/rasgos_forma.py` — rasgos de forma (estilometría) que sobreviven a la traducción
- `src/red.py` — la red neuronal no supervisada (mapa de Kohonen), sus regiones y sus nombres
- `src/utiles.py` — descargas, fragmentos, modelos con caché, corrección de longitud, estilo de gráficas

## Salidas

- `data/textos.parquet` — una fila por texto (tuyos y de autores) con tema y datos extra
- `data/temas.json`, `data/red.npz` — los temas y la red entrenada
- `data/similitud*.csv`, `data/temas_por_autor.csv`, `data/parecido_contigo_ic.csv`
- `figs/` — gráficas (`.png`) y versiones interactivas (`.html`: pasa el cursor para ver cada número)

No se suben a git: `data/` (mis textos y la caché), `destinatarios.txt`, `.venv/` y las carpetas `_viejo/`.

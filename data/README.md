## Datos

Los sprites no están en el repositorio (son propiedad de Nintendo / Game Freak / The Pokémon Company y pesan varios MB).

## Origen

- Fuente: veekun, https://veekun.com/dex/downloads (sección de sprites).
- Fecha de descarga: 7 de diciembre de 2026.
- Paquetes descargados: generation-1.tar.gz … generation-5.tar.gz. 


## Cómo prepararlos

- Descargar generation-1.tar.gz … generation-5.tar.gz desde la URL anterior.
- Guardarlo en data/raw/.
- Descomprimirlo dentro de data/raw/. Todo queda bajo data/raw/generation-<n>/pokemon/main-sprites/.
- Generar data/processed/ con el script de preprocesado (pendiente: nombre del script y comando).

### Estructura del paquete de la generación 5

pokemon/main-sprites/black-white/
├── <n>.png            frontal normal (754 archivos, incluye formas con sufijo y algunos especiales)
├── shiny/             frontal shiny (753)
├── female/            variantes de hembra (93)
├── shiny/female/      (93)
└── back/              espaldas, con sus propias subcarpetas shiny/ y female/ (no se usan)

- Nombres: número de la Pokédex (494.png). Las formas alternativas llevan sufijo (555-zen.png, 585-autumn.png, 641-therian.png).
- Formato: PNG de 96×96, un solo fotograma, casi todos en modo paleta (P) con color transparente; unos pocos en RGBA. El sprite ocupa solo una parte del lienzo (caja de entre ~20×17 y 96×91 píxeles).
- Archivos que hay que excluir: 0.png, egg.png, egg-manaphy.png, substitute.png.

Qué usamos
(Rellenar con las decisiones de docs/decisiones.md.)

- Pokémon incluidos: …
- Formas alternativas, hembras y shinies: …
- Tratamiento de la transparencia y del fondo: …
- Resolución de trabajo y método de reescalado: …
- Particiones

La lista de qué Pokémon va a entrenamiento y cuál a reserva está en splits/ (sí está en git). El normal, el shiny y las formas de un mismo Pokémon van siempre a la misma partición.
# DDPM_from_zero

## Estructura del repositorio

```
DDPM_from_zero/
├── README.md
├── requirements.txt    entorno del proyecto (venv/ en la raíz, ignorado por git)
├── docs/               decisiones.md (registro de decisiones para la memoria)
├── memoria/            memoria en Quarto (.qmd, _quarto.yml, _environment, referencias.bib, _freeze/)
│   └── requirements.txt    entorno solo para renderizar (memoria/venv/, ignorado)
├── .gitignore
├── configs/            un archivo por experimento (base, cosine, ...)
├── data/               ← ignorada por git
│   ├── raw/            sprites tal cual se descargan
│   └── processed/      sprites ya preprocesados
├── splits/             qué Pokémon va a train y cuál a reserva (SÍ va a git)
├── src/ddpm/
│   ├── data.py         Dataset, preprocesado, partición por Pokémon
│   ├── schedule.py     β, α, ᾱ
│   ├── diffusion.py    proceso directo, pérdida, bucle de muestreo
│   ├── model.py        U-Net + embedding temporal
│   ├── ema.py          copia suavizada (EMA) de los pesos, para muestrear y evaluar
│   └── utils.py        semillas, rejillas, GIF
├── scripts/            train, sample, evaluate (leen un config y se lanzan)
├── notebooks/          01_eda, 02_proceso_directo, 03_overfit_batch, colab_train
├── third_party/        código ajeno (p. ej. FID/KID), con la fuente citada
├── results/            solo las figuras ligeras que van al README
└── checkpoints/        ← ignorada por git
```

## Entornos

Dos entornos virtuales (Python 3.14), los dos ignorados por git:

| entorno         | para qué                                  | dependencias                |
|-----------------|-------------------------------------------|-----------------------------|
| `venv/`         | código, notebooks, entrenar/muestrear     | `requirements.txt`          |
| `memoria/venv/` | solo renderizar la memoria con Quarto     | `memoria/requirements.txt`  |

Crear el del proyecto (desde la raíz, en PowerShell):

```powershell
py -3.14 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Sin GPU NVIDIA, `pip` instala torch solo-CPU: vale para depurar y para el overfit de un batch; el entrenamiento largo va en Colab.

Crear el de la memoria y registrar su kernel de Jupyter (`ddpm-memoria`, el que pide `memoria.qmd`):

```powershell
py -3.14 -m venv memoria\venv
memoria\venv\Scripts\python.exe -m pip install -r memoria\requirements.txt
memoria\venv\Scripts\python.exe -m ipykernel install --user --name ddpm-memoria --display-name "Python (DDPM memoria)"
```

## Memoria (Quarto)

```powershell
cd memoria
quarto render memoria.qmd      # genera memoria.pdf (ignorado por git)
quarto preview memoria.qmd     # vista previa que se recarga al guardar
```

- Renderizar **siempre desde `memoria/`**: `memoria/_environment` fija `QUARTO_PYTHON=venv/Scripts/python.exe`, una ruta relativa a esa carpeta. Así no hace falta activar ningún venv.
- `freeze: auto`: los resultados de los bloques de código se guardan en `_freeze/` (sí va a git) y solo se recalculan si cambia el bloque.
- La memoria no entrena ni muestrea: lee lo que dejan los scripts en `results/`.

## Convención de commits

Formato (basado en [Conventional Commits](https://www.conventionalcommits.org/es/)):

```
<tipo>(<ámbito>): <resumen en imperativo, minúscula, sin punto final>

<cuerpo opcional: el porqué del cambio, no el cómo>
```

**Tipos**

| tipo       | cuándo                                                        |
|------------|---------------------------------------------------------------|
| `feat`     | funcionalidad nueva (un módulo, un script, una opción)        |
| `fix`      | corrección de un error                                        |
| `exp`      | experimento: config nuevo, resultados, figuras de `results/`  |
| `docs`     | README, `docs/decisiones.md`, memoria                         |
| `refactor` | reorganizar código sin cambiar lo que hace                    |
| `chore`    | mantenimiento: `.gitignore`, requirements, estructura         |

**Ámbitos** (opcionales): `data`, `schedule`, `diffusion`, `model`, `ema`, `train`, `sample`, `eval`, `eda`, `memoria`.

**Ejemplos**

```
chore: esqueleto del repositorio y .gitignore
feat(data): dataset de sprites frontales 494-649 con fondo blanco
fix(schedule): ᾱ calculado con producto acumulado y no con suma
exp(cosine): entrenamiento con schedule coseno, 50k pasos
docs(decisiones): justificar exclusión de formas alternativas
```

**Reglas**

- Un commit = un cambio con sentido propio. Si el resumen necesita "y", probablemente son dos commits.
- Resumen de 50-70 caracteres como mucho.
- Si un commit cierra una decisión de diseño, anótala también en `docs/decisiones.md`.

## Flujo de ramas

`main` está protegida: solo se cambia mediante pull request.

1. Una rama por tarea, nombrada con el tipo del commit: `feat/dataset`, `exp/cosine`, `docs/eda`…
2. Commits en la rama siguiendo la convención de arriba.
3. `git push -u origin <rama>` y abrir un PR contra `main`.
4. Hacer merge con **Create a merge commit** (así el `main` local avanza sin divergir). GitHub borra la rama remota solo ("Automatically delete head branches" activado).
5. En local:
   - `git switch main` y `git pull`
   - `git branch -d <rama>` → borra la rama local
   - `git fetch --prune` → borra la referencia `origin/<rama>`, que ya no existe en GitHub

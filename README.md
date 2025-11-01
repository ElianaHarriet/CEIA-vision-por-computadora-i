# CEIA - Visión por Computadora I

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Repositorio inicial para el curso/actividad de Visión por Computadora I (CEIA).

## Contenido

Este repositorio incluye materiales y ejercicios del curso de Visión por Computadora I.

### Submódulos

Este repositorio incluye el siguiente submódulo:

- [`vision_computadora_I`](vision_computadora_I) — origen: https://github.com/FIUBA-Posgrado-Inteligencia-Artificial/vision_computadora_I.git

## Licencia

Este proyecto está licenciado bajo Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.

[![CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Para más detalles, consulta el archivo [LICENSE](LICENSE).

## Entorno y dependencias (uv)

Este repo usa uv para gestionar las dependencias a nivel de proyecto usando `pyproject.toml`.

Requisitos previos:
- Python 3.10 o superior
- uv instalado (ver https://docs.astral.sh/uv/)

Pasos típicos:
- Instalar dependencias principales:
	```bash
	uv sync
	```
- Instalar también las herramientas de desarrollo (Jupyter):
	```bash
	uv sync --extra dev
	```
- Ejecutar un notebook (desde la raíz del repo):
	```bash
	uv run jupyter notebook
	```
- Agregar nuevas dependencias (ejemplo):
	```bash
	uv add scikit-image
	```

Nota: uv creará un entorno virtual dentro del proyecto (`.venv/`).

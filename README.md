# Poiesis Studio

Poiesis Studio is a local drawing workspace for pen plotters. Arrange papers on a canvas, turn images into pen strokes, and wire graph components together to build reusable drawing programs. The simulator lets you explore the app without connecting a plotter.

## Run locally

From the repository directory, create a Python environment and install the dependencies.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip install https://cdn.evilmadscientist.com/dl/ad/public/AxiDraw_API.zip
./run.sh --mock
```

Open http://127.0.0.1:8710/ if the browser does not open automatically. Studio stores your work and settings locally. A fresh checkout starts with an empty workspace.

For a physical AxiDraw, launch with `./run.sh`. The default server listens on your own computer.

## Tests

```sh
.venv/bin/python -m pytest tests
```

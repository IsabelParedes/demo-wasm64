<p align="center">
  <img alt="wasm64 block logo" src="assets/wasm64.svg" width="300">
</p>

# JupyterLite wasm64 demo

A [JupyterLite](https://jupyterlite.readthedocs.io/) site that runs **xeus** kernels compiled for **`emscripten-wasm64`** (WebAssembly Memory64), using packages from the [emscripten-forge/6x](https://prefix.dev/channels/@emscripten-forge/6x) channel.

It ships a multi-language notebook stack that runs entirely in the browser on wasm64, with no backend kernel server required.

<p align="center">
  <a href="https://isabelparedes.github.io/demo-wasm64/">
    <img alt="jupyterlite-badge" src="https://jupyterlite.rtfd.io/en/latest/_static/badge.svg">
  </a>
</p>


## Kernels and examples

| Kernel | Notebook |
| --- | --- |
| Xeus-LFortran | [`lfortran.ipynb`](https://isabelparedes.github.io/demo-wasm64/notebooks/?path=lfortran.ipynb) |
| Xeus-Nelson | [`nelson.ipynb`](https://isabelparedes.github.io/demo-wasm64/notebooks/?path=nelson.ipynb) |
| Xeus-OCaml | [`ocaml.ipynb`](https://isabelparedes.github.io/demo-wasm64/notebooks/?path=ocaml.ipynb) |
| Xeus-Octave | [`octave.ipynb`](https://isabelparedes.github.io/demo-wasm64/notebooks/?path=octave.ipynb) |
| Xeus-Python | [`python.ipynb`](https://isabelparedes.github.io/demo-wasm64/notebooks/?path=python.ipynb) |
| Xeus-R | [`r.ipynb`](https://isabelparedes.github.io/demo-wasm64/notebooks/?path=r.ipynb) |

The runtime environment is defined in [`environment.yml`](environment.yml).

## Contributing

Create and activate a host environment from [`.github/build-environment.yml`](.github/build-environment.yml), then:

```bash
jupyter lite build --contents content --output-dir dist \
  --XeusAddon.platform=emscripten-wasm64
```


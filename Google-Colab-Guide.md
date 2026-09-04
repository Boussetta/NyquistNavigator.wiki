# Google Colab Guide

AliasingAtlas can be run interactively in Google Colab using the `AliasingAtlas.ipynb` notebook.

## Start the notebook

1. Open `AliasingAtlas.ipynb` in Google Colab.
2. Run the setup cell first.
3. Run the launch cell to create the interactive toolbox.
4. Keep the notebook tab open while using the controls.

The setup cell automatically:

- Detects the Colab runtime.
- Installs `ipympl` for the interactive matplotlib backend.
- Clones the repository into `/content/NyquistNavigator` when the source package is not already present.
- Installs the package in editable mode and adds its `src` directory to Python's import path.

The package import is:

```python
from aliasing_atlas.app import AliasingToolbox
```

## Import troubleshooting

If `ImportError` or `ModuleNotFoundError` appears, restart the runtime and run the setup cell again before running any other notebook cell. The notebook uses a `src/` package layout, so importing it requires either the editable installation or the `src` path setup performed by that cell.

If the repository was cloned previously and the code is stale, remove `/content/NyquistNavigator`, restart the runtime, and rerun the setup cell so Colab gets a fresh clone.

## Interactive backend

The setup cell enables the `ipympl` widget backend in Colab and calls `output.enable_custom_widget_manager()`. If the figure is static, restart the runtime and rerun the setup cell from the beginning.

## Mouse-capture error

When switching between Signal, Sampling, and Audio controls, ipympl may report:

```text
RuntimeError: Another Axes already grabs mouse input
```

This is caused by a stale matplotlib mouse capture after a control axis is hidden. The current toolbox releases the previous mouse grabber before changing tab visibility. Pull the latest notebook and package code, restart the runtime, and run the cells again if the error persists.

## Audio notes

Audio playback through `sounddevice` is not required in Colab. The toolbox falls back to an IPython audio player when available. WAV export remains available from the Audio panel.

## Local Jupyter

For local use, run the notebook from the project root or install the package in editable mode:

```bash
pip install -e .
```

Then run the notebook cells in order.
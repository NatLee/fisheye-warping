[Back to the README](../README.md)

# Reference

## Command line reference

Run it as `fisheyewarping` or as `python -m fisheyewarping`; the second form helps on Windows when
pip's Scripts folder is not on `PATH`. `fisheyewarping --help` lists everything below with examples.

What the command does depends on which images you give it:

- **A fisheye image** (`--fisheye_img_path`): fisheye → panorama. It needs `--save_dewarp_mesh_path` to
  build the mesh or `--load_dewarp_mesh_path` to reuse one. Add `--save_rewarp_mesh_path` to also build
  the rewarp mesh for later.
- **A panorama** (`--panorama_img_path`): panorama → fisheye. It needs both saved meshes,
  `--load_dewarp_mesh_path` and `--load_rewarp_mesh_path`.
- **Both**: fisheye → panorama, then the given panorama → fisheye with the meshes of that fisheye image.
  It needs the dewarp mesh as above, plus `--save_rewarp_mesh_path` or `--load_rewarp_mesh_path`;
  without either, it only dewarps.

| Option | What it is | Default |
|---|---|---|
| `--fisheye_img_path PATH` | Fisheye image to dewarp (`.jpg`, `.jpeg` or `.png`, any case) | |
| `--panorama_img_path PATH` | Panorama to rewarp (`.jpg`, `.jpeg` or `.png`, any case) | |
| `--save_dewarp_mesh_path PATH` | Build the dewarp mesh and save it to this file | |
| `--save_rewarp_mesh_path PATH` | Build the rewarp mesh and save it to this file | |
| `--load_dewarp_mesh_path PATH` | Load a saved dewarp mesh instead of building one | |
| `--load_rewarp_mesh_path PATH` | Load a saved rewarp mesh instead of building one | |
| `--panorama_output PATH` | Where to write the panorama | `./dewarp-output.png` |
| `--fisheye_output PATH` | Where to write the fisheye image made from the panorama | `./rewarp-output.png` |
| `--use_multiprocessing True\|False` | Build meshes with one worker process per CPU core | `True` |

The output format follows the file extension (anything OpenCV can write, such as `.png` or `.jpg`).
The command checks the options first and the files second, and stops before writing anything
when something is wrong. It exits with:

- **0** when it worked;
- **1** when a file is missing or cannot be used, such as a broken image or swapped mesh files;
- **2** for wrong or missing options, such as a fisheye image without a mesh option. It prints the
  usage line first, like any argparse error. (Up to 1.0.2, missing options ended with 0.)

## Python API reference

```python
from fisheyewarping import FisheyeWarping, MeshNotReadyError
```

**`FisheyeWarping(img, use_multiprocessing=False)`**: `img` is the fisheye image as `cv2.imread`
returns it, or `None` when you only rewarp with loaded meshes. `use_multiprocessing=True` builds meshes
on all CPU cores.

| Method | What it does | Returns |
|---|---|---|
| `build_dewarp_mesh(save_path=None)` | Builds the fisheye → panorama mesh for `img`, and saves it when `save_path` is given | `(panorama_size, map_x, map_y)`, where `panorama_size` is `(width, height)` |
| `load_dewarp_mesh(mesh_path)` | Loads a saved dewarp mesh, including files saved by 1.0.x | the same as above |
| `run_dewarp(save_path=None)` | Dewarps `img` | the panorama |
| `build_rewarp_mesh(save_path=None)` | Builds the panorama → fisheye mesh for images the size of `img`. Needs the dewarp mesh. | `(map_x, map_y, mask)` |
| `load_rewarp_mesh(mesh_path)` | Loads a saved rewarp mesh | the same as above |
| `run_rewarp_with_mesh(panorama_img, save_path=None)` | Rewarps any panorama; resizes it to the panorama size first | the fisheye image |
| `run_rewarp(save_path=None)` | Round trip: dewarps `img`, then rewarps the result | the fisheye image |
| `dewarp(img, flip=False)`, `rewarp(panorama_img, flip=False)` | The plain steps; the `run_*` methods also turn the result by 180° | the image |

Images are NumPy arrays in OpenCV's BGR order. `save_path` and `mesh_path` take a `str` or a
`pathlib.Path`, and images are saved with `cv2.imwrite`.

When something is missing, you get an error that says what to do:

- `MeshNotReadyError`: the method needs a mesh you have not built or loaded yet. It is also an
  `AssertionError`, which is what 1.0.x raised, so existing `except AssertionError` code still works.
- `TypeError`: an image is `None`, which usually means `cv2.imread` could not read the file.
- `ValueError`: a mesh file holds something else, for example when the dewarp and rewarp files are swapped.
- A `UserWarning` when OpenCV could not write an output image, for example because the folder does not exist.

[Back to the README](../README.md)

# Usage

## Quick start

The examples use a top-down fisheye image `fisheye.jpg` and a panorama `panorama.jpg` in the
current folder. To try it with the photo from the README, scale
[`docs/images/101-fisheye.jpg`](images/101-fisheye.jpg) down to
1024 × 1024 first ([Mesh files](#mesh-files) explains why).

### Command line

```bash
# First image of this size: build both meshes (slow, once) and write the panorama to dewarp-output.png
fisheyewarping --fisheye_img_path fisheye.jpg \
  --save_dewarp_mesh_path dewarp-mesh.pkl --save_rewarp_mesh_path rewarp-mesh.pkl

# Any other fisheye image of the same size: reuse the dewarp mesh (fast)
fisheyewarping --fisheye_img_path fisheye.jpg --load_dewarp_mesh_path dewarp-mesh.pkl

# Any panorama: wrap it into a fisheye image, written to rewarp-output.png
fisheyewarping --panorama_img_path panorama.jpg \
  --load_dewarp_mesh_path dewarp-mesh.pkl --load_rewarp_mesh_path rewarp-mesh.pkl
```

### Python

```python
import cv2
from fisheyewarping import FisheyeWarping

if __name__ == '__main__':  # needed with use_multiprocessing=True, see the note below
    warper = FisheyeWarping(cv2.imread('fisheye.jpg'), use_multiprocessing=True)

    warper.build_dewarp_mesh(save_path='dewarp-mesh.pkl')  # slow, once per image size
    panorama = warper.run_dewarp(save_path='panorama-out.png')

    warper.build_rewarp_mesh(save_path='rewarp-mesh.pkl')  # needs the dewarp mesh
    fisheye = warper.run_rewarp_with_mesh(cv2.imread('panorama.jpg'), save_path='fisheye-out.png')
```

Next time, load the meshes instead of building them:

```python
import cv2
from fisheyewarping import FisheyeWarping

# Rewarp a panorama: no fisheye image needed, only the two meshes
warper = FisheyeWarping(None)
warper.load_dewarp_mesh('dewarp-mesh.pkl')
warper.load_rewarp_mesh('rewarp-mesh.pkl')
fisheye = warper.run_rewarp_with_mesh(cv2.imread('panorama.jpg'), save_path='fisheye-out.png')

# Dewarp another fisheye image of the same size
warper = FisheyeWarping(cv2.imread('fisheye.jpg'))
warper.load_dewarp_mesh('dewarp-mesh.pkl')
panorama = warper.run_dewarp(save_path='panorama-out.png')
```

> **Multiprocessing in scripts.** With `use_multiprocessing=True`, building a mesh starts one worker
> process per CPU core. Put that code under `if __name__ == '__main__':`, or the script stops with a
> `RuntimeError` on Windows, on macOS and on Python 3.14 or newer. The command line tool takes care of
> this itself. The defaults differ: the command uses multiprocessing unless you pass
> `--use_multiprocessing False`, the Python class only when you ask for it.

## Mesh files

A mesh depends only on the image size, not on what is in the image. Build it once per camera or
resolution and reuse it for every frame. The dewarp mesh holds `(panorama_size, map_x, map_y)` and the
rewarp mesh `(map_x, map_y, mask)`. Both are saved with Python's `pickle`; dewarp meshes saved by 1.0.x
still load.

Building a mesh takes time and memory in proportion to the number of pixels. Measured with Python 3.12
on a 32-core machine:

| Fisheye image | Panorama | Dewarp mesh | Rewarp mesh | Time to build both | Peak memory |
|---|---|---|---|---|---|
| 512 × 512 | 804 × 256 | 1.6 MB | 2.4 MB | 1 s | 0.2 GB |
| 1024 × 1024 | 1608 × 512 | 6.6 MB | 9.4 MB | 4 s (10 s without multiprocessing) | 0.5 GB |
| 2048 × 2048 | 3216 × 1024 | 26 MB | 38 MB | 15 s | 1.9 GB |

Once the meshes exist, loading one and dewarping an image takes well under a second. For very large
images, scale them down with `cv2.resize` before building meshes: by the numbers above, a 4096 × 4096
image would need around 8 GB.

> **Only load mesh files you trust.** Loading a pickle can run code hidden in the file. Meshes you built
> yourself are fine; treat a mesh file from someone else like a program you are about to run.

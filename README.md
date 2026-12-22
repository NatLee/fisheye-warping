<div align="center">

# Fisheye Warping

**Unroll a top-down fisheye image into a panorama, and wrap any panorama back into a fisheye image.**

[![PyPI](https://img.shields.io/pypi/v/FisheyeWarping.svg)](https://pypi.org/project/FisheyeWarping/)
[![Python versions](https://img.shields.io/pypi/pyversions/FisheyeWarping.svg)](https://pypi.org/project/FisheyeWarping/)
[![Test](https://github.com/NatLee/fisheye-warping/actions/workflows/test.yml/badge.svg)](https://github.com/NatLee/fisheye-warping/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/pypi/l/FisheyeWarping.svg)](LICENSE)
[![Downloads](https://img.shields.io/pypi/dm/FisheyeWarping.svg)](https://pypi.org/project/FisheyeWarping/)

<img src="docs/images/round-trip.jpg" alt="A tiny-planet fisheye photo of the Taipei skyline is dewarped into a 1608 × 512 panorama, and the panorama is rewarped back into the same fisheye image" width="100%">

</div>

FisheyeWarping is a Python package and command-line tool built on OpenCV. It **dewarps** a top-down fisheye image (a ceiling camera, a 360° camera pointing up or down, a "tiny planet" photo) into a flat panorama, and **rewarps** a panorama back into a fisheye circle.

- **Slow once, fast after that**: where every pixel goes is worked out once per image size and saved as a **mesh** file. After that, each image of that size takes a fraction of a second.
- **Both directions**: any panorama can become a fisheye image, not only one made by this tool.
- **Command line or Python**: the same steps either way.
- **Runs on servers**: it brings the headless build of OpenCV, so slim Docker images need nothing extra.

## Quick start

```bash
pip install FisheyeWarping
```

Python 3.8 or newer. Take a top-down fisheye image and a panorama of your own, and:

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

The same in Python:

```python
import cv2
from fisheyewarping import FisheyeWarping

warper = FisheyeWarping(cv2.imread('fisheye.jpg'))

warper.build_dewarp_mesh(save_path='dewarp-mesh.pkl')  # slow, once per image size
panorama = warper.run_dewarp(save_path='panorama-out.png')

warper.build_rewarp_mesh(save_path='rewarp-mesh.pkl')  # needs the dewarp mesh
fisheye = warper.run_rewarp_with_mesh(cv2.imread('panorama.jpg'), save_path='fisheye-out.png')
```

[Usage](docs/usage.md) shows how to reuse the meshes from Python and build them on all CPU cores.

## Good to know

- **The circle has to be centred.** The tool unrolls the largest circle that fits around the middle of the image. If yours sits elsewhere, crop the image to a square around it first.
- **Big images need memory.** Building both meshes for a 2048 × 2048 image peaks at about 1.9 GB; scale larger ones down first ([measurements](docs/usage.md#mesh-files)).
- **Only load mesh files you trust.** They are Python pickles, and loading a pickle can run code hidden in the file.
- **Already have `opencv-python`, or seeing an `itemset` error?** See [Installation](docs/installation.md).

## Documentation

| Document | What's in it |
|---|---|
| [How it works](docs/how-it-works.md) | The mapping explained with a colour wheel, the maths, the limitations |
| [Usage](docs/usage.md) | Command line and Python examples, multiprocessing, mesh files and their sizes |
| [Reference](docs/reference.md) | Every command-line option, exit codes, the Python API and its errors |
| [Installation](docs/installation.md) | Python versions, headless or full OpenCV |
| [Development](docs/development.md) | Tests, and where the pictures come from |

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center"><a href="https://github.com/NatLee"><img src="https://avatars.githubusercontent.com/u/10178964?v=3?s=100" width="100px;" alt="Nat Lee"/><br /><sub><b>Nat Lee</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

## License

[MIT](LICENSE)

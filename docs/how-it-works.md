[Back to the README](../README.md)

# How it works

<img src="images/how-it-works.jpg" alt="A colour wheel with rings is dewarped into a panorama: each colour sector becomes a vertical band, each ring a horizontal line" width="100%">

Read the fisheye image like a clock face. Dewarping uses polar coordinates: the angle around the centre
becomes the horizontal axis, and the distance from the centre becomes the vertical axis. The panorama
starts at 6 o'clock and runs clockwise; the rim of the circle becomes the top row and the centre the
bottom row. Rewarping does the reverse.

Working out these pixel-to-pixel maps is the slow part, so the tool does it once and saves them as
meshes. `cv2.remap` then moves the pixels in milliseconds. Rewarping needs both meshes: the rewarp mesh
says where each fisheye pixel comes from, and the dewarp mesh holds the panorama size it expects. Any
panorama you rewarp is resized to that size first.

## The maths

Take a fisheye image *F* of *w* × *h* pixels. Pixel (*x*, *y*) is column *x* and row *y*, so *x*
grows to the right and *y* downwards. The circle that gets unrolled is the largest one that fits,
centred in the image: its centre is (*c*<sub>*x*</sub>, *c*<sub>*y*</sub>) = (*w*/2, *h*/2) and its
radius is *R* = min(*w*, *h*)/2. For a square *N* × *N* image that is the centre (*N*/2, *N*/2) and
the radius *N*/2; in a wider or taller image, the strips beside the circle are not used. The
panorama *P* is *W* × *H* pixels:

```math
W = \lfloor \pi R \rfloor, \qquad H = R
```

*W* is the length of the circle at half the radius, so the panorama keeps the scale there: it
squeezes pixels together towards the rim and stretches them towards the centre. A 1024 × 1024 image
gives a 1608 × 512 panorama, a 1920 × 1080 frame a 1696 × 540 one.

**Dewarp.** Column *u* of the panorama is an angle *φ*, measured clockwise from 6 o'clock, and row
*v* is a distance *r* from the centre, counted from the rim:

```math
\varphi = \frac{2\pi u}{W}, \qquad r = R - v, \qquad
P(u, v) = F\big(\lfloor c_x - r\,\sin\varphi \rfloor,\ \lfloor c_y + r\,\cos\varphi \rfloor\big)
```

**Rewarp** runs the same map backwards. Each fisheye pixel inside the circle works out its distance
*r* from the centre and its clockwise angle *ψ* from 6 o'clock, and reads the panorama there. Pixels
outside the circle stay black.

```math
r = \sqrt{(x - c_x)^2 + (y - c_y)^2}, \qquad
\psi = \mathrm{atan2}(c_x - x,\ y - c_y) \bmod 2\pi, \qquad
F(x, y) = P\Big(\frac{W\psi}{2\pi},\ R - r\Big) \quad \text{for } r \le R
```

Dewarping copies whole pixels (the ⌊ ⌋ rounds down). Rewarping lands between pixels, so it blends
the four nearest ones (bilinear interpolation). The code reaches these maps in a roundabout way: it
turns images by 180° and mirrors the panorama for the left half of the circle. The result is within
1 pixel of the formulas, and
[a test](../tests/test_readme_formulas.py) checks that.

## Limitations

- **The circle has to be centred.** The tool unrolls the largest circle that fits around the
  middle of the image. If your fisheye circle sits elsewhere or is smaller, crop the image to a
  square around it first. (Up to 1.0.2, non-square images came out off-centre when rewarped.)
- **The centre pixel of a rewarped image is black**, because the angle at the exact centre is undefined.

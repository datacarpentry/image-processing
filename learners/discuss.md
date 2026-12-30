---
title: Discussion
---

## Choice of Image Processing Library

This lesson was originally designed to use [OpenCV](https://opencv.org/)
and the [`opencv-python`](https://pypi.org/project/opencv-python/)
library ([see the last version of the lesson repository to use
OpenCV](https://github.com/datacarpentry/image-processing/tree/770a2416fb5c6bd5a4b8e728b3e338667e47b0ed)).

In 2019-2020 the lesson was adapted to use
[scikit-image](https://scikit-image.org/), as this library has proven
easier to install and enjoys more extensive documentation and support.

## Choice of Image Viewer

When the lesson was first adapted to use sckikit-image (see above),
`skimage.viewer.ImageViewer` was used to inspect images. [This viewer
is deprecated](https://scikit-image.org/docs/stable/user_guide/visualization.html)
and the lesson maintainers chose to leverage `matplotlib.pyplot.imshow`
with the pan/zoom and mouse-location tools built into the [Matplotlib
GUI](https://matplotlib.org/stable/users/interactive.html). The
[`ipympl` package](https://github.com/matplotlib/ipympl) is required
to enable the interactive features of Matplotlib in Jupyter notebooks
and in Jupyter Lab. This package is included in the setup
instructions, and the backend can be enabled using the `%matplotlib widget` magic.

The maintainers discussed the possibility of using [napari](https://napari.org/)
as an image viewer in the lesson, acknowledging its growing popularity
and some of the advantages it holds over the Matplotlib-based
approach, especially for working with image data in more than two
dimensions.  However, at the time of discussion, napari was still in
an alpha state of development, and could not be relied on for easy and
error-free installation on all operating systems, which makes it less
well-suited to use in an official Data Carpentry curriculum.

The lesson Maintainers and/or Curriculum Advisory Committee (when it
exists) will monitor the progress of napari and other image viewers,
and may opt to adopt a new platform in future.

## Image Capture Pipeline

Before image processing begins in Python, an imaging workflow translates a
physical phenomenon into digital numbers:

```
Subject -> Imaging system -> Digital image
```

This abstract model applies not only to visible-light photography and optical
microscopy, but also to electron microscopy, scanning probe microscopy,
computed tomography (CT), optical coherence tomography (OCT), remote sensing,
and astronomy. Keeping a few acquisition concepts in mind helps researchers
interpret what pixel values actually represent:

- **Illumination or probe and optics**: A sensor can only record wavelengths or
  signals that reach it after interacting with the subject and passing through
  lenses, apertures, or spectral filters. Lighting conditions, optical
  aberrations, and alignment directly influence downstream measurements.
- **Spatial sampling and resolution**: Rasterising a continuous scene onto a
  finite pixel grid means each pixel integrates the signal over its surface
  area. Resizing an image later interpolates existing pixel values rather than
  recovering spatial detail that was not captured by the sensor.
- **Quantisation and dynamic range**: Every detector has a minimum sensitivity
  threshold and a saturation ceiling. Converting continuous intensities between
  those limits into discrete integer values (*quantisation*) depends on bit
  depth: 8-bit channels suffice for display, whereas 12-bit or 16-bit data are
  often preferred in quantitative scientific imaging.
- **Colour capture**: Many consumer colour cameras place a colour filter array
  (most commonly a Bayer pattern) over a single sensor, so each pixel records
  only one colour channel and the remaining channels are interpolated from
  neighbouring pixels. Scientific instruments often avoid this interpolation by
  capturing dedicated single-channel (monochrome or narrow-band) images.
- **File formats and broader workflows**: Portable formats such as JPEG apply
  lossy compression tailored to human visual perception, whereas lossless
  formats such as TIFF (or open scientific formats) better preserve raw pixel
  values and metadata. In practice, image analysis is also part of a broader
  research pipeline that may include field or instrument transfer, calibration,
  tiling or mosaicking, model inference, and archiving.

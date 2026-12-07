# Computer Vision and Image Processing

OpenCV demonstrations, experiment designs, and utilities for image manipulation, geometric transforms, frequency processing, and filtering.

| Notebook | Contents |
| --- | --- |
| [Image fundamentals](01-image-fundamentals/image-fundamentals.ipynb) | Examples of channel operations, masks, blending, geometric transforms, and SVG drawing. |
| [Geometric transforms](02-geometric-transforms/geometric-transforms.ipynb) | Point correspondences and an interactive MRI landmark picker, plus designs for perspective correction, interpolation, and animation. |
| [Fourier processing and morphology](03-fourier-and-morphology/fourier-and-morphology.ipynb) | Design notes on frequency filtering, watermarking, coefficient truncation, noise removal, pattern detection, and component boundaries. Includes display and mask helpers. |
| [Edge detection and filtering](04-edge-detection-and-filtering/edge-detection-and-filtering.ipynb) | Design notes for Canny, Otsu, and denoising comparisons, with code for loading CNN weights and comparing filter responses. |

## Run locally

Place the images alongside the corresponding notebook and start JupyterLab from that folder. Keep the filenames used by the image-loading cells. The MRI landmark picker uses a local OpenCV window. The filter comparison also expects `pretrained_weights.npz` beside its notebook.

```bash
python -m pip install jupyterlab numpy scipy pandas matplotlib opencv-python pillow requests svgwrite imageio scikit-image tqdm
jupyter lab
```

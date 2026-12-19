# Scroll-Driven Image-Sequence Experience

A static browser experience that renders 151 sequential image frames to a canvas and maps scrolling to the animation. The repository also contains a separate cat-versus-dog transfer-learning notebook; it is not connected to the web experience.

## Architecture

```mermaid
flowchart LR
  Browser[Browser] --> Page[index.html + style.css]
  Page --> App[app.js]
  App --> Frames[image_001.jpg ... image_151.jpg]
  Frames --> Canvas[Canvas animation]
  Notebook[fcc_cat_dog.ipynb] --> Data[FreeCodeCamp cats-and-dogs dataset]
  Data --> Model[MobileNetV2 transfer-learning experiment]
```

The web page preloads the image sequence, draws frames to a canvas, and uses scroll position to select the displayed frame. The notebook independently downloads the FreeCodeCamp cats-and-dogs dataset and explores augmentation and MobileNetV2 transfer learning.

## Run the web experience

Use a local HTTP server so the browser can load the image assets reliably:

```powershell
py -m http.server 8000
```

Open <http://localhost:8000>. The project is plain HTML, CSS, and JavaScript; no npm build is required.

## Run the notebook

Open `fcc_cat_dog.ipynb` in Google Colab (the notebook uses Colab-specific TensorFlow setup) or adapt the setup cells for a local Jupyter environment. Run cells in order. It downloads the dataset from FreeCodeCamp, so notebook execution requires network access and enough memory/compute for model training.

## Repository contents

- `index.html`, `style.css`, `app.js`: static scroll-driven site.
- `image_001.jpg` through `image_151.jpg`: animation frames loaded by the site.
- `fcc_cat_dog.ipynb`: separate image-classification learning experiment.

## Notes

- All 151 frames are preloaded, so the page can use significant bandwidth and memory on first load.
- The notebook has no automated test suite and its results should be reproduced before quoting model metrics.
- The page currently contains third-party character branding/imagery. This is an independent demo, not affiliated with or endorsed by any rights holder; confirm you have permission to publish the assets before redistribution or commercial use.
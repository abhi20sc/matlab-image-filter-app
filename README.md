# Image Filter Application (MATLAB)

An interactive **MATLAB App Designer** GUI for applying convolution-based image filters in real time. Solo project demonstrating digital image processing, kernel convolution, and GUI design.

---

## Demo

A screen recording of the app in action is available in this repository: [`ES3H3VIDEO.mp4`](ES3H3VIDEO.mp4).

---

## Features

- **Gaussian Blur** — Adjustable window size and sigma via sliders, with a 3D surface-plot viewer of the Gaussian kernel.
- **Sobel Edge Detection** — Horizontal and vertical gradient kernels, selectable independently.
- **Canny Edge Detection** — Standard Canny method.
- **Emboss Filter** — Emboss convolution kernel for a relief effect.
- **Custom Kernel Input** — Enter your own convolution matrix via an editable table and apply it to the image.
- **Built-in Test Images** — Llama, Pears, American Football, and Peppers, selectable from the GUI.
- **Save / Reset** — Export the current filtered image or reset to the original.
- **Live Filtering Mode** — Toggle back to live filtering.

---

## Technical Highlights

- Filters implemented from first principles using 2D convolution (`conv2`) with hand-defined kernels rather than relying solely on built-in filter functions.
- Sobel kernels defined explicitly:
  - Horizontal: `[1 0 -1; 2 0 -2; 1 0 -1]`
  - Vertical: `[1 2 1; 0 0 0; -1 -2 -1]`
- Automatic grayscale conversion for filters that require single-channel input.
- Filters can be chained, with state tracked across the processing pipeline.

---

## Technologies

- MATLAB — App Designer, Image Processing Toolbox
- 2D convolution and spatial filtering

---

## How to Run

1. Open MATLAB (R2018a or later) with the Image Processing Toolbox.
2. Open `ImageFilterApp.mlapp` in App Designer, or double-click to launch.
3. Click **Run**, select a test image, choose filters, and adjust parameters.

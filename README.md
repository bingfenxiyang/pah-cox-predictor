# PAH-Cox online predictor

This folder is a static website. Upload the whole folder to any static hosting service.

## Files

- `index.html`: the clinical Cox prediction web page.

## Recommended deployment options

### Option 1: GitHub Pages

1. Create a GitHub repository, for example `pah-cox-predictor`.
2. Upload `index.html` to the repository root.
3. Open repository `Settings`.
4. Open `Pages`.
5. Select `Deploy from a branch`.
6. Select branch `main` and folder `/root`.
7. Save.
8. GitHub will provide a public URL like:
   `https://yourname.github.io/pah-cox-predictor/`

### Option 2: Netlify

1. Open Netlify.
2. Choose `Add new site`.
3. Drag and drop this folder.
4. Netlify will generate a public URL immediately.

### Option 3: Lab or hospital server

Copy `index.html` into the web root of your server, such as Nginx, Apache, IIS, or a static-file service.

## Before public release

Replace the example Cox coefficients and baseline survival values with your real model parameters:

- `beta_age`
- `beta_stageII`
- `beta_stageIII`
- `beta_stageIV`
- `beta_PAH`
- `beta_AFP`
- `S0 1-year`
- `S0 3-year`
- `S0 5-year`
- `Risk cutoff`

This web page is for research use only unless the model has passed clinical validation and regulatory review.

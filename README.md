# SKYN Hoodie — 3D Viewer

An interactive 3D viewer for the SKYN hoodie model. Open the link and the model loads straight away; there's nothing to upload.

**Live viewer:** `https://<your-username>.github.io/<repo-name>/`

## What you can do
- **Drag** to rotate, **scroll / pinch** to zoom, **right-drag / two-finger drag** to pan
- Switch between **Shaded**, **Wireframe**, **Normal Map** and **Roughness Map**
- **Reset view** to frame the model again
- **edges °**: in Wireframe, `0` shows every edge; a higher number only shows sharper edges

## Files
| File | What it is |
|---|---|
| `index.html` | The viewer (Three.js, loaded from a CDN, so there's no build step) |
| `model.glb` | The hoodie model (the only model the viewer shows) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages
1. Create a new **public** repository on GitHub (e.g. `skyn-hoodie-viewer`).
2. Click **Add file → Upload files**, drag in `index.html`, `model.glb`, `README.md` and `.nojekyll`, then **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait about a minute. Your link is `https://<your-username>.github.io/<repo-name>/`.

## Swapping the model later
Replace `model.glb` with another `.glb` that has the same file name and commit it. The page will show the new model.

## Run it locally
Browsers block loading `model.glb` from a page opened by double-clicking. Serve the folder instead:
```
python3 -m http.server 8000
```
Then open http://localhost:8000.

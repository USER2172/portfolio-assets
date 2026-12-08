# Asset Vault — GitHub Pages

Upload the contents of this folder (not the folder itself) to a public GitHub repository. Keep index.html and assets.json at the root.

## Add your assets
Upload your exported files into `assets/`. Edit `assets.json` to list them, for example:

```json
[
  {"name":"Wooden Jenga set","path":"assets/jenga.png"},
  {"name":"3D model","path":"assets/model.glb","thumbnail":"assets/model-preview.png"}
]
```

These are examples, not included assets. File names and capitalization must match exactly. Optional `size` is in bytes. GLB is preferred for 3D; self-contained GLTF, OBJ (geometry with default material), and STL also work. SketchUp SKP and Illustrator AI files must be exported first. Keep files below GitHub's browser upload limit of 25 MiB each. Only publish assets you have permission to share.

## Publish
Repository Settings → Pages → Deploy from a branch → main → /(root) → Save.
Copy the URL shown under Pages once deployed. The gallery's Copy link button shares an individual asset preview.

The original Claude upload/storage functionality is replaced with repository-based publishing. Visitors cannot upload or delete assets. The viewer uses external Three.js CDN scripts and requires internet and WebGL for 3D.

For local testing run `python -m http.server 8000` from this directory and visit http://localhost:8000.

## Included work
14 JPEG render views across two projects: Concave solar panel and Truck and trailer. These are still images, not interactive model files. The 3D renders filter displays them.

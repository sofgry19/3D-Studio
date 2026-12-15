# 3D Product Studio
A static GitHub Pages product-model portfolio. No server, account integration, paid storage or API keys required. The existing Scoop viewer's camera settings, renderer, lighting and controls are retained; the model loader, product label and navigation are generalized.

## Initial installation
1. Extract this ZIP. Create a public GitHub repository, or use a new repository rather than mixing with old viewer files.
2. At the repository root, upload the extracted files and `models` folder, including `.nojekyll` (if hidden, create a blank file named `.nojekyll` in GitHub). Do not upload the ZIP. Each model chunk is at most 20,000,000 bytes.
3. In Settings > Pages, choose Deploy from a branch, main, / (root). Save. Visit the deployed Pages URL. The library already includes Scoop.

## Add another model
1. Visit the deployed library and choose Prepare model. Select a GLB, name it, choose a unique identifier, and download its upload ZIP. The utility loads the latest deployed models.json. If running locally, supply the latest models.json manually.
2. Extract that ZIP. Upload its `models` folder and updated `models.json` together to the same GitHub repository root. Commit. Existing model directories remain in the repository.
3. After deployment, open the model from the library or copy the direct URL (e.g. `https://YOURNAME.github.io/YOURREPO/viewer.html?model=wavy-mirror`).
4. Wait for deployment before preparing the next package, otherwise the catalog may be stale. Do not overwrite a model identifier. To remove an old model, delete its directory and remove its entry from models.json; old content can remain in Git history.

## Notes
- The upload tool prepares files locally; only a GitHub commit publishes them. It doesn't send your GLB to a server or require a token. It is not an authenticated admin dashboard.
- Free GitHub Pages and its public repositories are public, not password-protected. Share only authorized, non-confidential models. Anyone can retrieve the data. Suitable for portfolio/demo sharing, not commercial SaaS.
- GitHub Pages limits published sites to 1 GB and has a soft 100 GB/month bandwidth limit. Large files also take time to load and use browser memory. The original GLB is preserved exactly.
- Viewing requires an internet connection for the existing model-viewer engine from jsDelivr. Use the deployed HTTPS site, not file:// for published models. Local GLB preview via the file picker is separate from publishing; its share button is disabled.

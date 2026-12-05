# mic
Connect a mic

## GitHub Pages

The site entry point is [`index.html`](index.html). To publish it, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save. Once the deployment finishes, the site will be available at <https://lborgman.github.io/mic/>.

The page requests microphone permission and needs to be opened in a secure context (GitHub Pages is served over HTTPS). It connects the first audio input whose device label contains “USB”.

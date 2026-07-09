# Bundle Size Estimator

A tiny, **100% client-side** tool to measure the size of a JavaScript or CSS bundle. Paste your code and it reports the raw size and the **real gzip size** (compressed in your browser via the `CompressionStream` API - not an estimate), estimates brotli, and shows download times on typical connections. Nothing is ever uploaded.

**Live demo (6 languages):** https://vuetelemetry.com/bundle-size-estimator

## What it measures

- **Raw size** - exact UTF-8 byte length.
- **Gzip size** - measured live with the browser `CompressionStream` API (a real number).
- **Brotli** - estimated (~15% smaller than gzip); your CDN may differ.
- **Download time** - at typical throughput (Slow 4G 1.6 Mbps, Fast 4G 9 Mbps, broadband 30 Mbps), clearly labelled as estimates.
- **Budget guide** - a rough gzipped-JS budget based on web.dev's "cost of JavaScript" guidance.

## Usage

Open `index.html` in any modern browser. No build, no dependencies, no network calls. DOM-safe (`textContent` / `createElement`, never `innerHTML`).

## License

MIT

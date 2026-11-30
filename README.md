# Emre Çamaşuvi Personal Website

Source of [camasuvi.net](https://camasuvi.net). The files in `public/` are served as they are by a Cloudflare Worker with static assets (`wrangler.jsonc`), on `camasuvi.net` and `www.camasuvi.net`.

```sh
npm install
```
```sh
npm run dev      # local preview
```
```sh
npm run deploy   # publish by hand (needs a wrangler login for the Cloudflare account)
```

Pushes to `master` deploy automatically through Cloudflare Workers Builds, which is connected to this repository in the Worker's settings. No token is stored in GitHub.

`camasuvi.net/readability/` is a separate Worker, deployed from the [readability-lab](https://github.com/emrecamasuvi/readability-lab) repository.

The `CNAME` file is for GitHub Pages only: it makes the old `emrecamasuvi.github.io` address redirect to `www.camasuvi.net`. It is not part of the published site.

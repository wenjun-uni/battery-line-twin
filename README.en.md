# Battery Line Twin · Three views of cell manufacturing

![Battery Line Twin](showcase/cover.svg)

[简体中文](README.md) · [Architecture & roadmap · 中文](DEVELOPMENT.md) · [Checks](https://github.com/wenjun-uni/battery-line-twin/actions/workflows/checks.yml) · **[Try it online](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/battery-line-twin/)** · [Releases](https://github.com/wenjun-uni/battery-line-twin/releases)

Explore a 314 Ah prismatic cell, inspect a production line and compare two cell chemistries in a browser. The scenes use simulated equipment and readings for illustration.

![Battery Line Twin · Sample session](showcase/preview.png)

## Start the viewer

Use Python 3 and a modern browser with WebGL. From the project root, run the following command.

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

- [Main scene](http://127.0.0.1:8080/) — select equipment and inspect cell layers.
- [Material comparison](http://127.0.0.1:8080/materials.html) — switch between LFP and NCM.
- [Process overview](http://127.0.0.1:8080/overview.html) — locate a station from the equipment list.

Drag to orbit and scroll to zoom. Stop the server with Ctrl+C.

## Runtime requirements

The first load fetches Three.js modules from jsDelivr. If the canvas stays blank, check CDN access and hardware acceleration. No npm install is required. The viewer has no connection to factory controllers. Do not use its parameters for equipment operation or production scheduling.

## Related projects

[Nexus Energy](https://github.com/wenjun-uni/nexus-energy) · [Stellar Steel](https://github.com/wenjun-uni/stellar-steel) · [All projects](https://github.com/wenjun-uni/wenjun-uni)

## License

[MIT](LICENSE) applies to the original code contributed here. Upstream code, third-party data, assets and trademarks retain their own terms.

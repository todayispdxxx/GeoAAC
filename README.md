# GeoAAC project page

The official GeoAAC project page uses the original visual design and interactive scientific presentation.

- `index.html`: project narrative, conceptual horizon reader, result explorer, robot experiments and released resources.
- `assets/main.js`: dataset/backbone/metric selection, animated bars, tooltips, data table, live comparisons and the conceptual median horizon reader.
- `assets/styles.css`: original visual style and responsive motion, with resource and real-paper-media refinements.
- `assets/figures/`: manuscript figures. The robot task thumbnails show real experiment frames.
- `GeoAAC.pdf`: manuscript supplying reported experiment values and figures.

The result explorer preserves the original reported data. The conceptual demo uses illustrative profiles; its positive-growth median and motion floor follow the GeoAAC reader rather than a reliability threshold. It is not an experimental rollout.

Code: https://github.com/todayispdxxx/GeoAAC-code
Model checkpoints: linked individually in the page's Resources section.

All development files, dependencies, validation records and screenshots are kept on the Tongji server. `.tools/` is ignored and is not part of the public site.

Local preview on a development server: `python3 -m http.server 8000`.
Publish by pushing a reviewed commit to `main`; the existing GitHub Pages workflow deploys automatically.

# GeoAAC Homepage

The official project homepage for **GeoAAC**, published with GitHub Pages.

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish

Push to the `main` branch. The workflow in `.github/workflows/pages.yml` deploys the site automatically. In the repository settings, set **Pages → Source** to **GitHub Actions** if it is not selected already.

## Content and structure

- `index.html`: title and authors, abstract, method, simulation results, real-robot experiments, code/model resources and BibTeX.
- `assets/styles.css`: responsive styling for desktop and mobile.
- `assets/main.js`: mobile navigation and citation copying. All scientific content and tables are readable without JavaScript.
- `assets/figures/`: method and experiment figures extracted from the included manuscript.
- `GeoAAC.pdf`: manuscript used for the displayed figures and reported results.

Code is released at https://github.com/todayispdxxx/GeoAAC-code.
The model resource section links to the three published simulation checkpoints on Hugging Face.

## Editing

Update the static tables in `index.html` against Tables I-IV in the manuscript.
Simulation success rates and real-robot results are manuscript-reported values,
not new measurements from the website. The page labels the RoboCasa setting
as RoboCasa, following the release's dataset naming. Cite the arXiv preprint
unless the paper's publication status is updated.

Before publishing, check desktop/mobile layouts, figure loading, navigation,
resource links and citation copying. Push a reviewed change to `main` to use
the existing GitHub Pages workflow.

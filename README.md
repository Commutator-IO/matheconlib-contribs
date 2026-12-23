# matheconlib contributions

Notes explaining the mathematics behind contributions to
[matheconlib](https://github.com/matheconlib/matheconlib), a Lean 4 library of machine-checked
mathematical economics. Drafts, not peer-reviewed.

Published at <https://matheconlib-contribs.commutator.io/>.

| Article | Source | matheconlib |
| --- | --- | --- |
| Pigouvian taxes and emission caps as supporting prices (draft) | [`articles/supporting-prices/`](articles/supporting-prices/) | #356, #359, #373, #382, #383, #388, #392, #398 |
| Progressive income taxes: average rates, brackets and income splitting (draft) | [`articles/progressive-taxes/`](articles/progressive-taxes/) | #399, #401, #406, #412, #887, #888, #889 |
| Lorenz curves and top shares from a few quantiles (draft) | [`articles/lorenz-top-shares/`](articles/lorenz-top-shares/) | #588, #595, #873 |

Each article lives in its own folder under `articles/`; the workflow
`.github/workflows/pages.yml` compiles every `articles/*/*.tex` with Tectonic and publishes the
PDFs with `site/index.html` on GitHub Pages. To build locally: `tectonic articles/<name>/<name>.tex`.

Texts are released under CC0 1.0 (see `LICENSE`). They were written with the help of a language
model (Claude, Anthropic) and checked by the author.

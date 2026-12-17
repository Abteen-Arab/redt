# ReDT

**Resolution-Decoupled Visual Geometry Transformer**
Abteen Arab, Guile Wu and Dongfeng Bai · Accepted to ICLR 2027

[Project page](https://abteen-arab.github.io/redt/) · [Technical report](https://arxiv.org/abs/2610.25517) · [BibTeX](https://abteen-arab.github.io/redt/#citation)

## Preview and publish

Run `python3 -m http.server 8765 --bind 127.0.0.1` from the repository root and open [the local preview](http://127.0.0.1:8765/). The site uses plain HTML, CSS and JavaScript. GitHub Pages serves the root of `main` at `/redt/`. Keep asset paths relative. The canonical and social preview URLs in `index.html` are absolute.

## Content and figures

- `index.html` contains the abstract, figures, benchmark tables and conference citation. The Technical Report button opens the arXiv PDF. The Paper button remains disabled pending a conference link.
- `static/css/index.css` styles the page and `static/css/figures.css` aligns the overview and comparison grids. The 1200 × 630 social card is `static/images/redt-preview.png`.
- `static/images/overview/` contains the truck views, reconstruction and plots. The 8.60 s forward pass and 61.14 GiB memory measurement describe that example.
- `static/images/comparisons/` contains the individual inputs, depth maps, camera pose plots and point clouds. Both scenes use the same method order of VGGT, VGGT-Ω, ZipMap and ReDT. The ETH3D camera plots follow that order in the source strip.
- The overview and both scene grids link to larger PNG exports. Refresh the matching PNG and WebP exports in `static/images/` when changing a figure.
- `static/js/index.js` handles citation copying and manual scene switching. Use the arrow keys, Home or End on the scene controls. Inside a comparison, scroll horizontally on narrow screens. Both scenes remain available without JavaScript.

The nine benchmark tables retain the reported Chamfer distance and runtime precision. Speedup divides VGGT runtime by each method’s runtime in the same setting and rounds to two decimals. Bold marks the lowest distance or time, including ties. Blue shading marks ReDT variants.

## Attribution

The static comparison uses resized views DSC_0286, DSC_0288 and DSC_0290 from the [ETH3D Courtyard dataset](https://www.eth3d.net/datasets) by T. Schöps et al., CVPR 2017, under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The first view comes from the project slides. The other two come from the undistorted DSLR sequence.

Built with the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template), adapted from [Nerfies](https://nerfies.github.io/). Styling draws on [VGGT-Ω](https://vggt-omega.github.io/) and [VGGT-Prime](https://vggt-prime.github.io/). The website template is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Research figures retain their existing rights.

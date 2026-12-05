# Repository notes

- This is a plain static GitHub Pages site: `index.html` is the homepage and `CNAME` sets `www.tapestryd.com`. There is no build pipeline or test runner. Preview from the repository root with `python3 -m http.server 8000`.
- The homepage is only `img/atomeq_symbol_logo_white.png` and an animated “TapestryD” wordmark on charcoal. `index.html` loads the original BebasNeue font, `css/animate.css`, and jQuery + Lettering + Textillate to reproduce the old per-letter `fadeInRight` / `fadeOutLeft` effect; the blue D animates after the last letter via animation events. Do not load `js/main.js`: it also initializes the obsolete map and other page features. Other `css/` and `js/` files are legacy assets, not homepage dependencies.
- `thanks.html` is a leftover form confirmation page that redirects to an unrelated old domain; the homepage has no form or submission backend.

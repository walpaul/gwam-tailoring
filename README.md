# GWAM Tailoring website

Source for https://gwamtailoring.com, hosted on GitHub Pages from the root of the `main` branch.
GWAM Tailoring is part of GWAM (https://gwamholdingstz.com).

- `index.html`: the English page (styles and scripts are inside it)
- `sw.html`: the Swahili page. It is generated, so don't edit it by hand. After changing
  `index.html`, add any new English text and its Swahili to `_tools/sw.json`, then run
  `python3 _tools/build_sw.py`. The script lists any text that still has no translation.
- `images/`: photos, resized for the web with location data removed
- `CNAME`: the custom domain for GitHub Pages

All WhatsApp buttons go to the shop number (`SHOP` near the bottom of `index.html`).

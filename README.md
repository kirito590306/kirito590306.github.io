# Erkun Zhang — Academic Homepage

Personal academic homepage of Erkun Zhang (张二坤), built from the
[Luka Homepage Template](https://github.com/wzsyyh/luka-homepage-template) by Yuheng Yang (MIT License).

Live site: https://kirito590306.github.io/

## Structure

```text
.
├── index.html                    # the homepage (single page)
├── assets
│   ├── css/theme-luka.css        # template styles + personal additions at the end
│   ├── cv/Erkun_Zhang_CV.pdf     # Chinese resume PDF (linked from the CV buttons)
│   ├── img/                      # avatar, HENAU seal, TaxoSeg figure, favicon
│   ├── js/                       # theme toggle, mobile viewport fix
│   └── TaxoSeg.bib               # BibTeX for the TaxoSeg paper
└── LICENSE.md                    # MIT License of the template
```

## Editing

- Content lives in `index.html`; colors, fonts and spacing are CSS variables at the top of `assets/css/theme-luka.css`.
- Page sections: About, News & Highlights, Experience (cattle + pig projects, the core), Research Interests, Publications, Education, Awards, Friends. The Experience role cards use `.exp-role*` classes appended to `theme-luka.css`.
- The page is bilingual (English / 中文). The `I18N` dictionary near the bottom of `index.html` holds both language versions of every string; the nav button switches language and saves the choice in `localStorage('lang')`.
- The Friends section is `#friends` in `index.html`; the card styles are at the bottom of `theme-luka.css`.
- The cattle project gallery is `.exp-gallery` inside the Haoyue Experience card (9 webp figures under `assets/img/haoyue-*`, click to open the lightbox); captions live in `gal_*` keys of the I18N dictionary.
- Layout is 1320px wide with a 300px fixed sidebar (breakpoint 1180px).
- Replace `assets/cv/Erkun_Zhang_CV.pdf` and the avatar to update the CV and photo.

## Deploy

GitHub Pages, branch `main`, folder `/ (root)`. No build step.

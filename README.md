# ericlindsey.github.io

Eric Lindsey's personal research website (planetmechanic.net), moved from Wix
to GitHub Pages in December 2026. It is plain static HTML and CSS: no build
step, no JavaScript, no Jekyll (`.nojekyll` turns Jekyll off).

## Layout

```
index.html                  Home
about/index.html            About the team
research/index.html         Research
teaching-engagement/        Teaching
tutorials-and-code/         Code & Tutorials
installing-gamit-globk/     GAMIT/GLOBK installation guide
gamit-globk-tutorial/       GAMIT/GLOBK tutorial
code/                       Older "Code" page (not in the menu, kept for old links)
404.html                    Page-not-found
css/site.css                All styling
images/                     Photos and figures (header.jpg is the banner)
```

Each page sits in a folder with the same name as its Wix URL, so old links such
as `planetmechanic.net/about` keep working once the domain points here.

## Editing

Open the page's `index.html` and edit the text between `<main>` and `</main>`.
The header, menu and footer are repeated in every page, so a change to them
(for example a new menu item) has to be made in each file.

Side-by-side text and pictures use:

```html
<div class="row">
  <div class="col" style="flex:60 1 0"> ...text... </div>
  <div class="col" style="flex:40 1 0"><figure><img src="/images/x.jpg" alt="..."></figure></div>
</div>
```

The numbers set the relative column widths; on phones the columns stack.

## Preview locally

```
python3 -m http.server 8000     # then open http://localhost:8000
```

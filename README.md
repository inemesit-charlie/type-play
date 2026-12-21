# Type Play

**A free font maker for everyone.** Type Play turns your SVG letter drawings into real, installable fonts, right in your browser. There are no licences, no subscriptions and no sign-up. Your files never leave your computer, and the fonts you make are 100% yours.

It's made for type designers who are starting out and can't pay for expensive font software.

## What it does

- **Bring your letters in any way you work:**
  - **SVG files**, one at a time with a guided "Next up" queue, or a whole folder at once (`A.svg`, `a-lower.svg`, `uni0041.svg`, `exclam.svg`…)
  - **PNG / JPG images** of single letters, traced into smooth vector outlines automatically
  - **A hand-drawn template**: download a printable PDF grid, draw on paper or in Procreate, then upload a photo or scan. Type Play finds the page, straightens it, cuts out every box and traces each letter onto the right baseline
  - **Font files (OTF, TTF, WOFF)**, for example a font made in Calligraphr, with metrics, names and kerning brought in
- **Vector mode**: edit every point, handle and curve of any letter, add or delete points, switch corners and smooth curves, draw new shapes with the pen, flip, and set spacing, all with undo
- **Prepares your outlines for a font automatically**: flips SVG coordinates into font coordinates, fixes outline directions so holes in letters work, scales every letter to one size and sets one shared baseline
- **Checks your files** for strokes, live text and pasted images, the usual reasons SVG-to-font tools fail
- **Spacing and kerning** with a live preview in your real font
- **Multilingual sets**: Western European, West African (Yoruba, Igbo, Hausa), Central European, Vietnamese, Greek and Cyrillic, with accented letters built automatically from your accent marks
- **Capitals-only mode** for all-caps fonts
- **Variable fonts** with Weight, Width, Slant, Grade, Roundness and Optical size sliders that work in Figma, Adobe apps and browsers
- **Exports a complete font pack**: OTF, TTF, WOFF, a variable TTF, CSS, a specimen page, install instructions, a license file and your project source

## Hosting

Type Play is one `index.html` file with no build step and no server. It works on any static host: GitHub Pages, Netlify, Vercel or Cloudflare Pages.

### GitHub Pages
1. Push these files to a public repository.
2. Go to **Settings › Pages**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`.
3. To use your own domain, add it under **Settings › Pages › Custom domain**, then point your DNS at GitHub Pages.

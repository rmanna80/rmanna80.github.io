# Ryan Manna — personal website

My portfolio, told as a scroll-driven 3D story: a particle portrait on a turntable, chapter titles that rotate in, and particles that reshape into an object for each part of my work.

Everything is in `index.html`, with `three.min.js` (three.js r128) beside it and `og.png` as the link-preview image. There is no build step. The page also prints cleanly as a plain text version.

## Chapters

Each chapter has its own link, for example `/#aegis` opens on AEGIS ONE.

| Link | Chapter |
| --- | --- |
| `/#intro` | Intro |
| `/#elon` | Elon soccer and degrees |
| `/#police` | Burlington Police Department |
| `/#angel` | Angel |
| `/#comeback` | Comeback Technologies |
| `/#sentorin` | Sentorin |
| `/#aegis` | AEGIS ONE |
| `/#research` | ORBIT Live and UEIC |
| `/#skills` | Skills and how I work |
| `/#now` | Now and contact |

## Editing

Chapter text lives in the `<section class="ch">` blocks. Each section's `data-shape` picks its particle object, `data-title` sets the 3D title on the turntable and `data-mode` sets the dark or light page.

## Hosting

Served by GitHub Pages from the `main` branch.

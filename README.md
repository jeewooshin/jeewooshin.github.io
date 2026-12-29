# Jeewoo Shin's website

Plain HTML and one stylesheet. Nothing to install or build. Open `index.html` in a browser to view it.

| File | What it holds |
| --- | --- |
| `index.html` | Bio, photo, publications, current teaching |
| `research.html` | Publications, work in progress, research projects |
| `teaching.html` | Courses and guest lectures |
| `cv.html` | Employment, education, talks, awards, service, skills |
| `style.css` | Colors and layout (colors are at the top) |

## Update it

- To add a publication or course, copy one `<li>…</li>` block and edit it. Publications and current courses also appear on `index.html`.
- To add an abstract that opens on click, paste this under the journal line:
  `<details><summary>Abstract</summary><p>Text of the abstract.</p></details>`

## Put it online with GitHub Pages

1. Create a public repository named `YOUR-USERNAME.github.io`.
2. Upload everything inside this folder, keeping `index.html` at the top level.
3. In Settings > Pages, deploy from the `main` branch, root folder.

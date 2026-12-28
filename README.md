# Chenweihao-quant.github.io

Personal homepage: <https://Chenweihao-quant.github.io>

Pure static HTML/CSS/JS — no build step. Edit `index.html` to change content.

## Local preview

```bash
cd ~/Desktop/personal-website/site
python3 -m http.server 8765
# open http://localhost:8765/
```

## Deploy (GitHub Pages)

```bash
gh repo create Chenweihao-quant/Chenweihao-quant.github.io --public --source=. --remote=origin --push
# then: repo → Settings → Pages → Source: Deploy from a branch → main / (root)
```

The site is then live at <https://Chenweihao-quant.github.io>.

## Files

| path | what |
|---|---|
| `index.html` | all page content |
| `assets/css/site.css` | styles (light + dark palettes in `:root` at the top) |
| `assets/js/theme.js` | light/dark toggle (remembered in localStorage) |
| `assets/img/avatar.svg` | placeholder avatar — replace with a photo (`assets/img/avatar.jpg`) |
| `assets/cv/Weihao_Chen_CV.pdf` | the CV behind the "Download my CV" button (Nov 2026 version) |

## Design notes

- Base layout / sections: Luka Homepage Template (<https://github.com/wzsyyh/luka-homepage-template>, MIT).
- Palette + centered avatar + timeline: after Jun Cen's homepage (<https://cen-jun.com/>).
- Experience is a two-column zigzag timeline around a central spine with org logos (`assets/img/logos/`):
  left and right entries stack independently (floats), the right column is offset 120px so the
  two columns interleave; all 9 entries are shown (no "Show more"); collapses to one chronological
  column under 720px.
- Logos: SUSTech, NTU, Huatai, CICC, Oxford, ETH, Stanford are real logos; Fuguo / PACE / Zhi Xing
  Lyuan are monogram placeholders (`fuguo.svg`, `pace.svg`, `zhixing.svg`) — drop in real ones to replace.
- No Publications section (there are none yet) — Projects takes its place.

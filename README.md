# Skills Balance Wheel

A small, single-page tool for students: add the skills from your vacancy analysis, rate how well you meet each one from 1 to 10, and download the finished wheel as an image (PNG).

Everything runs in the browser. No server, no account, nothing is uploaded.

## How students use it

1. Optionally type a **title** (for example the target role).
2. Choose the **number of sections** (3 to 12) with the − / + buttons.
3. For each section: type the skill name, pick a **colour**, and set the **rating** with the slider.
   You can also **click or drag on the wheel itself** to set a rating (on a phone: tap).
4. Each section fills up to its rating; the outer ring is 10.
5. Press **Download image (PNG)**.

Skill names can be in any language (Russian, Kyrgyz, English...). The wheel is saved in the browser, so it is still there after a reload.

## Deploy

It is a static site: `index.html` is the whole app.

**GitHub Pages**

1. Create a repository and upload `index.html`, `.nojekyll` and `README.md` to the root.
2. Settings -> Pages -> Source: *Deploy from a branch* -> `main` / `(root)` -> Save.
3. After a minute the tool is live at `https://<username>.github.io/<repository>/`.

Any other static host (Netlify, Cloudflare Pages, a school web server) works the same way: just serve `index.html`.

## Change the limits

At the top of the script in `index.html`: `MIN` and `MAX` set the allowed number of sections, and `PALETTE` holds the default colours.

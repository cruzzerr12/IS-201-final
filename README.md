# Cruz Ricks | IS 201 portfolio

A static personal portfolio, HTML résumé, outdoor recreation page, and original football receiver game. It uses relative paths and runs without a backend or build command.

## Project files

- `index.html`, `about.html`, and `resume.html` use the Clean Blog theme and its Bootstrap grid and mobile menu.
- `css/styles.css` is the original theme stylesheet. `css/portfolio.css` adds the portfolio palette, layout details, and résumé print styles.
- `js/bootstrap.bundle.min.js` is the matching Bootstrap 5.2.3 bundle. The template’s original `js/scripts.js` is retained.
- `scratch.html` and `css/scratch.css` contain the independent outdoors page. The numbered activity categories are an ordered list with a separate unordered list inside each category.
- `app.html` contains the football game’s HTML, CSS, Canvas graphics, and JavaScript.
- `assets/img/` contains local destination photographs. Credits and licenses appear next to the photos or in the page footer.

## Preview and test locally

With Python 3 installed, open a terminal in the directory that contains `index.html` and run:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000/` and use **Outdoors** to open Beyond the Trail or **Game** to open Gridiron Challenge. The outdoors page also links to the standalone game. VS Code Live Server is another option. Use HTTP so the external embeds can receive a normal referrer.

- At desktop and phone widths, open the professional navigation and follow all links. Open the résumé’s print preview.
- On the scratch page, try each section link and Back to Top. Play the YouTube video and interact with a mark in the Tableau dashboard. Both embeds need internet access.
- In the game, select a route and difficulty, start, move, throw, and time a catch. Test an incomplete pass, a tackle, a touchdown, pause/resume, restart, and the end of the match. Reload to check that the high score persists. Test the directional pad and pass/catch button on a touchscreen.

## Publish on GitHub Pages

1. Create a GitHub repository for the project. In the repository, choose **Add file → Upload files** or push from a local clone. Put `index.html` at the repository root and preserve the `css/`, `js/`, and `assets/` folders.
2. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and save.
3. After the Pages job succeeds, use **Visit site** in Pages settings. A typical project address is `https://USERNAME.github.io/REPOSITORY/`. Open `scratch.html` and `app.html` by appending those filenames to that address.
4. To update the published site, commit and push changes to the publishing branch. Wait for the Pages workflow, refresh the site, and retest the two embeds.
5. Review the public content before publishing. The portfolio intentionally excludes contact information.

[GitHub Pages publishing source instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

### If the published site looks unstyled

In the branch and folder selected in Settings → Pages, confirm that index.html sits alongside the css, js, and assets folders. On the GitHub Code tab, the CSS files should appear inside css with exactly these names: styles.css, portfolio.css, and scratch.css.

Open the published site through Settings → Pages → Visit site. From the published homepage address, append css/portfolio.css. If GitHub returns a 404, upload the missing css folder to the configured publishing branch and folder. Wait for the Pages deployment to finish, then refresh the homepage.

## How the custom features work

- The outdoors page uses section IDs as anchor targets. CSS Grid arranges activities and destinations, then adapts to available width. The video wrapper uses a 16:9 aspect ratio.
- The `tableau-viz` element loads Kinsey N. Miller’s published dashboard through Tableau’s Embedding API v3. Its rendering and interactions come from the original Tableau workbook. The author published a fixed-size dashboard. The outer container scrolls horizontally on narrow screens to keep every chart and control reachable. The original view is linked below it.
- The game advances using `requestAnimationFrame`. Keyboard and pointer controls update movement, the selected route supplies the target, and the game checks distance and timing for catches and tackles. A local high score is stored per difficulty on browsers that allow local storage.

## AI assistance and your own changes

AI assisted with the first draft of the portfolio, outdoor page, styles, and game implementation. Personally review the résumé against your experience, rewrite the About and outdoor introductions in your own words, and make your own HTML and CSS edits in accordance with your course rules.

Three game improvements you can make yourself:

1. Design your own route in the route table and adjust its break point and catch target.
2. Add a two-point conversion round with a shorter catch window after a touchdown.
3. Add a postgame breakdown of completions and perfect catches by route.

Clean Blog is by [Start Bootstrap](https://startbootstrap.com/theme/clean-blog) under the [MIT license](https://github.com/StartBootstrap/startbootstrap-clean-blog/blob/master/LICENSE). Original license headers are preserved.

# Changelog

## v2.1.3 · 2026-12-20

* No functional change. The release routine is updated for the automatic dependency merges.

## v2.1.2 · 2026-12-19 · [a994dc6](https://github.com/mkuehne-git/climate-helix/commit/a994dc6)

* Minor and patch updates of the dependencies are now merged automatically once the checks pass. No functional change.

## v2.1.1 · 2026-12-19 · [4b15281](https://github.com/mkuehne-git/climate-helix/commit/4b15281)

* Update three.js (0.187), the build and test tools (Vite 8.4, vite-plugin-pwa 2, Vitest 5.1, happy-dom 21, Playwright 1.66) and the packages they use, which closes the open security advisories that have a fix. No functional change.

## v2.1.0 · 2026-09-27 · [23ba7cd](https://github.com/mkuehne-git/climate-helix/commit/23ba7cd)

Climate Helix 2.1 uses less battery and starts faster, and it fixes how the helix shows some months.

* **Less battery:** the 3D view is drawn again only when something changes - you turn it, the helix grows or is rebuilt, the window or theme changes - and not at all while the Charts or Diff view covers it. Before, it was redrawn at the display's full frame rate all the time, which kept phones busy even while nothing moved.
* **Faster start:** the code for screen captures and the imprint loads when first used, and the helix is built once at startup instead of twice.
* **Stable memory:** changing settings no longer uses more and more graphics memory, which could eventually stop the 3D view on phones.
* **Correct months:** months with a temperature anomaly of exactly 0.00 °C are back in the helix; before, every later month was drawn one step off around the circle.

Details in the entries v2.0.1 to v2.0.6 below.

## v2.0.6 · 2026-09-27 · [466a291](https://github.com/mkuehne-git/climate-helix/commit/466a291)

* Port the helix's tube geometry from JavaScript to TypeScript (`helix/HelixGeometry.ts`); it writes the vertex colors directly and drops two unused, broken methods. The geometry is the same as before.
* Split the 1,200-line `style.css` into one file per area (`src/css/`), imported in the same order. Two unused rules are gone. Screenshots of the app before and after the split are identical. No functional change.

## v2.0.5 · 2026-09-27 · [9fd4a27](https://github.com/mkuehne-git/climate-helix/commit/9fd4a27)

* The app uses less battery: the 3D view is only drawn again when something changed (the camera moved, the helix was rebuilt or animated, the window or theme changed), and not at all while the Charts or Diff view covers it. Before, it was drawn at the display's full frame rate all the time.
* The app starts faster: the code for screen captures and the imprint (about 270 kB) loads on first use instead of at startup, and the helix is built once at startup instead of twice.
* The snapshot buttons below the helix and in the Diff view tell screen readers which one is selected, and name the snapshot by its full date.

## v2.0.4 · 2026-09-27 · [a358868](https://github.com/mkuehne-git/climate-helix/commit/a358868)

* Restructure the larger modules: the 3D view moves from `main.ts` into its own class (`helix/HelixScene.ts`), the Charts and Diff views share a base class (`charts/ChartScene.ts`) instead of duplicated code, and `Settings.ts` is split into the snapshot list (`data/datasets.ts`), the setting values (`settings/settingsValues.ts`) and the building of the settings panel (`settings/settingsSections.ts`). No functional change.

## v2.0.3 · 2026-09-27 · [6c9b408](https://github.com/mkuehne-git/climate-helix/commit/6c9b408)

* Group the source files in `src/` into folders by area: `data/`, `helix/`, `charts/`, `settings/`, `ui/`, `changelog/`, `imprint/`, and the info panels in `i18n/info/`. The README screenshots move from `src/images/` to `docs/images/`. No functional change.

## v2.0.2 · 2026-09-27 · [2a91a05](https://github.com/mkuehne-git/climate-helix/commit/2a91a05)

* Check the TypeScript types: `npm run typecheck` (TypeScript 7, `tsconfig.json`) runs locally and in the CI workflow, since the build itself does not check types. It found three small errors, now fixed. No functional change.

## v2.0.1 · 2026-09-27 · [715135d](https://github.com/mkuehne-git/climate-helix/commit/715135d)

* Fix months with a temperature anomaly of exactly 0.00 °C missing from the helix: each one moved every later month one step around the circle, so from 1881 on many months sat at the wrong place, and the helix ended a year too low. Depending on the snapshot and region, 10 to 18 months were affected.
* Fix the app using more and more graphics memory while settings change: every redraw of the helix, many per second while a slider moves, kept the old one in memory. On phones this could eventually stop the 3D view.
* Give the Diff charts two more line colors, so that a fourth and fifth data snapshot will each get a color of their own instead of repeating the first ones.

## v2.0.0 · 2026-09-27 · [7c75a25](https://github.com/mkuehne-git/climate-helix/commit/7c75a25)

Climate Helix 2.0 has new settings. The gear icon in the upper right corner opens them as a panel on the right side of the window, or full screen on a phone. Sections that open with a click hold the settings: **Data** (snapshot and region), **View** (legend and colors), **Animation**, **Screen capture** and, closed by default, **Advanced** (the helix's mesh and navigation). A footer that stays in view holds the language, the update check, the imprint, Restore defaults and the changelog. The controls are larger, work with touch, mouse and keyboard, follow the light and dark theme, and are available in English and German.

* Revise the README for the new settings: a Settings section with a picture of the panel on a phone, updated descriptions, and all screenshots retaken.

## v1.4.0 · 2026-09-27 · [3910a07](https://github.com/mkuehne-git/climate-helix/commit/3910a07)

* Remove the **Year range** switch from the View settings, which hid the year slider and the snapshot buttons below the helix: they are always shown now.
* The **Advanced** section of the settings has ordinary controls too, like the rest of the panel: Wireframe and Faces as switches, and sliders for the monthly and radius segments and the radius factor. The app no longer uses lil-gui.
* Move the Navigation settings (Inertia, Rotation speed) from View to Advanced.
* Fix the short message after Check for updates, such as "No update available.", being dark text on a dark background in the light theme: it now shows in the theme's inverted colors.
* Fix the checkboxes and sliders in the settings looking different in the light and the dark theme: unchecked checkboxes were dark in the light theme while the system was set to dark, and the sliders' filled part changed color with the theme. Checkboxes, sliders and other built-in controls now follow the app's theme, and the sliders look like the year slider below the helix.

## v1.3.0 · 2026-09-27 · [1cfa0b0](https://github.com/mkuehne-git/climate-helix/commit/1cfa0b0)

* Rebuild the settings in the settings panel as collapsible sections with ordinary controls: **Data** (snapshot and region as buttons), **View** (year range slider, legend, colors, navigation), **Animation** and **Screen capture** (what to capture, and a button to save the image). They are larger and easier to use by touch and keyboard, follow the light and dark theme, and show a value changed elsewhere, such as the snapshot picked below the helix.
* The mesh parameters of the helix (wireframe, faces, segments, radius factor) move to a collapsed **Advanced** section.
* A screen capture of the whole page no longer includes the settings panel.

## v1.2.0 · 2026-09-27 · [d7d1a4c](https://github.com/mkuehne-git/climate-helix/commit/d7d1a4c)

* The settings open as a panel on the right side of the window, full screen on phones, with a header and a footer that stays in view. The footer holds Language, Check for updates, Imprint and Restore defaults, now as ordinary buttons, and the version with a link to the changelog, since the panel covers the version label. The settings themselves still look as before; the next versions rebuild them.
* The `h` key opens and closes the settings panel, and Escape closes it.

## v1.1.1 · 2026-09-27 · [d3415d4](https://github.com/mkuehne-git/climate-helix/commit/d3415d4)

* Fix the X button of the changelog and What's new sitting to the right of the center: it is now exactly where the info button is, like the imprint's.
* Make the icon buttons (Play/Pause, info, settings, theme and the X buttons) usable with the keyboard and screen readers: Tab reaches them, Enter or Space presses them, and each has a name in English and German that follows its state, such as "Play" and "Pause".

## v1.1.0 · 2026-09-27 · [23879e0](https://github.com/mkuehne-git/climate-helix/commit/23879e0)

* The app is now available in German. It follows your browser's language, and the new **Language** setting near the bottom of the settings panel chooses English or Deutsch explicitly, or returns to Automatic; changing it reloads the app. In German, the settings, titles, info panels, charts and dialogs are translated, and numbers and months are written the German way ("+1,50 °C", "März"). The changelog and What's new stay English.
* Fix the sign of the y-axis labels in the charts being cut off at the left edge.

## v1.0.3 · 2026-09-26 · [6c186f1](https://github.com/mkuehne-git/climate-helix/commit/6c186f1)

* Prepare the app for more languages, step 1 of the localization plan in the roadmap: all user-visible text of the app moves into an English message catalog (`src/i18n/`), and numbers, temperatures and month names are formatted in one place. Charts remember hidden series by an identifier instead of their label, and the helix title comes from the catalog instead of the data file. No functional change.
* Fix the end-to-end test of What's new, which expected the current version on top even when that version has no functional change and is left out.

## v1.0.2 · 2026-09-26 · [3223cb5](https://github.com/mkuehne-git/climate-helix/commit/3223cb5)

* Add a plan for localizing the app in English and German to the roadmap: what has to be translated, how the language is chosen, and the steps. No functional change.

## v1.0.1 · 2026-09-26 · [1bfb76a](https://github.com/mkuehne-git/climate-helix/commit/1bfb76a)

* Note in the roadmap that the lil-gui settings panel stays for now, and how a native settings panel could replace it for the app's users in a later major version. No functional change.

## v1.0.0 · 2026-09-26 · [cf66225](https://github.com/mkuehne-git/climate-helix/commit/cf66225)

Climate Helix 1.0. The app shows NASA GISS temperature anomalies from 1880 to August 2026 as a 3D helix for the globe and both hemispheres, from three data snapshots. You can narrow the years, add a legend, let the helix grow month by month, and compare the snapshots in the Charts and Diff views. It remembers your settings, can be installed and works offline. After an update, it shows what's new, and the version number in the lower right corner opens the full changelog.

* Revise the README: new screenshots in the light theme (one of What's new), a section on What's new and the changelog, a Development section with the npm scripts, and corrected outdated statements about the data retrieval, the settings menus and the CI workflow.
* Retake the README screenshots with a script, `npm run screenshots`, instead of by hand.

## v0.13.0 · 2026-09-26 · [326a0c7](https://github.com/mkuehne-git/climate-helix/commit/326a0c7)

* Show what's new after an update: the first time the app opens in a new version, it lists the changes since the version used last (without test- and docs-only versions), with a button to show the full changelog. It closes like the changelog, and Play on start waits until it is closed. New visitors don't see it, and ***Restore defaults*** does not bring it back.

## v0.12.0 · 2026-09-26 · [b2b0f2b](https://github.com/mkuehne-git/climate-helix/commit/b2b0f2b)

* Click the version label in the lower right corner to see the changelog. It closes like the imprint: with the X button or Escape.
* Every changelog entry now shows its commit date and links to its commit on GitHub. The newest entry gets its commit with the next version; until then, the app's build adds it.

## v0.11.1 · 2026-09-26 · [133fc63](https://github.com/mkuehne-git/climate-helix/commit/133fc63)

* Fix the helix rotating in only two directions: since v0.6.2 stood it upright, it could spin around its own axis and tilt, but not turn end over end or upside down. The camera now uses trackball controls, which rotate the helix freely in every direction. A double-click on the helix returns to the initial view.
* Add a ***View > Navigation*** section to the settings: **Rotation speed** (default 3, close to the speed before; the trackball's own speed felt about five times slower) and **Inertia** (on by default; with it off, the helix stops turning as soon as the pointer stops, instead of coasting for a moment).
* Correct the README's Keyboard section: screen capture is Alt+S, not Ctrl+#, and the table now lists the A/S/D drag modifiers and the double-click.

## v0.11.0 · 2026-09-26 · [1e6c74d](https://github.com/mkuehne-git/climate-helix/commit/1e6c74d)

* Remember the settings and application state across reloads: dataset, region, year range, the View and Animation settings, changed helix colors, the theme once switched (until then it follows the system), the active view, the camera angle and zoom, the Diff view's baseline, and the chart checkboxes. When a newer data snapshot ships, the app opens on it instead of the snapshot chosen before. The Animation settings remembered by v0.10.0 are carried over.
* Add ***Restore defaults*** to the settings panel: after a confirmation, it forgets all remembered settings and reloads the app.

## v0.10.0 · 2026-09-26 · [48d1087](https://github.com/mkuehne-git/climate-helix/commit/48d1087)

* Add a creation animation to the Helix view: a Play/Pause button in the top-left corner grows the helix month by month from the first selected year, with the month it has reached shown below the title. Changing the year range, dataset, region or another setting shows the complete helix again; switching the theme does not interrupt it, and leaving the Helix view pauses it. With the system's reduced-motion preference, Play shows the complete helix at once.
* Add an ***Animation*** section to the settings: Duration (seconds for the dataset's full year span, default 10), Loop, and Play on start (plays once when the app opens, even with Loop on). The app remembers these three settings across reloads.

## v0.9.9 · 2026-09-26 · [5f9f6c6](https://github.com/mkuehne-git/climate-helix/commit/5f9f6c6)

* Drop the dataset-morph animation from the roadmap: revisions between snapshots are mostly random fluctuations of about ±0.01 °C, which the Diff charts already show precisely. The creation animation stays planned. No functional change.

## v0.9.8 · 2026-09-25 · [942a969](https://github.com/mkuehne-git/climate-helix/commit/942a969)

* Fix a click on the imprint's X button being lost right after resizing the window: the button now closes the imprint on the click itself instead of after its click animation, and closing cancels a pending resize redraw.
* Move local development to Node 24 LTS: `.nvmrc` selects it for `nvm use`, and `engines` in `package.json` states the minimum (Node 22.12, required by Vitest 5).
* Correct the README's outdated data range and snapshot dates.

## v0.9.7 · 2026-09-25 · [f278c6f](https://github.com/mkuehne-git/climate-helix/commit/f278c6f)

* Update the CI workflow's `actions/checkout` and `actions/setup-node` from v4 to v7, which run on Node 24 (v4 ran on the deprecated Node 20 and caused a warning), and let Dependabot keep the workflow's GitHub Actions up to date. No functional change.

## v0.9.6 · 2026-09-25 · [58870f1](https://github.com/mkuehne-git/climate-helix/commit/58870f1)

* Add a CI workflow (phase 4 of `TESTING.md`) that runs the unit tests and a production build on Node 24 for every push to `main` and every pull request. It replaces the dependency-only validation on Node 20 and does not deploy; deployment stays a manual `deploy.sh` run. Dependabot now groups the test tools. No functional change.

## v0.9.5 · 2026-09-25 · [17cd244](https://github.com/mkuehne-git/climate-helix/commit/17cd244)

* Add two project skills for Claude Code in `.claude/skills/`: `release` (version, changelog, validation and approval before each commit) and `data-update` (adding a new NASA GISS snapshot). `CLAUDE.md` points to them and now describes how snapshots are registered in `Settings.ts`. No functional change.

## v0.9.4 · 2026-09-25 · [44b55fb](https://github.com/mkuehne-git/climate-helix/commit/44b55fb)

* Fix Escape not closing the imprint after opening it from the settings panel: the settings panel (lil-gui) stops key events, and the Imprint button keeps the focus. The imprint now listens for Escape before that.
* Add Playwright end-to-end tests in Chromium and Firefox (`npm run test:e2e`, local only), phase 3 of `TESTING.md`: app start without console errors, dataset and region switching, theme switcher, info panel, service worker, the shared year range and reset across views, and the imprint at desktop and phone size. Test builds (`VITE_E2E=true`) use a lighter helix mesh.

## v0.9.3 · 2026-09-25 · [362127e](https://github.com/mkuehne-git/climate-helix/commit/362127e)

* Add component tests (phase 2 of `TESTING.md`) with happy-dom: the year range slider and its reset button, chart zoom, y-axis fitting and legend toggles, the imprint's close button, Escape and resize handling, and the helix geometry. Regression tests cover the v0.8.4 month ticks and the v0.8.6 helix height and imprint fixes. No functional change.

## v0.9.2 · 2026-09-25 · [7e7e59b](https://github.com/mkuehne-git/climate-helix/commit/7e7e59b)

* Add unit tests with Vitest (`npm test`), phase 1 of `TESTING.md`: the GISS parser against every bundled snapshot and region, the chart tick and moving-average math, and the shared year range logic, including regression tests for earlier fixes. To make this testable, the chart math moves from `ChartControl.ts` to `chartMath.ts`, and the year range logic from `Settings` to a new `YearRange` class. No functional change.
* Note in `CLAUDE.md` that Node.js must move to a stable LTS release (locally Node 23, in CI Node 20), which Vitest 5 and the current npm already require.

## v0.9.1 · 2026-09-25 · [8581af8](https://github.com/mkuehne-git/climate-helix/commit/8581af8)

* Add `TESTING.md`, the plan for automated tests: Vitest unit and component tests (also in CI) and local Playwright end-to-end tests in Chromium and Firefox. No functional change.

## v0.9.0 · 2026-09-25 · [089c554](https://github.com/mkuehne-git/climate-helix/commit/089c554)

* Add the year range slider to the Charts scene: it zooms the x-axis of all snapshot charts at once, and each chart's y-axis fits the years in view.
* Share the year range between the Helix, Charts and Diff views: a view you switch to picks up the range last chosen on any view's slider. The helix clamps it to the selected dataset's years but keeps the original range, so switching to a shorter dataset and back (or to a chart view and back) restores it.
* Add a small reset (X) button to the right of every year range slider. It shows all years again, for the shared range too, and is dimmed while all years are already shown.

## v0.8.6 · 2026-09-25 · [35a0697](https://github.com/mkuehne-git/climate-helix/commit/35a0697)

* Restore the earlier helix behavior for the year range slider: the selected years stretch to the full helix height again instead of shrinking the helix along the z-axis. This reverts the v0.6.5 z-scaling against the longest dataset's span, so shorter datasets also fill the full height again.
* Fix the imprint being impossible to close: the info button (and the scene switcher, settings and version label) were drawn on top of it, covering its Close button. The imprint now covers them all, and its Close button at the end of the page is replaced by an X button fixed at the info button's position, so it can be closed without scrolling down. Escape still closes it too.

## v0.8.5 · 2026-09-23 · [9cdfdf8](https://github.com/mkuehne-git/climate-helix/commit/9cdfdf8)

* Document a possible future hardening of the imprint's text source in the roadmap (serving it on demand from a Turnstile-gated Cloudflare Worker instead of bundling it encrypted). No functional change.

## v0.8.4 · 2026-09-23 · [d36d613](https://github.com/mkuehne-git/climate-helix/commit/d36d613)

* Fix the x-axis of monthly charts having almost no labels when zoomed in: below about one tick per year, the Diff charts now use month-aligned ticks (every 1, 2, 3 or 6 months, January showing the year, other months their abbreviation) instead of only whole years.

## v0.8.3 · 2026-09-23 · [79bd299](https://github.com/mkuehne-git/climate-helix/commit/79bd299)

* Fix the failing "Dependency validation" CI build (and with it every Dependabot PR check): the gitignored, private `src/imprint-gen.js` is bundled through a static import since the v0.5.5 GitHub Pages fix, so CI now writes a stub module before building. The stub only lets the import resolve - the CI build is never deployed, and local/deploy builds still fail loudly when the real imprint file is missing.

## v0.8.2 · 2026-09-23 · [764b213](https://github.com/mkuehne-git/climate-helix/commit/764b213)

* Make the chart lines thinner (raw lines 1.5px, or 1px while a moving average is overlaid; moving-average lines 1.75px) so the dense monthly Diff charts read more clearly.
* Remove the Auto-scale checkbox from the Diff charts, since toggling it barely changed anything; the y-axis now always auto-scales to the checked legend lines and the years in view. `ChartControl` applies `autoScaleDefault` even when the checkbox isn't shown.

## v0.8.1 · 2026-09-23 · [26f19d3](https://github.com/mkuehne-git/climate-helix/commit/26f19d3)

* Fix the scene-switcher tooltips staying on screen for a long time on touch devices: hover styling now applies only on devices that can hover, since touch browsers keep `:hover` on the last tapped button.
* Sync the root version in `package-lock.json` with `package.json` (it had been stale at 0.4.4).

## v0.8.0 · 2026-09-23 · [96d14ac](https://github.com/mkuehne-git/climate-helix/commit/96d14ac)

* Add a year range slider to the Diff scene that zooms the x-axis of all charts at once. The y-axis refits to the years in view when Auto-scale is on, and the zoom is kept when the baseline changes. `YearRangeSlider` no longer depends on `Settings` (the Helix passes its own range in), and `ChartControl` gained `setXDomain` and now clips lines to the plot area.
* The Diff scene's baseline buttons now show only the year, matching the Helix dataset selector (the full date is in the tooltip).
* Shorten chart titles: "2024-10-22 snapshot" in the Charts scene and "Global - baseline 2024-10-22" in the Diff scene.
* Decorate the Diff scene icon with a small delta badge on the chart glyph.
* Move the scene-switcher buttons closer together so they no longer overlap the info button's tap area on phones.
* Fix the black border around the Imprint and Check for updates buttons in the Settings menu in light mode.

## v0.7.2 · 2026-09-23 · [d3eed8c](https://github.com/mkuehne-git/climate-helix/commit/d3eed8c)

* Vertically center the scene-switcher icons on the info button instead of on the bottom edge, without moving the info button itself.

## v0.7.1 · 2026-09-23 · [c06ae8d](https://github.com/mkuehne-git/climate-helix/commit/c06ae8d)

* Add a link to download the GISS CSV data to the Charts and Diff scenes' info panels, matching the one already in the Helix info panel.

## v0.7.0 · 2026-09-23 · [1417b77](https://github.com/mkuehne-git/climate-helix/commit/1417b77)

* Add a Charts scene: a time-series chart per dataset snapshot, all three regions (Global, Northern HS, Southern HS) overlaid, reachable via a new icon-button scene switcher alongside the Helix view.
* Add a Diff scene: pick a baseline snapshot and see how each other snapshot's monthly values differ from it, revealing that NASA revises historical data between snapshots rather than only appending new months. Includes a per-chart auto-scale toggle and a 12-month moving-average overlay.
* Add `ChartControl`, a reusable, dependency-free SVG line chart with gridlines, a legend with per-series show/hide checkboxes, and a hover crosshair/tooltip. Its viewBox tracks the container's real pixel width, so wider charts show more axis detail instead of just scaling up.
* Show scene-specific content in the info panel, and hide the helix-only snapshot/year controls while a chart scene is active; the settings panel (Screen capture, Imprint) stays available in every scene.
* Fix a race where clicking the info button and a scene button in quick succession could briefly show two scenes overlaid at different opacities: the scene switcher is now genuinely disabled while the info panel is open, and the info panel now dims each scene's own content instead of the scene container, so the always-rendering helix canvas can no longer bleed through it.

## v0.6.5 · 2026-09-22 · [2dfcaab](https://github.com/mkuehne-git/climate-helix/commit/2dfcaab)

* Scale the helix's z-axis (years) against the full span of the longest available dataset instead of the active dataset's own span, so a given calendar year renders at the same z position regardless of which dataset (or default full-range selection) is shown. Datasets shorter than the longest one now render proportionally shorter rather than being stretched to fill the full configured height. Prep work for future dataset-morph animations.

## v0.6.4 · 2026-09-22 · [87f4d5c](https://github.com/mkuehne-git/climate-helix/commit/87f4d5c)

* Replace the runtime `fetch()` of `public/assets/info.html` (and the version-query workaround added in v0.6.3) with a static `?raw` import of `src/info.html`. It's now bundled into the hashed JS chunk, so it cache-busts the same way the rest of the app already does, and the service worker has nothing left to mis-cache with `revision:null`.

## v0.6.3 · 2026-09-22 · [dc98bdc](https://github.com/mkuehne-git/climate-helix/commit/dc98bdc)

* Fix axis labels silently falling back to the default font on slower connections: canvas-drawn text needs the webfont file itself loaded before it's drawn, since (unlike CSS text) a canvas snapshot never redraws once the font arrives later. The font is now force-loaded before the scene is built.
* Fix the info panel's end date being stuck on a stale, pre-multi-dataset value ("October 2024") on installed PWAs. `assets/info.html` was being precached by the service worker with `revision:null`, which tells it the file is immutable and never needs to be re-fetched, so no update ever reached clients that had already cached it. The fetch now includes a version query so its URL changes with each release, the same way hashed JS/CSS chunks already do.

## v0.6.2 · 2026-09-22 · [e0cae2e](https://github.com/mkuehne-git/climate-helix/commit/e0cae2e)

* Enable the year, temperature, and month axes by default.
* Render axis labels in the same font used by the title, year slider, and dataset selector.
* Rotate the helix's initial orientation so the year axis renders vertically on the right side of the screen.
* Position each temperature ring's label exactly on its ring (relying on the existing Z offset for legibility) instead of padding it outward.
* Update the README screenshots to reflect the new default view.

## v0.6.1 · 2026-09-21 · [62565bd](https://github.com/mkuehne-git/climate-helix/commit/62565bd)

* Fix the info panel and helix title showing a mismatched end date for the 2024-10-22 dataset (labeled October, but the CSV's last actual value is September). The end date is now derived from the dataset itself instead of a hand-maintained string.

## v0.6.0 · 2026-09-21 · [4d14a2d](https://github.com/mkuehne-git/climate-helix/commit/4d14a2d)

* Add a "Colored rings" legend setting (on by default) that renders the temperature rings using the same cold/zero/warm gradient as the helix.
* Color the month axis ticks and labels to match the outermost temperature ring, and color each temperature ring's label to match its ring.
* Move temperature ring labels slightly below their rings for better separation.
* Update the legend screenshot in the README.

## v0.5.10 · 2026-09-20 · [ce3808e](https://github.com/mkuehne-git/climate-helix/commit/ce3808e)

* Document the dataset selector, year range slider, and legend in the README.
* Replace the README screenshot with a mobile, light-theme capture and add a second one showing the legend enabled.

## v0.5.9 · 2026-09-20 · [b90a8f5](https://github.com/mkuehne-git/climate-helix/commit/b90a8f5)

* Group the year range slider and dataset selector under one visibility control.
* Preserve selected years when switching datasets and keep the controls aligned on mobile.

## v0.5.8 · 2026-09-19 · [bd6d530](https://github.com/mkuehne-git/climate-helix/commit/bd6d530)

* Prepare the year range slider and configurable year ticks for release.

## v0.5.7 · 2026-09-19 · [bd6d530](https://github.com/mkuehne-git/climate-helix/commit/bd6d530)

* Add a dataset-aware year range slider for the helix.
* Keep helix diameter stable while changing the selected year range.
* Replace year-label interval configuration with an evenly distributed year tick count.
* Add an HTTP development-server fallback for browsers that reject the local HTTPS certificate.

## v0.5.6 · 2026-09-19 · [5705ea3](https://github.com/mkuehne-git/climate-helix/commit/5705ea3)

* Move the year axis closer to the helix on mobile-sized views.

## v0.5.5 · 2026-09-19 · [36f3a16](https://github.com/mkuehne-git/climate-helix/commit/36f3a16)

* Fix Imprint loading on GitHub Pages by bundling the local dynamic import.

## v0.5.4 · 2026-09-19 · [ca94db3](https://github.com/mkuehne-git/climate-helix/commit/ca94db3)

* Show Imprint content immediately on mobile and fall back to readable HTML if canvas rendering fails.

## v0.5.2 · 2026-09-19 · [19b51c0](https://github.com/mkuehne-git/climate-helix/commit/19b51c0)

* Keep the Imprint control reachable in the mobile Settings menu.
* Restore the Settings icon after closing the menu with the X icon.

## v0.5.1 · 2026-09-19 · [27a1dfd](https://github.com/mkuehne-git/climate-helix/commit/27a1dfd)

* Remove the obsolete Show year buttons setting now that year visibility is controlled from the Legend settings.

## v0.5.0 · 2026-09-19 · [0a390ea](https://github.com/mkuehne-git/climate-helix/commit/0a390ea)

* Add configurable year, temperature, and month axes with legend controls.
* Add configurable year-label spacing and temperature-ring count.
* Add plain HTTP development mode with `npm run dev:http`.
* Fix the lil-gui root control remaining visible alongside the Settings icon.

## v0.4.0 · 2026-09-16 · [01e65c0](https://github.com/mkuehne-git/climate-helix/commit/01e65c0)

* Add selectable NASA GISS data snapshots.
* Display the selected dataset end date in the info panel and helix title.

## v0.3.3 · 2025-05-24 · [0364e0e](https://github.com/mkuehne-git/climate-helix/commit/0364e0e)

* Bump `vite` 5.4.10 -> 6.3.5

## v0.3.2 · 2024-11-10 · [2473793](https://github.com/mkuehne-git/climate-helix/commit/2473793)

* Update three.js 0.161.0 -> 0.170.0

## v0.3.1 · 2024-11-10 · [9e031a9](https://github.com/mkuehne-git/climate-helix/commit/9e031a9)

* Fix: `Rollup` cve, upgrade packages
* Update climate data (2024-10-22)

## v0.2.9 · 2024-02-01 · [4ccf3d6](https://github.com/mkuehne-git/climate-helix/commit/4ccf3d6)

* Fix: Upgrade `vite` and `three` packages.

## v0.2.8 · 2023-11-20 · [fead127](https://github.com/mkuehne-git/climate-helix/commit/fead127)

* Fix: Info button blocks Imprint button.

## v0.2.7 · 2023-11-10 · [29e68a4](https://github.com/mkuehne-git/climate-helix/commit/29e68a4)

* Fix: Info button was clicked by clicking Themes button.

## v0.2.6 · 2023-11-03 · [4d98330](https://github.com/mkuehne-git/climate-helix/commit/4d98330)

* Info button now has two different icons.

## v0.2.5 · 2023-11-02 · [6ab9975](https://github.com/mkuehne-git/climate-helix/commit/6ab9975)

* Animate Themes/Settings buttons
* Update packages, fixing `crypto-js` issue

## v0.2.4 · 2023-09-03 · [466e44c](https://github.com/mkuehne-git/climate-helix/commit/466e44c)

* Fix PWA implementation, replace `manifest.json` with `manifest.webmanifest`, generated by `vite-plugin-pwa`.
* Add `ServiceWorker`, which allows offline usage.
* Change PWA icon background to white.

## v0.2.3 · 2023-09-01 · [665fded](https://github.com/mkuehne-git/climate-helix/commit/665fded)

* Change PWA icons.

## v0.2.2 · 2023-08-31 · [2556ed7](https://github.com/mkuehne-git/climate-helix/commit/2556ed7)

* Improve rendering of imprint
  * Fix weird looking text if installed as PWA. Font used by imprint imported from local assets. Workaround for `html2canvas` issue.
  * Fix styling of imprint, now all of the text should be displayed.
* Add version info at the lower right corner .

## v0.2.1 · 2023-06-02 · [8126677](https://github.com/mkuehne-git/climate-helix/commit/8126677)

* Screen capture with ***alt-s***
* Redraw imprint on theme change

## v0.2.0 · 2023-06-01 · [ba6c14c](https://github.com/mkuehne-git/climate-helix/commit/ba6c14c)

* Add `favicon.png`
* Add `manifest.json` to create PWA

## v0.1.3 · 2023-06-01 · [eb26395](https://github.com/mkuehne-git/climate-helix/commit/eb26395)

* Add info button with info icon.

## v0.1.2 · 2023-05-30 · [11350cc](https://github.com/mkuehne-git/climate-helix/commit/11350cc)

* Translate helix's center of gravity to origin. This eases rotation without prior moving the helix.
* Rename some UI labels.

## v0.1.1 · 2023-05-29 · [c447b4a](https://github.com/mkuehne-git/climate-helix/commit/c447b4a)

* Restructure controller UI.
* Add color choosers, for cold, zero and warm temperature

## v0.1.0 · 2023-05-29 · [eaa5524](https://github.com/mkuehne-git/climate-helix/commit/eaa5524)

* Add header line explaining what you see
* Controller UI starts as Settings icon. When closing controller, the UI is replaced by Settings icon.

## v0.0.3 · 2023-05-23 · [3c972ef](https://github.com/mkuehne-git/climate-helix/commit/3c972ef)

* Wireframe color reacts on light/dark theme change
* Display title div
* Change position of controler UI to avoid title overlap. UI closed on start.

## v0.0.2 · 2023-05-22 · [2a03750](https://github.com/mkuehne-git/climate-helix/commit/2a03750)

* Configure wireframe color through CSS (--wireframe-color)
* Remove obsolete console.log

## v0.0.1 · 2023-05-21 · [01741ae](https://github.com/mkuehne-git/climate-helix/commit/01741ae)

### Main Features

* Interactive Climate Helix showing difference from mean temperature
* Three regions (Northern Hemisphere, Southern Hemisphere, Globe) from 1880-2023 based on [NASA, Goddard Space Flight Center](https://data.giss.nasa.gov/gistemp/) data
* Selective screen capture, and file download

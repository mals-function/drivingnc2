# Driving NC II reviewer

Open `index.html` in a modern browser. Keep the `sources` folder beside it. For a local HTTP preview, run `node output/playwright/serve.cjs` from this folder and visit http://127.0.0.1:4173.

## Deploy to Render

This repository includes a Render Blueprint in `render.yaml`. Push the project to a GitHub or GitLab repository with `index.html`, `sources/`, and `render.yaml`. In Render, choose **New → Blueprint**, connect that repository, review the `driving-nc2-reviewer` static site, then apply the Blueprint. Its build command copies the HTML and source media into a clean publish folder. Render deploys future commits automatically. See [Render's Blueprint reference](https://render.com/docs/blueprint-spec) and [static site setup](https://render.com/docs/static-sites).

If creating the site from **New → Static Site** instead, set Build Command to `mkdir -p public && cp index.html public/index.html && cp -R sources public/sources` and Publish Directory to `public`.

The site includes three modes: a 50-question practice quiz (question 30 has two separately scored parts), classroom notes and photos with a knowledge check, and two original training videos with topic seeking and short review questions. The video section also has an interactive BLOWBAGETS checklist.

## Code assessment and changes

- Fixed a blocking JavaScript syntax error caused by missing quiz scoring and question-rendering functions. The defect prevented all interactive modes from initializing.
- Embedded both MP4s from `sources`, added topic navigation, and paused playback when changing modes or starting the other video. Videos load on demand.
- Added both classroom photos with full-size links and readable summaries of the competencies, assessment flow and interview prompts. Partially cropped information was not reconstructed.
- Fixed study-guide search inserting the raw search query as HTML. Search queries now render as text.
- Replaced unsupported claims of an official answer key with practice-key wording. Existing answers were preserved. In particular, items 7 and 41 deserve instructor review: their selected answers and wording raise questions. The supplied photos do not provide an answer sheet.
- Removed developer clip-trimming/hosting instructions from the learner interface.

## Verification and limitations

Browser checks cover quiz use, classroom knowledge checks, expandable notes, both video seeks and video review questions, image loading, and mobile layout.

The classroom assessment figures are attributed to the photos, not independently verified as current policy. Video topic timestamps are approximate. Original recordings have audio but no supplied captions; written topic summaries accompany them.

Tailwind CSS and Google Fonts still load from external services, so complete styling requires internet access. For production, compile Tailwind locally. Publish `index.html` together with the entire `sources` folder; the two videos total about 64 MB.

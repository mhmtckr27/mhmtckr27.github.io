# mhmtckr27.github.io

Personal portfolio. Plain HTML and CSS, no build step: GitHub Pages serves the
repository root as is.

## Editing

- All content is in `index.html`. Each section is marked with a comment
  (`INTRO`, `ABOUT`, `PROJECTS`, `EXPERIENCE`, `CONTACT`).
- To add a project, copy one `<article class="project">` block and change the
  image, text, tags and links. Put the image in `assets/img/`. Any aspect ratio
  works, it is cropped to 16:9.
- To replace the CV, overwrite `assets/Mehmet-Hayri-Cakir-CV.pdf` with the new
  file under the same name.
- A project image becomes a click-to-play YouTube video when it is wrapped in
  `<a class="video" data-youtube="VIDEO_ID">`. See the Howl entry.
- Colours and fonts are the variables at the top of `assets/style.css`. The
  dark theme follows the visitor's system setting.

## Preview locally

Open `index.html` in a browser. No server needed.

Opened this way, the video posters open YouTube in a new tab, because YouTube
refuses to play inside a page loaded from disk (error 153). To see the videos
play in place as they do on the published site, run `node preview.js` and open
http://localhost:4000.

## Publish

The repository must be named `mhmtckr27.github.io` and be public. Push to
`main`, then in the repository settings under Pages choose "Deploy from a
branch", branch `main`, folder `/ (root)`. The site appears at
https://mhmtckr27.github.io/ a minute or two later.

## Fonts

Bricolage Grotesque and Instrument Sans, self-hosted under the SIL Open Font
License 1.1.

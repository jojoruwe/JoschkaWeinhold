# Joschka Weinhold – personal website

Static personal presentation page (HTML + CSS, no build step), based on the layout of
[aa6dcc.github.io](https://github.com/aa6dcc/aa6dcc.github.io).

## Files

- `index.html` – page content (experience, education, skills, interests)
- `styles.css` – styling
- `images/` – profile picture (currently `profile-placeholder.svg`)
- `documents/` – put your CV here as `CV_Joschka_Weinhold.pdf` so the CV button works

## Still to fill in

- **Profile photo:** add e.g. `images/profile.jpg` and change the `src` of `.profile-img` in `index.html`.
- **CV PDF:** upload `documents/CV_Joschka_Weinhold.pdf` (consider removing your phone number first, since the site is public).
- **LinkedIn URL:** check that `https://www.linkedin.com/in/joschka-weinhold/` is your exact profile link.
- **GitHub link:** keep or remove the GitHub icon in the header.

## Publish with GitHub Pages

1. Repository **Settings → Pages**.
2. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
3. After a minute the site is live at `https://jojoruwe.github.io/JoschkaWeinhold/`.

Note: GitHub Pages on a private repository needs a paid plan; on the free plan the repository must be public.
To get the shorter address `https://jojoruwe.github.io/`, rename the repository to `jojoruwe.github.io`.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` and visit http://localhost:8000.

# Your scientific website — Quarto edition

A Quarto website: About, Publications, and Projects pages, with a pattern
for giving individual projects their own subpage — deployed to GitHub Pages
automatically via GitHub Actions every time you push.

## Files

```
_quarto.yml                    Site config: title, navbar, theme
index.qmd                      About page (uses Quarto's built-in "about page" layout)
publications.qmd                Your publication list
projects.qmd                    Project grid, links to subpages or external repos
projects/
  sample-project.qmd            Template for a single project's own page
images/                         Put a profile.jpg here for your headshot
styles.css                      Small style tweaks on top of the built-in theme
.github/workflows/publish.yml   The GitHub Action that auto-builds & deploys
.gitignore                      Keeps build output (_site/, .quarto/) out of git
```

## 0. Install Quarto (one-time, on your computer)

Download the free installer for your OS from **[quarto.org](https://quarto.org)**
and run it. You don't need R, Python, or Jupyter unless you want to run live
code on your site — plain Markdown pages like this template work with just
the Quarto CLI.

You'll also need **[git](https://git-scm.com/downloads)** installed if you
don't have it already, since publishing this way involves pushing from your
computer rather than dragging files into GitHub's website.

## 1. Editing the content

Open any `.qmd` file in a text editor (VS Code has excellent Quarto support,
via the free "Quarto" extension). Search for `[ REPLACE` — every placeholder
is marked that way — and swap in your own text. It's Markdown, so no HTML
knowledge needed.

- **Adding a publication:** copy a `**Title**` block in `publications.qmd`.
- **Adding a project:** copy a `::: {.g-col-12 .g-col-md-6 .project-card}`
  block in `projects.qmd`.
- **Adding a project subpage:** duplicate `projects/sample-project.qmd`,
  rename it, edit it, then link to it from `projects.qmd`. Quarto handles
  the URL automatically — no relative-path juggling.
- **Adding your photo:** save it as `images/profile.jpg` (the `image:` line
  in `index.qmd` already points there).
- **Changing the theme/colors:** `_quarto.yml` sets `theme: flatly` (light)
  / `darkly` (dark) — these are free [Bootswatch](https://bootswatch.com)
  themes bundled with Quarto; swap the names for any other Bootswatch theme,
  or edit `styles.css` for finer control.

### Preview locally before publishing

From inside the project folder, run:

```
quarto preview
```

This opens a live browser preview that updates as you save files — the
fastest way to check your edits before pushing.

## 2. Publishing on GitHub Pages

### If you don't have a GitHub account yet
Go to [github.com](https://github.com) → **Sign up** → pick a username (this
becomes part of your site's URL) → verify your email.

### Create the repository
1. Click **+** (top right) → **New repository**.
2. Name it **exactly** `<your-username>.github.io`. Must be **Public**.
3. **Create repository** — leave it empty, don't add a README here.

### Push this project to it
From inside this project folder on your computer:

```
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
git push -u origin main
```

(GitHub will prompt you to log in the first time you push.)

### One-time: publish once manually
This creates the `_publish.yml` file the GitHub Action needs, and sets up
the `gh-pages` branch:

```
quarto publish gh-pages
```

Follow the prompts (it'll open a browser to authorize with GitHub).

### Point GitHub Pages at the right branch
1. In the repo, go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Branch: **gh-pages**, folder **/ (root)** → **Save**.

### Let the GitHub Action take over
1. Go to **Settings → Actions → General → Workflow permissions**.
2. Select **Read and write permissions** → **Save**.

That's it. From now on, every time you `git push` a change to `main`, the
workflow in `.github/workflows/publish.yml` automatically re-renders the
site with Quarto and redeploys it — you never need to run `quarto publish`
by hand again. Your site is live at:

`https://<your-username>.github.io`

(first deploy can take a couple of minutes)

## 3. Making future changes

```
# edit .qmd files, then:
quarto preview          # check it locally
git add .
git commit -m "describe your change"
git push
```

The Action rebuilds and republishes automatically — check the **Actions**
tab in your repo to watch it run.

## Notes

- If you'd rather skip local git entirely, you can still edit small text
  changes directly on github.com and commit there — the Action will pick
  those up and rebuild too.
- Quarto also supports auto-formatted citations from a `.bib` file instead
  of the manual publications list here — ask if you want that set up later.
- Custom domain (e.g. `yourname.com` instead of `yourusername.github.io`)
  is a separate step (a `CNAME` file + DNS records) — ask if/when you get
  there.

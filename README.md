# Bahman Moraffah: academic website

A plain static website for GitHub Pages. It is only HTML and CSS: there is no build step, no framework,
and nothing to install. Every page is its own `.html` file, so you can open any of them in a text editor,
change the text, and upload the file again.

## Publish it

1. Create a repository named `bmoraffa.github.io` (your GitHub user name followed by `.github.io`).
2. Upload everything in this folder to the root of that repository, including the `assets` and `files`
   folders and the empty `.nojekyll` file. The upload page of GitHub takes at most 100 files and 25 MB per
   file through the browser, and one PDF in `files/` is 21 MB, so either drag the folders in a few batches
   or push with git:

   ```
   git init
   git add .
   git commit -m "New website"
   git branch -M main
   git remote add origin https://github.com/bmoraffa/bmoraffa.github.io.git
   git push -u origin main
   ```

3. In the repository go to Settings, then Pages, then "Build and deployment". Choose "Deploy from a branch",
   branch `main`, folder `/ (root)`.
4. The site appears at `https://bmoraffa.github.io` after a minute or two.

The interactive lessons at `https://bmoraffa.github.io/manifold/` live in their own repository and are not
affected.

## Pages

| File | What it is |
|---|---|
| `index.html` | Home: photo, bio, links, research directions, news |
| `research.html` | The four research directions with figures, research questions, papers and projects, applications, earlier work |
| `publications.html` | Publications by year |
| `books.html` | The Springer book, the two volumes of Geometry, Probability, and Learning, lecture notes |
| `teaching.html` | WPI courses, past ASU courses, notes and tutorials |
| `course-ds502.html`, `course-ds2010.html` | The two WPI course pages, written from the syllabi. Notes and assignments link to WPI Canvas |
| `course-*.html` | One archived page for each past ASU course |
| `tools.html` | The Tools tab, with a section each for Manifold and SIGMA and a button to each site |
| `students.html`, `prospective.html` | Short pages that send old links to the lab website, https://sail-lab-wpi.github.io/ |
| `publication.html`, `htdr.html`, `courses.html`, `mybook.html`, `presentation.html`, `talks.html` | Short pages that send the addresses of the earlier website to the new ones |
| `reading.html` | "What to study": recommended books |
| `advice.html` | "How to do research" and how to read a paper |
| `blog.html` | Blog index |
| `blog-*.html` | One file for each blog post |
| `service.html` | Program committees, reviewing, honors and awards |
| `contact.html` | Email and address |
| `404.html` | Shown by GitHub Pages for a missing page |
| `assets/style.css` | All styling for every page |
| `assets/headshot.jpg`, `assets/book-cover.jpg`, `assets/gpl-volume-*.jpg` | Photo and book covers |
| `assets/img/` | The figures on the Home, Research, and Manifold pages. They are simulations and schematics made for the site, and each caption says so. Replace any of them with a figure from your own papers by keeping the same file name |
| `files/` | Slides, posters, notes, and theses (PDF) |

## Three papers waiting for their PDFs

Three 2026 papers on `publications.html` link to PDFs that are not in the folder yet. Until you add them, those
three links lead to the "page not found" page. Save each PDF in the `files` folder under exactly this name:

| Paper | File to add |
|---|---|
| Constraint Tunneling | `files/constraint-tunneling.pdf` |
| Plausible Is Not Physiological | `files/ppg-generative-models-survey.pdf` |
| Variational Methods from A to Z | `files/variational-methods-survey.pdf` |

If a paper goes to arXiv instead, replace the link in `publications.html` with the arXiv address.

## Common edits

- **Add a news item:** in `index.html`, copy one `<li>` line under "News" and change it.
- **Add a paper:** in `publications.html`, copy an `<li>` under the right year.
- **Add your CV:** put the file in this folder as `cv.pdf`, then in `index.html` remove the comment marks
  around the line `<a href="cv.pdf">CV</a>`.
- **Add a student or an MQP:** these are on the lab website, in `people.html` and `mqp.html` there.
- **Add a course term:** in `teaching.html`, copy one `<li>` line in the term list and put it at the top.
- **Headings:** every heading on the site is in title case. Keep new headings the same way.
- **Change your photo:** replace `assets/headshot.jpg` (it is shown at 150 by 190 pixels).
- **Change colors or fonts:** edit the variables at the top of `assets/style.css`.
- **Change the "Last updated" date:** it is in the `<footer>` line at the bottom of each page.
- **Change the navigation bar:** it is repeated at the top of every page, so change it in each file
  (search and replace across the folder is the quickest way).

## Add a blog post

1. Copy an existing post, for example `blog-latent-diffusion.html`, to a new file such as `blog-my-topic.html`.
2. Change the `<title>`, the `<h1>`, the line with the year and reading time, the summary paragraph
   (`<p class="lead">`), and the body.
3. Write mathematics in LaTeX: `\( ... \)` inside a sentence and `\[ ... \]` for a displayed equation. Put a
   displayed equation in `<p class="eq">\[ ... \]</p>` so it scrolls sideways on a phone instead of
   overflowing. Dollar signs are not used for math, so they are safe in ordinary text.
4. Use `<ol class="algo">` for the steps of an algorithm and `<ol class="refs">` for references.
5. Add the post to `blog.html` by copying one `<article class="post">` block.

MathJax is loaded only on blog posts, from a public CDN, so equations need an internet connection to render.

## Style

The design follows the original template: text-first, one accent color, no cards, gradients, animations, or
large banners.

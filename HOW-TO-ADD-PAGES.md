# How to add pages to this site

Every page is plain HTML. Hub pages (main page, subject, topic, book, chapter lists) share one
stylesheet, `assets/style.css`. Every link is relative, so the site works on GitHub and also
when you open `index.html` straight from your disk.

## The folder plan

```
index.html                      main page
assets/style.css                shared look
tutoring/index.html             list of subjects
tutoring/math/index.html        list of math topics
tutoring/math/abstract-algebra/index.html          list of books
tutoring/math/abstract-algebra/gallian/index.html  the book page
tutoring/math/abstract-algebra/gallian/exercises/how-to-use-these-pages.html
tutoring/math/abstract-algebra/gallian/exercises/ch6/   index.html + one page per exercise
tutoring/math/abstract-algebra/gallian/exercises/ch7/
tutoring/math/abstract-algebra/gallian/exercises/ch9/
```

Later sections go next to `tutoring/`: `classes/`, `projects/`, `resume/`.

## A hub page skeleton

Copy this into a new `index.html`. Two things change with how deep the file is:

- the `../` count in the stylesheet link and in each breadcrumb link: one `../` for each folder
  between the page and the site's top (`tutoring/physics/index.html` is two folders down, so `../../`);
- the breadcrumb trail itself.

```html
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Physics</title>
<link rel="stylesheet" href="../../assets/style.css">
</head><body>
<nav class="crumbs"><a href="../../index.html">Home</a><span class="sep">›</span><a href="../index.html">Tutoring</a><span class="sep">›</span><span aria-current="page">Physics</span></nav>
<h1>Physics</h1>
<p class="lead">One line on what is here.</p>
<ul class="links">
<li><a href="some-topic/index.html"><span class="n">Topic name</span><span class="t">What it covers<span class="d">Optional second line</span></span></a></li>
</ul>
</body></html>
```

## Adding a subject (for example physics)

1. Make `tutoring/physics/index.html` from the skeleton.
2. In `tutoring/index.html`, add one `<li>` line for it in the list.

## Adding a topic under a subject

1. Make `tutoring/math/<topic>/index.html` (three `../` deep).
2. Add a `<li>` line for it in `tutoring/math/index.html`.

## Adding a book

1. Make `tutoring/math/<topic>/<book>/index.html` (four `../` deep). Use the Gallian page as the model:
   one `<h2>` section per kind of page (Exercises, Notes).
2. Add a `<li>` line for it on the topic page.

## Adding a chapter of exercises

1. Make `.../<book>/exercises/chN/` with the exercise pages and an `index.html` listing them.
2. Add a `<li>` line for it in the book page's Exercises list.

## Adding notes (theorems, worked examples, tutor notes)

Suggested layout, one folder per chapter:

```
gallian/notes/ch6/index.html             list of the chapter's notes
gallian/notes/ch6/theorems.html
gallian/notes/ch6/worked-examples.html
gallian/notes/ch6/tutor-notes.html
```

The Gallian book page already has a Notes section written out inside an HTML comment
(`<!-- NOTES SECTION ... -->`). When the first notes page exists, remove the comment marks
and keep only the lines for pages that exist.

## Adding Classes, Projects or Resume to the main page

`index.html` has the three lines ready inside a comment. When a section has its first page,
copy its line out of the comment into the list.

## Rule of thumb

Only link to pages that exist, so no section ever shows up empty.

Note: `.nojekyll` at the top tells GitHub Pages to serve these files exactly as they are.

# sebastianvowles.co.uk

Personal site, built with Jekyll and hosted free on GitHub Pages. Any change you commit here rebuilds the live site within a minute or two. You can watch each build in the **Actions** tab.

## Everyday edits

| To change… | Edit this file |
|---|---|
| Contact links, site description, CV download | `_config.yml` |
| Menu | `_data/navigation.yml` |
| Publications | `_data/publications.yml` (newest first) |
| CV entries | `_data/cv.yml` |
| About page | `about.md` |
| A project | `_projects/<name>.md` |
| Colours and fonts | top of `assets/css/style.css` |

## The home page

The home page updates itself. The most recent project or blog post, by date, becomes the big lead story, and the next three appear under "Also here". So when you add something new, give it today's date and it goes straight to the top.

## Add a blog post

1. Click **Add file → Create new file**.
2. Name it `_posts/2027-01-15-my-post-title.md`. The date at the start is required, and typing `_posts/` creates the folder.
3. Start the file like this, then write the post in plain text below it:

```
---
title: My post title
summary: One or two sentences shown on the home page and blog list.
---

Your post goes here. A blank line starts a new paragraph.
**Bold**, *italic*, [a link](https://example.com), and ## for a subheading.
```

4. Click **Commit changes**.

## Add a project

Copy one of the files in `_projects/` and change its details, including the `date:` line (YYYY-MM-DD). Projects are listed newest first by that date. To show a photo instead of the coloured shapes, upload it to `assets/images/` and add `image: /assets/images/your-photo.jpg` and `image_alt: a short description of the photo`.

## Add a publication

Copy an entry in `_data/publications.yml`. Keep the two-space indentation exactly as it is.

## Don't delete

`CNAME` connects the site to sebastianvowles.co.uk.

## Publishing the "Looking Back at the Future" series

The series page and navigation are already set up (`_data/series.yml`, `blog/looking-back-at-the-future/`).
All nine parts are already in `_posts`, switched off with `published: false`. Each Monday, open that
week's file on GitHub, click the pencil icon, change it to `published: true` and commit. The site handles
the rest: the part appears on the home page, Blog page and series page, and the previous part gets a "Next" link.
Any post can be hidden the same way. Note the repo is public, so switched-off posts can still be read on GitHub.
To start a later series, add another entry to `_data/series.yml` and give its posts `series:` and `part:`.

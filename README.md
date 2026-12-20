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

4. Click **Commit changes**. The newest post automatically becomes the lead story on the home page.

## Add a project

Copy one of the files in `_projects/` and change its details. Projects are listed newest first by their `date:` line (YYYY-MM-DD), and `featured: true` makes it the home page lead story when there are no blog posts. To show a photo instead of the coloured shapes, upload it to `assets/images/` and add `image: /assets/images/your-photo.jpg` and `image_alt: a short description of the photo`.

## Add a publication

Copy an entry in `_data/publications.yml`. Keep the two-space indentation exactly as it is.

## Don't delete

`CNAME` connects the site to sebastianvowles.co.uk.

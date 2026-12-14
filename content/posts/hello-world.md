+++
title = 'From Markdown to a live blog'
date = '2026-12-14'
draft = false
tags = ['Hugo', 'Git']
+++

This page started as a text file in `content/posts/`. Its Git history doubles as an edit history.

## Preview a draft

Run these commands from the repository root.

```sh
hugo new content content/posts/next-post.md
hugo server -D
```

The `-D` flag includes drafts in the local preview. To publish a post, set `draft = false` and push the change to `main`. GitHub Actions builds the site and sends the generated HTML to GitHub Pages.

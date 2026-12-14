# blog.malloc.es

## Architecture

[blog.malloc.es](https://blog.malloc.es/) is a static blog built with Hugo and hosted on GitHub Pages. Git stores the articles and their revision history. Hugo renders the site at build time, so serving a page requires no application server or database.

```mermaid
flowchart LR
    A["Markdown posts"] --> B["Hugo build"]
    C["PaperMod and hugo.toml"] --> B
    B --> D["Static files in public/"]
    D --> E["GitHub Pages"]
    F["Reader"] -->|HTTPS via blog.malloc.es| E
```

### From commit to publication

1. **Write.** Each article is a Markdown file in [content/posts/](content/posts/). Its front matter defines the title, date, tags and draft status. The [default archetype](archetypes/default.md) starts new posts as drafts.
2. **Build.** A push to `main` or a manual run starts the [Publish Hugo workflow](.github/workflows/hugo.yaml). GitHub Actions verifies the Hugo binary checksum and runs `hugo --minify`. Hugo combines the posts, [site configuration](hugo.toml) and [PaperMod theme](themes/PaperMod/) to generate `public/`. The theme files are tracked directly in this repository.
3. **Deploy.** The build job uploads `public/` as a Pages artifact. The deploy job publishes that artifact through the `github-pages` environment. Its deployment rules must allow `main`.
4. **Serve.** DNS points `blog.malloc.es` to GitHub Pages, which serves the generated files over HTTPS. Reader requests never run Hugo.

### Preview a post locally

With Hugo installed, run these commands from the repository root.

```sh
hugo new content content/posts/my-post.md
hugo server -D
```

Open [localhost:1313](http://localhost:1313/) to preview drafts. Set `draft = false` before publishing. The production build excludes drafts, but anyone can read files committed to this public repository.

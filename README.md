# parkerhunt.me

I keep my projects, code and writing here. Choose **See my work** to jump from the homepage to the project gallery.

[![The homepage scrolls to selected projects and code](docs/demo.webp)](https://parkerhunt.me)

[Visit parkerhunt.me](https://parkerhunt.me) · [RSS](https://parkerhunt.me/rss.xml) · [Figma design](https://www.figma.com/design/EcCUryRuVD8yPQN8myXp7y/parkerhunt.me)

## About

I write posts in Markdown and style the pages with HTML and SCSS. [Zola](https://www.getzola.org/), a static site generator written in Rust, builds the pages and RSS feed before deployment.

### Goal of the site

I wanted to publish a post by editing one file and serve the result without a database. The [writing guide](BLOG.md) covers posts. The [résumé guide](RESUME.md) explains how the build obtains the PDFs.

The full local build requires Zola, Node.js and my private résumé checkout next to this repository. With those in place, run `./build-local.sh` to generate `site/public/`.

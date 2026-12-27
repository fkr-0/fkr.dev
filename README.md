# fkr.dev

Edit published prose directly in Markdown. Keep drafts and private source material outside this repository.

## Publish a new article

Create posts/my-article.md. Its filename becomes the permanent /blog/my-article/ URL. Use letters, numbers, underscores and hyphens. Start the file with the publication date and an H1.

    <!-- publish: 2026-12-27 -->
    # Article title

    Body in Markdown.

The marker authorizes publication on merge, including future dates. There is no scheduling service.
Existing imported posts retain historical dates and tags in posts.edn. Keep their IDs stable. They do not need a new marker.
An importer may also explicitly register a post there. Remove its entry when retiring that article.

## Edit other sections

- about.md feeds both About views.
- writing/*.md holds introductions. site.edn orders them and defines titles, links and featured work.
- projects/<slug>/ holds README.md, CHANGELOG.md and intro.md where available. projects.edn and art.edn contain structured records.
- public/ holds approved web assets only. Use public/assets/blog/ for article images, public/media/ for gallery images and public/assets/writing/ for covers and released PDFs. Link audio and large files by absolute HTTPS URL.
- Review metadata, third-party rights, private URLs and history before committing. Everything in this repository is intended for public access.

## Build

Check out the sibling fkr-renderer at the commit in renderer.lock. From that checkout run

    pnpm install --frozen-lockfile
    bash scripts/pages.sh ../fkr.dev

Pull requests build and validate. Main deploys only when Pages is configured for Actions and PAGES_ENABLED is true. Revert content or renderer.lock to roll back.

## Pages URL

The workflow defaults to the owner’s GitHub Pages project URL, including the repository path. Before switching to a custom domain, set the Actions repository variable SITE_URL to https://fkr.dev and rebuild as part of the cutover. Configure the domain in Pages settings separately. No CNAME is shipped in this artifact.

# Rohit Singh · portfolio on GitHub Pages

[View the portfolio](https://rohit-singh-3200.github.io/Portfolio-cicd-website/). This static site presents my AWS and DevOps projects, experience and résumé. GitHub Actions handles deployment without a separate build server.

```mermaid
flowchart TD
    A[Push to main] --> C[Checkout]
    B[Manual workflow run] --> C
    C --> D[Configure GitHub Pages]
    D --> E[Upload site artifact]
    E --> F[Deploy to GitHub Pages]
    F --> G[Public portfolio]
```

## Preview

Run `python -m http.server 8000 --bind 127.0.0.1` in the repository root and open [the local site](http://127.0.0.1:8000/). There is no package installation step.

- [index.html](index.html) contains the page copy, links, metadata and analytics configuration.
- [style.css](style.css) handles responsive layouts and print styles.
- [rack.svg](rack.svg) is the header illustration. The résumé PDF lives under `assets/resume/`.

## Publish a copy

1. Replace the profile details, PDF, project links and analytics measurement ID. Remove any private files from the publishing directory.
2. In **Settings → Pages**, select **GitHub Actions** as the source.
3. Review [deploy.yml](.github/workflows/deploy.yml). The workflow requests repository read access plus Pages and identity token write access. It packages the repository root.
4. Push to `main` or run **Deploy Portfolio** manually. A newer run cancels an older in-progress deployment in the same concurrency group.

## Release checks

Open the deployed project URL, test navigation at phone and desktop widths, and follow the résumé link. A missing image or PDF often means the filename case or relative path changed. Check the upload and deployment steps separately if the site is stale. The workflow publishes files without running browser tests.

## License

This project is available for learning and personal use. Feel free to fork it, customize it, and use the CI/CD workflow for your own static website.

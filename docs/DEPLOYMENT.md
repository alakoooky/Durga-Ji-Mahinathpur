# Deployment and Maintenance

## Live website

- **Production URL:** https://durgajimahinathpur.com
- **Project type:** Static, multi-page front-end website
- **Entry point:** `index.html`

The hosting provider and deployment pipeline are intentionally not specified in this document. Update this section if the project adopts or confirms a specific hosting workflow.

## Local preview

Run the following command from the repository root:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in a browser.

A local HTTP server is required for the shared page sections loaded through JavaScript `fetch()`.

## Deployment checklist

Before publishing changes:

1. Test the home page and each secondary page locally.
2. Verify navigation links and shared sections (navigation and footer).
3. Check that images, stylesheets, and JavaScript files load without errors.
4. Test the gallery lightbox and other interactive elements.
5. Check the layout at mobile and desktop widths.
6. Publish the updated static files using the hosting provider's existing deployment process.
7. Open the production URL and verify the changed pages after deployment.

## Important path considerations

The current pages reference assets and shared HTML files using relative paths. The shared JavaScript also fetches component files from the repository root.

Do not move the root-level HTML files or shared component files into new directories without updating every dependent link and fetch path and testing the deployed website.

## Safe maintenance

- Keep production assets under `assets/`.
- Do not commit credentials, local environment files, editor-specific settings, or generated logs.
- Preserve the existing production URL and hosting configuration when making source-code changes.
- Review changes locally before publishing them to production.

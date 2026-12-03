FROM TURNAROUND TO SUSTAINABILITY — STATIC WEBSITE

To preview: open index.html in your browser after extracting the ZIP.
To publish via GitHub + Cloudflare Pages:
1. Create a new public GitHub repository, e.g. humble-campus-improvement.
2. Upload index.html, campus-comparison.csv, and the complete sources folder into the ROOT of the repository. Preserve filenames and folder structure.
3. In Cloudflare Workers & Pages, create a Pages project (connect to Git), choose the repository and main branch. Framework preset: None. Build command: leave empty. Build output directory: . (repository root).
4. Deploy and open the resulting *.pages.dev address. Check the navigation, charts, data filter and all source links on your phone.
Alternatively, Cloudflare Pages Direct Upload accepts a ZIP or folder containing these static files, without GitHub. The ZIP has index.html at its root.

No server, API key, external chart library, or build tooling is needed. The site does not collect visitor information. It includes copies of supplied campus plans and TEA reports; inspect these before publishing. The linked source documents are described in the page's evidence library.

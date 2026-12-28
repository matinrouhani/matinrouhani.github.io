# Mohammad Matin Rouhani — academic website

Seven main pages: Home, About, Research, Publications, Teaching, CV and Contact. A complete static replacement for the older Jekyll template, not an overlay. Sample posts and placeholder content were intentionally excluded. The portrait is supplied locally in WebP and JPEG. Original `/about/`, `/publications/`, `/cv/`, `/teaching/` addresses remain; old `/year-archive/`, `/projects/`, `/portfolio/`, `/resume/` and `/about.html` forward to corresponding pages. No live changes were made.

## Preview
Extract the ZIP. In the extracted folder, open a terminal and run `python -m http.server 8000`. Visit http://localhost:8000/ in a browser. On Windows use `py -m http.server 8000` if needed. This serves the directory-style navigation exactly as GitHub Pages will.

## Deploy with GitHub Desktop
1. Clone https://github.com/matinrouhani/matinrouhani.github.io in GitHub Desktop if not already cloned. Check repository Settings → Pages to identify the existing publishing branch and folder. Fetch/pull latest changes.
2. Create and publish a backup branch named `backup-before-v3`. Return to the publishing branch. You may create a separate redesign branch for review first.
3. In Explorer, open the local repository folder. Back up any real documents and verification files that are not in this package. Remove the old website/template files from the publishing root (never delete `.git`). Copy the extracted replacement files and folders into the root, including `.nojekyll`. Do not nest the extracted folder under the repository root. Preserve any valid Google verification file or necessary custom configuration. Review before deleting anything.
4. Review the changes in GitHub Desktop. Commit `Redesign academic website and update publications` and push. If using a redesign branch, merge it into the publishing branch after review.
5. In GitHub Settings → Pages, select Deploy from a branch → actual publishing branch → `/ (root)` for this package. Check the deployment in Actions, then open https://matinrouhani.github.io/ and the individual pages. If needed revert the commit or restore your backup.

## Editing
- `index.html`: homepage. Each page folder has its own `index.html`.
- `assets/site.css`: shared design; `assets/site.js`: navigation, publication filters and citation copying.
- `publications/index.html`: visible bibliography. Add publication rows with `data-year`, `data-topic`, `data-type` and citation button; update filter options and counts. `assets/publications.json` is an accompanying editable reference dataset, not the rendering source; maintain both.
- `assets/portrait.webp` and `assets/portrait.jpg`: supplied photo (no retouching); update both when replacing it.
- `sitemap.xml`: seven canonical URLs; update when adding pages.

## Search visibility and Knowledge Panel
Homepage includes ProfilePage and Person JSON-LD, a stable #person ID, portrait, institutional affiliation, alumni and sameAs links. Every main page has title, description, canonical and social metadata. Bibliography is visible in static HTML. No invented citation metrics. Confirm your ORCID (from the source ZIP) and profile links before publishing. Google generates Knowledge Panels automatically; structured data does not guarantee one.

Add a URL-prefix property for `https://matinrouhani.github.io/` at https://search.google.com/search-console/. Choose HTML file verification, place the downloaded verification file in the root, commit/push, and verify after it is publicly accessible. Keep this file in future updates. Submit `sitemap.xml`, inspect the homepage, and request indexing. Test markup at https://search.google.com/test/rich-results and https://validator.schema.org/. Align your institutional, Scholar, ORCID and other professional profiles with the same full name and website URL. If a personal Knowledge Panel appears, claim it through Google's on-panel option: https://support.google.com/knowledgepanel/answer/7534902.

## Provenance and limitations
19 journal entries from the prior compiled edition (institutional and publisher records, selected entries rechecked), plus four conference papers from the original website. Google Scholar could not be retrieved directly; completeness is not guaranteed. The 2027 issue paper was published online in 2026 and appears only as a bibliography entry. Conference records have not been independently verified. The supplied ZIP degree dates are used; Monash confirms graduation years. Only teaching records supplied in the original archive are listed. No current project details are included.

Design approach based on [Unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (@heydamir), CC BY 4.0. Warm neutrals, one accent, serif headings, real portrait focal point, aligned bibliography and restrained motion. No external scripts or fonts.

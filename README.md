# Complete Zhao Lab GitHub Pages website

Website: https://jzhao-lab.github.io/
Repository: jzhao-lab/jzhao-lab.github.io

This is the full ready-built website, with individual HTML pages, styles, browser scripts, all local photos, research videos, and publication PDFs. It includes the latest Forbes award and featured Home news with the 150px-wide photo aligned with its links on desktop, plus both Google Search Console verification methods. No split archive, installation, build command, or application server is needed.

## Upload using GitHub Desktop

1. Extract jzhao-lab-github-pages-full-v5.zip on your computer.
2. In GitHub Desktop, clone jzhao-lab/jzhao-lab.github.io and open its local folder.
3. Copy the CONTENTS of the extracted jzhao-lab.github.io folder into that cloned repository, replacing the previous website files. Include hidden .github and .nojekyll. index.html and assets must be directly at the repository root, not inside an extra folder.
4. Remove old website-export.zip and website-export.zip.part-* files if present: this package publishes individual website files instead. Replace .github/workflows/deploy.yml with the supplied file. Remove a separate old pages.yml only if it also publishes this website, so just one Pages workflow runs. Preserve unrelated files and workflows and never delete the local .git directory.
5. Commit and click Push origin on the main branch.
6. In GitHub Settings → Pages → Build and deployment → Source, choose GitHub Actions.
7. In Actions, wait for Publish website to GitHub Pages to succeed. Then open https://jzhao-lab.github.io/ and refresh.

Do not upload this outer ZIP itself to the repository. Upload its extracted contents using GitHub Desktop or your local Git client. The complete folder is about 195 MB, but every individual file is below GitHub’s 100 MB per-file limit. Browser uploads have lower limits and are not recommended for this full package.

## Included pages and files

- index.html — Home
- research/index.html — Research
- publications/index.html — Publications
- awards/index.html — Awards
- news/index.html — News & Media
- activities/index.html — Activities
- join/index.html — Join us
- profile/index.html — legacy redirect to Join us
- 404.html — fallback page
- assets/ — actual photos, videos, PDFs, JavaScript and CSS
- .github/workflows/deploy.yml — automatic publishing after pushes to main
- .nojekyll — keeps GitHub from processing the files as Jekyll
- robots.txt and sitemap.xml — search-engine discovery
- googleb15b0711ff8028a4.html — Google ownership-verification file
- SHA256SUMS.txt — checksums for the package files

The Google verification meta tag is included in the page heads. Keep the verification file permanently. After deployment, it should be available at https://jzhao-lab.github.io/googleb15b0711ff8028a4.html. This verifies Search Console ownership, not Google Analytics visitor tracking.

Photos, videos and PDFs do not rely on Lovable or the original personal website. Google Fonts and MapMyVisitors remain external services. The existing research slideshow controls and five-second rotation are preserved.

This is a static deployment snapshot, not the editable React source project. Future content/design updates should be exported again from the editable project. GitHub publishing and Google search indexing are separate; a successful deployment does not guarantee immediate Google search results.

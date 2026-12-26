# Learn English for Android

Static English website for MAILAIMA AI. Open index.html directly. No dependencies, build command or server are required.

## Deploy from Git

- Cloudflare Pages — Workers & Pages → Create → Pages → Connect to Git. Choose this repository, select None for the framework, leave the build command empty and use `.` as the output directory. Add the developer domain under Custom domains.
- Vercel — Add New → Project → import this repository. Choose Other, leave the build command empty and set the output directory to `.`. Connect the domain under Settings → Domains.

Publish the tracked site at the domain root. Keep local configuration and working files out of the deployment.

## Store links

Replace `example.org` with the developer website domain listed on Google Play.

- Privacy Policy — https://example.org/policies.html
- Data deletion — https://example.org/policies.html#delete-data
- Advertising — https://example.org/app-ads.txt must return the exact plain-text file at the domain root. The current file contains only the supplied comment.

## Maintenance

The source metadata and screenshot inventory are in site.json. HTML is static. When a verified store URL becomes available, update the metadata and add the download links to the header, hero and closing section. Add a sitemap and absolute social image URLs when the public domain is known.

Before publishing, open all four pages at mobile and desktop widths. Check the gallery, FAQ, email links and privacy contents, including the deletion anchor. Verify that an unknown path serves 404.html. Poppins is embedded in assets/style.css with its SIL Open Font License.

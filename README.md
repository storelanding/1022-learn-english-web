# Learn English for Android

Static English website for STC AI. Open index.html directly. No dependencies, build command or server are required.

Public URL: https://learnenglish-withai.vercel.app (hosted on Vercel).

## Deploy from Git

- Vercel — Add New → Project → import this repository. Choose Other, leave the build command empty and set the output directory to `.`. Connect the domain under Settings → Domains.
- Cloudflare Pages — Workers & Pages → Create → Pages → Connect to Git. Choose this repository, select None for the framework, leave the build command empty and use `.` as the output directory. Add the developer domain under Custom domains.

Publish the tracked site at the domain root. Keep local configuration and working files out of the deployment.

## Store links

- Privacy Policy — https://learnenglish-withai.vercel.app/policies.html
- Data deletion — https://learnenglish-withai.vercel.app/policies.html#delete-data
- Advertising — https://learnenglish-withai.vercel.app/app-ads.txt must return the exact plain-text file at the domain root, and this domain must match the developer website listed on Google Play. The current file contains only the supplied comment.

## Maintenance

The source metadata and screenshot inventory are in site.json. HTML is static. The download buttons point to the Google Play listing built from the package name; if a different store URL is supplied later, update the hero and closing section links. If the domain changes, update canonical / og:url tags, robots.txt and sitemap.xml.

Before publishing, open all four pages at mobile and desktop widths. Check the gallery, FAQ, email links and privacy contents, including the deletion anchor. Verify that an unknown path serves 404.html. Poppins is embedded in assets/style.css with its SIL Open Font License.

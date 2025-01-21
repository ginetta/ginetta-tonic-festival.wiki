The site was previously on Webflow, but is now a static site running on Cloudflare Pages as per https://github.com/ginetta/ginetta-infrastructure/wiki/Setup:-Cloudflare-Pages

There's a GitHub Actions deployment pipeline to release this site when commits are made on `prod` or `develop` branches.

You'll need to set the `CLOUDFLARE_API_TOKEN` [envvar in the GitHub Settings](https://github.com/ginetta/ginetta-tonic-festival/settings/secrets/actions) to allow deployment. 

As this repo is PUBLIC it's using it's own key with limited access and an early expiry date - _it will need renewal for next year_

<img width="986" alt="Screenshot 2025-01-21 at 11 10 41" src="https://github.com/user-attachments/assets/56aea927-3d25-43d5-9dac-13df711346e7" />

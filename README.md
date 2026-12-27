# Quillfox Tattoo (demo website)

A pretend tattoo studio. It shows how a website, a form and a booking calendar work with GoHighLevel.

- `public/` is the website.
- `wrangler.jsonc` tells Cloudflare which folder to put online.

## Put it online with Cloudflare

1. In Cloudflare, open Workers & Pages and create a new application from this GitHub repository.
2. Leave the build command empty.
3. Use `npx wrangler deploy` as the deploy command.
4. Press Deploy.

Every new change saved to the `main` branch then goes online by itself.

The site asks Google not to list it (`public/_headers`). Remove that file for a real business.

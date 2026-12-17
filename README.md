# VOIDWERK

The descent log at voidwerk.co. A single static page: no build step.

Everything served lives in `public/`:

- `index.html`: the whole piece (three.js r128 and the two pixel fonts load from CDNs)
- `mem/1.mp4` to `mem/5.mp4`: the five memory clips, dithered live in the shader. Source footage from Pexels.
- `favicon.svg`, `og.jpg`: icon and link-preview image

Deploys as a Cloudflare Worker with static assets (`wrangler.jsonc`). Workers Builds runs `npx wrangler deploy` on every push to `main`; there is no build step.
Press F on the page to open the footage lab and audition replacement clips.

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Cloudflare hosting

Production: https://painthead.calebguy.com

Use Node 24.24 or newer (`nvm use`) and install dependencies with `bun install --frozen-lockfile`.

`npm run build` uses Next.js only at build time to export the site to `out/`. Cloudflare serves those files directly; no framework server or shared application cache is deployed.

Run `npm run deploy` to build and publish the site.

Authenticate with `cf auth login` or provide a scoped `CLOUDFLARE_API_TOKEN`. The custom domain is declared in `cloudflare.config.ts`; Cloudflare manages its DNS record and TLS certificate on deployment.

Deployments here are CLI-driven; Git push alone does not publish to Cloudflare.

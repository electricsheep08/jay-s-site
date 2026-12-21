# Your Brand — static landing page

A responsive, single-file landing page built with plain HTML and CSS. No framework, dependencies, or build command are required.

## Edit before publishing

Open `index.html` and replace:

- `YOUR BRAND` / `Your Brand` with your business or website name.
- `hello@yourdomain.com` with your real contact email.
- The hero, about, and three service descriptions with your actual content.
- `EST. 20XX` with your preferred year, or remove it.

The design is intentionally self-contained. All styling is in the `<style>` block and the only JavaScript updates the copyright year.

## Deploy with GitHub and Vercel

1. Create a new GitHub repository and upload `index.html` (and this README if you like).
2. In Vercel, choose **Add New → Project**, import the GitHub repository, and deploy it.
3. For this plain HTML site, no build command is needed. The output can be served from the project root.
4. In the Vercel project, open **Settings → Domains** and add your GoDaddy domain (for example, `yourdomain.com`).
5. Vercel will show the DNS records required for that domain. Sign in to GoDaddy, open the domain's **DNS** settings, and add or update the records exactly as Vercel displays them. DNS values can vary by project, so use the values shown in your Vercel dashboard rather than copying generic values.
6. Wait for Vercel to verify the domain. Keep the Vercel project connected to GitHub; future pushes to the configured production branch will trigger deployments automatically.

For the www version, add `www.yourdomain.com` in Vercel as well and follow the DNS instructions it provides. You can choose the root or www domain as the primary domain in Vercel.

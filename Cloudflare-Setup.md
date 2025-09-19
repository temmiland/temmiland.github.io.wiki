# Cloudflare Setup

[![CloudFlare](https://img.shields.io/badge/<-Home-green)](https://github.com/temmiland/temmiland.github.io/wiki)
[![Cloudflare](https://img.shields.io/badge/Visit-Cloudflare-blue)](https://www.cloudflare.com/)

### 📘 Official GitHub Documentation

For detailed information on configuring a custom domain for your GitHub Pages site, please visit the official GitHub Docs:  
👉 [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

### 🚀 Setup Steps

1. Log in to your [Cloudflare account](https://www.cloudflare.com/).
2. Add your domain and update your nameservers as instructed by Cloudflare.
3. Go to the **DNS** tab for your domain.
4. Add **four A records** pointing to GitHub Pages IPs:
   - `@` or eg. `demo` → `185.199.108.153`
   - `@` or eg. `demo` → `185.199.109.153`
   - `@` or eg. `demo` → `185.199.110.153`
   - `@` or eg. `demo` → `185.199.111.153`
5. Add a **CNAME record** for `www` (optional, only if you want `www.yourdomain.com`):
   - **Name**: `www`
   - **Target**: `your-username.github.io`
   - **Proxy status**: `DNS only`
6. Add a **TXT record** for GitHub Pages verification:
   - **Name**: `@`
   - **Value**: (copy from your GitHub Pages settings under custom domain verification)
7. *(Optional)* Set up a **Page Rule** to redirect `yourdomain.com` → `www.yourdomain.com`.
8. Save changes and wait for DNS propagation (can take a few minutes to a few hours).
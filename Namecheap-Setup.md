# Namecheap Setup
# Namecheap Setup

[![Namecheap](https://img.shields.io/badge/<-Home-green)](https://github.com/temmiland/temmiland.github.io/wiki)
[![Namecheap](https://img.shields.io/badge/Visit-Namecheap-orange)](https://www.namecheap.com/)

### 📘 Official GitHub Documentation

For detailed information on configuring a custom domain for your GitHub Pages site, please visit the official GitHub Docs:  
👉 [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

### 🚀 Setup Steps

1. Log in to your [Namecheap account](https://www.namecheap.com/).
2. Go to **Domain List** → click **Manage** next to your domain.
3. Navigate to the **Advanced DNS** tab.
4. Add **four A records** pointing to GitHub Pages IPs:
   - `@` or eg. `demo` → `185.199.108.153`
   - `@` or eg. `demo` → `185.199.109.153`
   - `@` or eg. `demo` → `185.199.110.153`
   - `@` or eg. `demo` → `185.199.111.153`
5. Add a **CNAME record** for `www` (optional, only if you want `www.yourdomain.com`):
   - **Host**: `www`
   - **Value**: `your-username.github.io`
   - **TTL**: `Automatic`
6. Add a **TXT record** for GitHub Pages verification:
   - **Host**: `@`
   - **Value**: (copy from your GitHub Pages settings under custom domain verification)
7. *(Optional)* Set up a **URL Redirect Record** to redirect `yourdomain.com` → `www.yourdomain.com`.
8. Save changes and wait for DNS propagation (can take a few minutes to a few hours).

---

### ☁️ Cloudflare Setup (Point Domain to Cloudflare)

1. **Create a Cloudflare Account**  
   - Sign up at [Cloudflare](https://www.cloudflare.com/) and click **Add a Site**.
   - Enter your domain without `www` (e.g., `yourdomain.com`) and click **Add Site**.

2. **Perform DNS Scan**  
   - Cloudflare will automatically scan your existing DNS records.  
   - Verify that all A, CNAME, and TXT records were correctly imported.

3. **Get Cloudflare Nameservers**  
   - After setup, Cloudflare will provide two nameservers (e.g., `aria.ns.cloudflare.com` and `bob.ns.cloudflare.com`).  
   - Note these down.

4. **Change Nameservers in Namecheap**  
   - Log in to [Namecheap](https://www.namecheap.com/).  
   - Go to **Domain List** → **Manage** for your domain → **Nameservers**.  
   - Choose **Custom DNS** and enter the two Cloudflare nameservers.  
   - Save changes.

5. **Wait for DNS Propagation**  
   - Nameserver changes can take 24–48 hours to fully propagate worldwide.  
   - After this, all DNS queries will be routed through Cloudflare. (see [CloudFlare Setup](https://github.com/temmiland/temmiland.github.io/wiki/Cloudflare-Setup))

6. **Optional: Configure SSL and Settings in Cloudflare**  
   - Enable SSL/TLS and choose the desired security mode (e.g., “Full”).  
   - Adjust performance and security settings as needed.
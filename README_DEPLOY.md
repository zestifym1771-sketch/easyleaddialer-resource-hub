# EasyLeadDialer Static Reference Hub - $0 Multi-Platform Deploy Guide

Generated: `2026-12-21` | Total HTML pages: `27` | Includes `sitemap.xml` + `robots.txt` + JSON-LD.

Every hosting option below is **100% FREE (`$0/month`)** and gives you an independent, high-crawl multi-page hosted hub with clean internal navigation and contextual links pointing back to `dialer.easyleadcloud.com`.

> **Tip:** Before deploying to a specific host, update `hub_host_url` in your client JSON profile and re-run `generate_client_hub.py` so canonicals and `sitemap.xml` match that exact live subdomain.

## 1. GitHub Pages (`https://<org-or-user>.github.io/easyleaddialer-hub/`) - $0
```bash
cd "C:\Users\Mohsin\.gemini\antigravity\scratch\ultron\factory\data\generated_hubs\easyleaddialer_hub"
git init -b main
git add .
git commit -m "Publish EasyLeadDialer static reference hub"
gh repo create easyleaddialer-hub --public --source=. --push
# Enable Pages via GitHub Settings -> Pages -> Source: Deploy from branch (main / root)
```

## 2. Cloudflare Pages (`https://easyleaddialer-hub.pages.dev/`) - $0 (Unlimited Bandwidth)
```bash
npx wrangler pages project create easyleaddialer-hub --production-branch main
npx wrangler pages deploy "C:\Users\Mohsin\.gemini\antigravity\scratch\ultron\factory\data\generated_hubs\easyleaddialer_hub" --project-name easyleaddialer-hub
```

## 3. GitLab Pages (`https://<user>.gitlab.io/easyleaddialer-hub/`) - $0
Add a minimal `.gitlab-ci.yml` at the repo root:
```yaml
pages:
  stage: deploy
  script:
    - mkdir -p public
    - cp -r index.html about.html services.html faq.html resources.html tools.html profiles.html topics assets sitemap.xml robots.txt public/
  artifacts:
    paths:
      - public
  only:
    - main
```

## 4. Netlify (`https://easyleaddialer-hub.netlify.app/`) - $0
```bash
npx netlify-cli deploy --prod --dir "C:\Users\Mohsin\.gemini\antigravity\scratch\ultron\factory\data\generated_hubs\easyleaddialer_hub"
```

## 5. Vercel (`https://easyleaddialer-hub.vercel.app/`) - $0
```bash
npx vercel --prod "C:\Users\Mohsin\.gemini\antigravity\scratch\ultron\factory\data\generated_hubs\easyleaddialer_hub"
```

## 6. Neocities (`https://easyleaddialer-hub.neocities.org/`) - $0 (1 GB Free Static HTML)
```bash
# Install Ruby gem once: gem install neocities
neocities push "C:\Users\Mohsin\.gemini\antigravity\scratch\ultron\factory\data\generated_hubs\easyleaddialer_hub"
```

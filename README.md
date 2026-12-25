# DeepSocial Web — Landing & Legal Pages

Static site for:

- `/` — landing/home
- `/privacy-policy`
- `/terms`
- `/data-deletion`

No build step or dependencies. Pure HTML/CSS.

## Preview locally

```bash
cd ~/bino/DIR/deep-social-web
python3 -m http.server 8088
```

Open <http://localhost:8088/>. For clean paths without a trailing slash, test on Vercel or configure your static server accordingly.

## Deploy to Vercel

1. Create a new Vercel project from this folder (or push to a Git repo and import it).
2. Add a **new custom domain/subdomain** in Vercel; do not point the existing `deepsocial.tech` root away from the VPS.
   - Example: `legal.deepsocial.tech` or a new domain/subdomain.
3. Ensure the project is public (no deployment protection/password).
4. Update links in this repo that reference `https://deepsocial.tech/login` if the dashboard URL changes.
5. Verify the domain root in Google Search Console (DNS or HTML verification).

## URL checklist for Google Cloud / Meta Developers

After deploying to your new domain (for example `https://legal.deepsocial.tech`):

| Setting | URL |
|---|---|
| Home page | `https://<domain>/` |
| Privacy Policy | `https://<domain>/privacy-policy` |
| Terms of Service | `https://<domain>/terms` |
| Data Deletion (Meta) | `https://<domain>/data-deletion` |

Google Cloud OAuth Branding: add the domain root to **Authorized domains** too, and verify ownership in Search Console.

## Add your new DNS

At your DNS provider, point only the new subdomain/domain to Vercel (CNAME/A per Vercel instructions). Keep `deepsocial.tech` and `media`/Dashboard records unchanged.

## Logo / app image

- `logo.png` (120×120, PNG, solid `#0f766e` background) is the exact logo shown in the site header and used as favicon.
- Upload the **same file** `logo.png` when Google Cloud asks for the OAuth app logo (120×120, max 1 MB) or when Meta asks for an app icon, so the registered image matches the website.

## Notes

- Legal text is a practical draft for this application and mentions Google/YouTube API Services Limited Use, Meta data deletion, TikTok, and Threads.
- Review the legal text and replace the contact email/business details if needed before submitting to Google or Meta.

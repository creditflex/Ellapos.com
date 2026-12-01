# ELLA POS website (ellapos.com)

Files:
- index.html: the whole website (home, products, pricing, Business Capital, partners, merchant and partner portal previews)
- favicon.svg: the ELLA "E" browser icon
- robots.txt: lets search engines index the site
- ELLA-Pitch-Deck.pdf: the investor pitch deck (download on the Investors page)

## Deploy on Render
1. Upload these files to the root of your GitHub repo (e.g. `ellapos-site`). The pitch deck slide pictures are built into index.html, so no folders are needed.
2. Render: New > Static Site > pick the repo. Build command: leave empty (or `echo done`). Publish directory: `.`
3. Settings > Custom Domains: add `ellapos.com` and `www.ellapos.com`.
4. GoDaddy DNS: delete the old `@` A record, any `www` CNAME and any AAAA records, and turn off forwarding. Then add:
   - A    @    216.24.57.1
   - CNAME www  <your-site>.onrender.com
5. Click Verify in Render. HTTPS is set up automatically.

To update the site later, replace the changed files in GitHub; Render redeploys on its own.

## Before announcing publicly
- Forms (demo requests, partner applications, Business Capital sign-ups) and the portals are previews: they save only in each visitor's browser. Connect them to email or a backend before launch.
- The card rate shown (2.75% + 15¢) is a placeholder until processing pricing is final.
- Have an attorney review the Business Capital disclaimer and partner terms.

## Form emails
Every form (Request a demo, reseller application, investor contact, Business Capital, checkout orders, partner leads, device requests) is emailed to support@ellapos.com through FormSubmit (formsubmit.co), a free form-to-email service.
1. Make sure the support@ellapos.com mailbox exists (GoDaddy email, Microsoft 365, Google Workspace, or a forwarding address).
2. Submit any form on the live site once. FormSubmit emails support@ellapos.com an activation message: click "Activate Form".
3. From then on, every submission arrives as an email; reply goes straight to the visitor.
To change the address, edit SUPPORT_EMAIL near "FORM EMAILS" in index.html.

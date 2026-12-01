# ELLA POS website (ellapos.com)

Files:
- index.html: the whole website (home, products, pricing, Business Capital, partners, merchant and partner portal previews)
- favicon.svg: the ELLA "E" browser icon
- robots.txt: lets search engines index the site
- ELLA-Pitch-Deck.pdf: the investor pitch deck (download on the Investors page)
- deck/: one image per slide for the deck viewer on the Investors page

## Deploy on Render
1. Upload these files AND the `deck` folder to the root of your GitHub repo (e.g. `ellapos-site`). On GitHub, drag the whole unzipped folder contents in at once so the `deck` folder comes along.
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

# ELLA POS website (ellapos.com)

Files:
- index.html: the whole website (home, products, pricing, Business Capital, partners, merchant and partner portal previews)
- favicon.svg: the ELLA "E" browser icon
- robots.txt: lets search engines index the site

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

## Pitch deck (private)
The deck is no longer on the website. Investors request it on the Investors page; the request arrives at support@ellapos.com and you email them the PDF. Delete ELLA-Pitch-Deck.pdf and the deck folder from the GitHub repo so the old public copy is gone.

## Home page video
The home page plays a background video from two files placed next to index.html:
- hero.mp4: a short, silent loop (about 10 to 20 seconds, 1280x720 or 1920x1080, under about 8 MB)
- hero.jpg: one still frame from it (shown on phones and while the video loads)
Until those files are uploaded, the home page shows a dark ELLA-colored background instead. Only use licensed, unwatermarked clips.

## Ask ELLA chat
The "Ask ELLA" button (bottom right) is a scripted sales assistant. It answers common questions using the prices set at the top of index.html, and books demos: each demo request is emailed to support@ellapos.com with the chat transcript, like the other forms. It calls no AI service, so it costs nothing to run and only says what's written in ASK_INTENTS in index.html. Edit answers there.

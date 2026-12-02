# Austin Coding Academy — static recovery

This is a static recovery of the last available WordPress version of
`austincodingacademy.com`, reconstructed from Internet Archive captures after
Bluehost began returning 403/406 responses.

## What works

- Recovered home, application, contact, mentorship, pricing, team, blog index,
  and one archived article.
- Local images, stylesheets, scripts, fonts, and internal navigation.
- Lead forms open the visitor's email application addressed to
  `info@austincodingacademy.com`; nothing is transmitted until the visitor
  sends the email.
- The former Hire a Grad link opens an email inquiry.

## Limitations

- This is not the WordPress backend. Posts, pages, and form recipients cannot
  be managed through wp-admin.
- Two archived blog cards remain as text because their article captures were
  unavailable.
- A small number of nonessential legacy assets were unavailable and were
  removed or left with graceful fallbacks.

## Production cutover

GitHub Pages is ready for `austincodingacademy.com`; `CNAME.production` contains
the production domain claim to enable at cutover. At Bluehost DNS, point the
apex A record to GitHub Pages and the `www` CNAME to `clofton.github.io`. Do not
change the existing Google Workspace MX records.

GitHub's current apex addresses should be confirmed in its Pages documentation
before changing DNS. Restore the original WordPress site instead if dynamic
lead-form submission and content management are required immediately.

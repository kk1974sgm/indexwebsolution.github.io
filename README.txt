INDEX WEB SOLUTION — GITHUB PAGES CONTACT PAGE

FILES
- contact.html: contact page styled to match the supplied index.html.
- thank-you.html: confirmation page after a successful form submission.

IMPORTANT: GitHub Pages hosts static files. It does not execute PHP and cannot safely send SMTP mail directly from browser code. This page uses FormSubmit as an external form relay, not your BigRock SMTP login.

ACTIVATE EMAIL DELIVERY
1. Upload contact.html and thank-you.html to the root of the GitHub repository that publishes your website (the same folder as index.html).
2. Commit and push the changes. Wait for GitHub Pages to publish.
3. Open https://indexwebsolution.com/contact.html (or your configured custom domain path).
4. Submit a test enquiry using an email address you can access.
5. FormSubmit should send an activation/confirmation email to contact@indexwebsolution.com. Open that mailbox using your BigRock webmail and approve/activate the form.
6. Submit another test enquiry and confirm it arrives in contact@indexwebsolution.com.

FORM CONFIGURATION
The form action is:
https://formsubmit.co/contact@indexwebsolution.com

The thank-you redirect is:
https://indexwebsolution.com/thank-you.html

If your live site uses www.indexwebsolution.com, change the _next hidden field in contact.html to:
https://www.indexwebsolution.com/thank-you.html

BIGROCK MAILBOX
Your SMTP host/ports are not used by this GitHub Pages version. Do not put your mailbox password in HTML or JavaScript. FormSubmit handles the form relay. Your BigRock mailbox remains the destination inbox.

If you do not receive the activation email, check spam/junk, verify that the mailbox is working in BigRock webmail, and check FormSubmit's current instructions. FormSubmit is a third-party service; review its privacy and service terms before collecting sensitive information.

TEST
- Test on desktop and mobile.
- Submit a test with all required fields.
- Confirm delivery and the thank-you redirect.
- If using GitHub Pages project-site hosting under a repository subpath rather than a custom domain root, adjust the _next redirect URL to the actual published URL.

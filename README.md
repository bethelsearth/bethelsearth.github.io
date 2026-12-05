Web Technologies Portfolio (static HTML + CSS)

Files:
- home.html — Landing page with featured projects
- lessons.html — Grid of lessons/projects
- lesson1.html, lesson2.html, lesson3.html — Individual lesson pages
- about.html — About the student and skills
- contact.html — Static contact form mockup
- css/styles.css — Styles for the site

How to view:
- Open `home.html` in your browser (double-click or use your editor's preview). No server is required since the site is static.

Notes:
- The contact form is a demo only and does not send messages. To enable submissions, host the files on a server and add server-side handling.
- To add more lessons, copy one of the `lesson*.html` files and update the title and content.

Hero banner
- Add a banner image to the top half of the home page by placing `images/banner.jpg` next to the HTML files.
- The hero already uses inline background-image: `style="background-image: url('images/banner.jpg');"` on `index.html` and `home.html`.
- If the image is missing, the CSS gradient overlay will still display, so nothing will break.

# headway-ieor.github.io

Source for [headway-ieor.github.io](https://headway-ieor.github.io), the working log for
**headway**, a Kanjurmarg interchange study run in IE 301 (Operations Analysis) at IEOR,
IIT Bombay.

One file, `index.html`. No build step, no generator, no dependencies. GitHub Pages serves it
as it is. To change the site, edit the HTML and push to `main`.

`brand/` holds the logo assets. The mark in the page header is inlined as SVG so it inherits
the text colour; the files in `brand/` are there for slides, reports and the favicon.

## Updating the log

The page is organised so that new work has an obvious home:

- **Where the work stands** holds the four open pieces. When one lands, swap its `is-open`
  class and `open` chip for the marker that fits (`is-observed` / `observed` for something we
  counted, `is-forecast` / `forecast` for something from a DPR), and replace the placeholder
  text with the result.
- **Log** takes a new `.entry` at the top for anything worth recording, newest first.
- Update the date in the `.updated` block whenever you push.

The status markers are the point. Keep what we measured, what a forecast says, and what we
read off a public source visibly separate.

Contact: harshitsingh@iitb.ac.in

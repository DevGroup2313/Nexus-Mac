NEXUS  |  the page's checks

Two checks, run with Node and Playwright against the page served from this folder
(any local web server, for example: python3 -m http.server 8195):

  node tests/check_page.js   http://127.0.0.1:8195/nexus.html [where the pictures go]
  node tests/check_sphere.js http://127.0.0.1:8195/nexus.html [where the pictures go]

check_page.js: no errors; the side bar folds away and comes back, and the fold is kept
across a new start; the top bar's fold; About; Help; the narrow widths.
check_sphere.js: the sphere as one key: every part of it lifts under a mouse, sinks
when pressed, and a press on it opens the next device, turning the sphere to bring
that device's jewel to the front; Motion: Still; the keyboard; a finger.

Each line says PASS or FAIL; the last line counts them. They use the page's example
home only (invented devices); they read and write nothing of anyone's.

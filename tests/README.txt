NEXUS  |  the page's checks

Four checks, run with Node and Playwright against the page served from this folder
(any local web server, for example: python3 -m http.server 8195):

  node tests/check_page.js   http://127.0.0.1:8195/nexus.html [where the pictures go]
  node tests/check_sphere.js http://127.0.0.1:8195/nexus.html [where the pictures go]
  node tests/check_door.js   http://127.0.0.1:8195/nexus.html [where the pictures go]
  node tests/check_rooms.js  http://127.0.0.1:8195/nexus.html [where the pictures go]

check_page.js: no errors; the side bar folds away and comes back, and the fold is kept
across a new start; the top bar's fold; About; Help; the narrow widths.
check_sphere.js: the sphere as one key: every part of it lifts under a mouse, sinks
when pressed, and a press on it opens the next device, turning the sphere to bring
that device's jewel to the front; the knot at its heart plays and shows no card (from 0.4);
Motion: Still; the keyboard; a finger.
check_door.js: the door at the start (from 0.3): the constellation by default, the sphere
and the vault chosen under Display (from 0.4 the door has no chooser of its own), and kept
from one start to the next; going in through each, and the sound for entering Nexus, once;
Someone else; the knot in the top bar opening the door again; the light at its corner; the
switch that opens straight to the app; the Guide and Help; the keyboard; Motion: Still; the
app behind the door out of reach and its drawings at rest; eight window sizes, each door;
and the sphere and the vault standing whole in the window at six of a computer's sizes, a
shorter window never showing a larger figure (from 0.7).
It draws with WebGL in software (Chromium's SwiftShader), so it is slower than the others.
check_rooms.js: the rooms (from 0.5): each opens at its top, with its name in the window's
title, its mark of the example (but the Guide and Settings) and a key back to Home; every
key in every room answers; the keys that change what a room shows; Home's keys that lead to
the rooms; the keyboard's focus; Settings, whose choices are kept and can be forgotten;
Display, which stays open while its choices are pressed; the name of a switch under Alerts,
which turns it (from 0.6); and nothing spilling sideways at four widths, by day and by night.
The door stands over the page at each start: check_page.js, check_sphere.js and
check_rooms.js set it aside after each load, as they check the page behind it.

Each line says PASS or FAIL; the last line counts them. They use the page's example
home only (invented devices) and the door's own two places (You, Someone else); they
read and write nothing of anyone's.

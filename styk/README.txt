Styk Studio — stick-figure animation clone (GPL-3.0-or-later, see src/styk/LICENSE).

Contents
  index.html   The runnable app (single file: UI + animation engine, no build step).
  main.pjs     Perchance generator metadata (only needed on perchance.org).
  src/styk/    Verbatim mirror of StykAnimate-App by filippocalippo
               (https://github.com/filippocalippo/StykAnimate-App, GPL-3.0-or-later).
               The shipped app references its stylesheet + theme script; see
               src/styk/ATTRIBUTION.md for porting notes.

Run it
  Serve this folder over http, e.g.:  python3 -m http.server 8000
  then open http://localhost:8000/index.html
  (Opening index.html directly via file:// also works for the core app.)

License: GPL-3.0-or-later. Keep LICENSE + ATTRIBUTION.md with redistribution.

# QuASI Inc. website

Static site for Quantum & Autonomous Sensing Innovations Inc., served with GitHub Pages.

- `index.html`: home page
- `tools/`: browser calculators (noise budget, MAD simulator). Plain JavaScript, no build step.
- `notebooks/`: open notebooks (`.ipynb` plus rendered `.html`) and `quasimag.py`
- `code/quasimag.py`: shared Python module (MIT licence)

Notebook data: DAF-MIT AIA open flight data for magnetic navigation research, https://doi.org/10.5281/zenodo.4271803 (public domain).
Put `Flt1002-train.h5` and `Renfrew_1.h5` in `notebooks/data/` (or set `MAGNAV_DATA`) to re-run them.


## Custom domain

The consulting site uses `quasi.fly`; `www.quasi.fly` points to the same GitHub
Pages site. The tracked `CNAME` file is required when deploying from `main`.

Cloudflare DNS (DNS only, TTL Auto):

- `A @ 185.199.108.153`
- `A @ 185.199.109.153`
- `A @ 185.199.110.153`
- `A @ 185.199.111.153`
- `CNAME www loughlin-t.github.io`

GitHub Pages issues the HTTPS certificate; enable Enforce HTTPS after issuance.
The consulting site is hosted by GitHub and does not require the Windows host
running the GIC simulator. `gic.quasi.fly` is a separate Cloudflare Tunnel route
and Access application; changing the consulting site must preserve that record.

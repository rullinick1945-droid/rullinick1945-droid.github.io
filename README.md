# Solar EV Charging — GitHub Pages public-key hosting

Domain: rullinick1945.github.io
Repo to create on GitHub: `rullinick1945.github.io` (public)

Upload these files exactly as laid out here, preserving the path:
- `.nojekyll` (empty — stops Jekyll ignoring the `.well-known` folder)
- `index.html`
- `.well-known/appspecific/com.tesla.3p.public-key.pem` — the fleet public key
  from the current Micro VM (192.9.165.64, set up 27 Nov 2026 13:07 AEDT).
  This is the PUBLIC key only. The private key stays on the VM and must
  never be uploaded here.

After enabling GitHub Pages, verify in a browser:
https://rullinick1945.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
It must show the PEM text starting `-----BEGIN PUBLIC KEY-----`.

Then in the Tesla developer app, the application domain is
`rullinick1945.github.io`, and partner registration uses that domain.

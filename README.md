# neogp-jwks

Public JSON Web Key Set for neoGP's NHS Spine integration (dev/sandbox).

Served as a static file via GitHub Pages so NHS England APIM can verify
JWTs signed by the corresponding private key (held off-repo, never committed).

- JWKS URL: https://abbasq.github.io/neogp-jwks/jwks.json
- Algorithm: RS512
- kid: neogp-dev-1

To rotate: generate a new keypair, add the new public key (with a new kid)
to jwks.json alongside the old one, deploy, then remove the old key once
nothing references it.

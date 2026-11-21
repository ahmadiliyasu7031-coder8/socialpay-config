# SocialPay permanent configuration

`config.json` contains public routing information only. Never place API keys, passwords, session secrets, or backup tokens here.

- `server_url`: current HTTPS Railway backend origin. Change this when Railway changes.
- `gateway_url`: stable Cloudflare Worker `workers.dev` URL. Set this once after deploying the Worker; it normally stays unchanged.
- `version`: increase when changing configuration.

`go.html` accepts:
- `?ref=REFERRAL_CODE` -> `/r/REFERRAL_CODE`
- `?path=%2Ftasks` -> `/tasks`
- Any additional query parameters are preserved.

The GitHub Pages address is a link launcher, not the API proxy. The Cloudflare Worker is the stable app/API origin.

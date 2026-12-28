## openGym

openGym is a self-hosted gym and body-weight tracker. Your data stays in a folder on your server.

## Features

- Routines over a library of more than 5,600 exercises with animated demos
- Workout logging with progression rules, estimated 1RM and muscle maps
- Offline use and sync across devices
- Imports from Strong, Hevy, FitNotes and Anneal
- iPhone and Android apps that can connect to this server

## First Run

**Create your own profile before sharing the address: the first profile becomes the administrator.** Signup is open to anyone who can reach the app. To close it, create your profile, then enable **Invite only** and generate codes from the admin dashboard.

## Passkeys and Address

Browsers allow passkeys only over HTTPS, so expose the app on a domain to use them. Over `http://IP:port`, keep **Password sign-in** enabled and create your profile with a password.

openGym accepts sign-in from one address only: the domain when the app is exposed, otherwise `IP:port`. To use a Runtipi local domain instead, disable the open port.

Choose the final address before people register. Passkeys are bound to the hostname, so changing it invalidates them. Before a change, keep **Password sign-in** enabled and have everyone set a password in **Settings > Account**: they can then sign in at the new address and add a new passkey.

Before disabling **Password sign-in**, make sure every profile, including the administrator, has a passkey. A profile that has only a password is locked out.

## Exposing the App

- **Disable the open port.** Anyone who reaches it from a trusted Docker range can forge their address and avoid the per-address sign-in limit. The limit per profile still applies.
- **Trusted proxy addresses** covers the usual Docker networks. Narrow it to the Runtipi network, or change it if yours is outside `172.16.0.0/12`.
- **Behind Cloudflare**, set **Visitor address source** to Cloudflare. Otherwise its visitors share one sign-in limit.

## AI Assistants (MCP)

openGym can give an AI assistant access to your plans and workouts at `https://<your domain>/mcp`. Enable **AI assistant connection (MCP)**, then choose one:

- **Claude or ChatGPT on the web and phone:** add the address as a custom connector and sign in to openGym. The app must be reachable from the internet over HTTPS.
- **Local clients such as Claude Code:** create a token in **Settings > Integrations > API tokens** and send it as `Authorization: Bearer ogt_...`. This also works on a LAN address.

You choose what each assistant can see or change. To cut off one assistant, revoke its token in the same settings.

- **Turning the option off** makes `/mcp` unavailable to every assistant. Tokens are not revoked: they work again if you turn it back on, and still give access to the openGym API. The MCP container keeps running, using about 50 MB of memory.
- **Runtipi authentication:** leave it disabled for this app. Assistants and the phone app cannot pass its login page.
- **Behind Cloudflare**, refused requests to `/mcp` are limited per Cloudflare address, not per visitor. Requests with a valid token do not count.

## Data

Everything is stored in `data` inside the app data folder, including profiles, workouts, uploads and the session key. Back up that folder.

## Links

- [Website](https://opengym.ch)
- [Self-hosting guide](https://github.com/DuarteSantos8/openGym/blob/main/docs/SELF_HOSTING.md)
- [Source code](https://github.com/DuarteSantos8/openGym)

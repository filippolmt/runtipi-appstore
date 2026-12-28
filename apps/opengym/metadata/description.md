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

Choose the final address before people register. Passkeys are bound to the hostname, so changing it invalidates them. Before a change, have everyone set a password in **Settings > Account**: they can then sign in at the new address and add a new passkey.

## Data

Everything is stored in `data` inside the app data folder, including profiles, workouts, uploads and the session key. Back up that folder.

## Links

- [Website](https://opengym.ch)
- [Self-hosting guide](https://github.com/DuarteSantos8/openGym/blob/main/docs/SELF_HOSTING.md)
- [Source code](https://github.com/DuarteSantos8/openGym)

# SignBridge Counter

ASL-to-text for service desks, built solo for the Sign-Speak IRIS 5 Hackathon.

Live: https://signbridge-counter-frank-da00.vercel.app

## What it does
A Deaf customer at a clinic, bank or shop counter uploads a short ASL clip. The page
translates it with Sign-Speak IRIS 5 into large-print English with timed segments for
staff, then staff type a reply and show it back at large size. No customer account.

## Try it
Open the live link (or `index.html`), paste a Sign-Speak **publishable** key
(`s8k_pk_...`, kept only in the tab, never saved — never paste a secret key into a
browser), choose a short ASL video clip, and press "Translate with IRIS 5".
A clearly labelled demo mode shows sample output and makes no API call.

## How the API is used
Per docs.sign-speak.com: `POST /v1/files` with `purpose=input` sent before the file
part → poll `GET /v1/files/{id}` until `ready` → `POST /v1/sign/translations` with
`{"model":"iris.5.glance","input":{"file_id":...}}` and an Idempotency-Key → poll
`GET /v1/sign/translations/{id}` until `completed` → show `text` and `segments`.
The uploaded file is then deleted with `DELETE /v1/files/{id}` (best effort).
The page itself stores nothing.

## New work / disclosure
All new during the hackathon submission period: the counter workflow, the IRIS 5
integration, and the accessible two-way large-print display. AI assistance disclosed.
Only use ASL video with the consent of the people in it.

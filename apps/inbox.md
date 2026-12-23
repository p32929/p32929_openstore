---
title: inbox
icon: screenshots/inbox/icon.png
screenshots:
  - screenshots/inbox/1.png
  - screenshots/inbox/2.png
  - screenshots/inbox/3.png
  - screenshots/inbox/4.png
  - screenshots/inbox/5.png
  - screenshots/inbox/6.png
category: Communication
kind: personal
summary: Your own Gmail-style inbox for every address on your domain. Free, self-hosted, with Cloudflare Email Routing and zero npm packages
tags: [Email inbox, Self-hosted, Catch-all email, Cloudflare Email Routing, Cloudflare Worker, Custom domain, Node.js, No dependencies, Privacy]
website: https://github.com/p32929/inbox
source: https://github.com/p32929/inbox

platforms:
  Web: https://github.com/p32929/inbox
---

inbox is your own inbox for every address on your domain. Send mail to `anything@yourdomain.com` and it lands in one clean, Gmail-style web inbox that you run yourself. You don't create addresses ahead of time: a new address shows up in the sidebar the moment its first mail arrives.

What makes it different: unlimited addresses for free, so you can use a different one for every site you sign up to and see who leaked your address. Cloudflare Email Routing receives the mail for free, and a tiny Worker passes each message to your own server, so there is no mailbox to pay for. Every message is stored on your own machine, and the server uses only Node's built-in modules, with nothing to install.

1. **Gmail-style layout:** an address sidebar, a message list and a reader side by side.
2. **One sidebar entry per address,** made by itself, with message counts.
3. **Attachments as cards,** with picture previews and one-click download.
4. **Safe HTML mail:** shown in a locked-down frame with no scripts, and outside images stay off until you press **Show images**.
5. **Names, subjects and file names in any language.**
6. **Star messages,** with a **Starred** view across every address.
7. **Select, delete selected, and delete all** for one address, each with a confirm step.
8. **Light and dark mode,** and no page reloads.
9. **Works on phones:** the sidebar slides in from a menu button.
10. **Show original** and **download the message (.eml)**, plus a JSON API with an API key for scripts.

## Set it up

You need a domain on Cloudflare, Node.js 18 or newer, and a way to give your machine an HTTPS address, like a Cloudflare Tunnel.

1. Start the server with `./run.sh`. On first start it makes a password, an API key and a shared secret next to `server.js`.
2. Give it a public HTTPS name, like `inbox.yourdomain.com`, pointing at `127.0.0.1:8095`.
3. In Cloudflare, create a Worker from `worker.js`, and add `INBOX_URL` and the `INGEST_SECRET`.
4. Turn on Email Routing for your domain and set the catch-all route to **Send to a Worker**.
5. Open your inbox address, sign in with the password, and send yourself a test mail.

It only receives mail; sending from your domain needs a mail relay and isn't included. Mail can be up to 30 MB per message.

---
title: email_inbox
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
summary: Your own Gmail-style inbox for every address on your domain. Free and always on, as one Cloudflare Worker with a startup password
tags: [Email inbox, Self-hosted, Catch-all email, Cloudflare Email Routing, Cloudflare Worker, Custom domain, D1, No dependencies, Privacy]
website: https://github.com/p32929/email_inbox
source: https://github.com/p32929/email_inbox

platforms:
  Web: https://github.com/p32929/email_inbox
---

email_inbox is your own inbox for every address on your domain. Send mail to `anything@yourdomain.com` and it lands in one clean, Gmail-style web inbox. You don't create addresses ahead of time: a new address shows up in the sidebar by itself when its first mail arrives.

What makes it different: unlimited addresses for free, so you can use a different one for every site you sign up to and see who leaked your address. The whole app is one Cloudflare Worker with a D1 database on the free plan, so there is no server, tunnel or computer of yours that has to stay on. The mail sits in a database in your own Cloudflare account, behind a startup password, and the app uses no npm packages.

1. **Gmail-style layout:** an address sidebar, a message list and a reader side by side.
2. **One sidebar entry per address,** made by itself, with message counts.
3. **Attachments as cards,** with picture previews and one-click download.
4. **Safe HTML mail:** shown in a locked-down frame with no scripts, and outside images stay off until you press **Show images**.
5. **Names, subjects and file names in any language.**
6. **Star messages,** with a **Starred** view across every address.
7. **Select, delete selected, and delete all** for one address, each with a confirm step.
8. **Light and dark mode,** and new mail appears on an open page by itself.
9. **Works on phones:** the sidebar slides in from a menu button.
10. **Show original** and **download the message (.eml)**, plus a JSON API with an API key for scripts.

## Set it up

You need a domain on Cloudflare and Node.js 22 or newer on your computer, only to run these commands in the project folder.

1. Sign in with `npx wrangler login`, then make the database: `npx wrangler d1 create email_inbox` and `npx wrangler d1 execute email_inbox --remote --file schema.sql`.
2. Put the app online with `npx wrangler deploy`.
3. Set your password with `npx wrangler secret put STARTUP_PASSWORD`. The same command changes it later.
4. Turn on Email Routing for your domain and set the catch-all rule to **Send to a Worker**, `email-inbox`.
5. Open your inbox address, sign in with the password, and send yourself a test mail.

It only receives mail; sending from your domain isn't included. Mail can be up to 25 MB per message.

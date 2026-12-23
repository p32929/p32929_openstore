---
title: SendMoney2Me
icon: screenshots/sendmoney2me/icon.png
screenshots:
  - screenshots/sendmoney2me/1.png
  - screenshots/sendmoney2me/2.png
category: Finance
kind: personal
summary: A simple web page that lists every way to send money to Fayaz, like bank, bKash and more. Fork it to make your own payment links page
tags: [Send money, Payment links, bKash, Bank transfer, Donation, React, Material UI, GitHub Pages, Open source]
website: https://p32929.github.io/SendMoney2MeV1/
source: https://github.com/p32929/SendMoney2MeV1
license: MIT

platforms:
  Web: https://p32929.github.io/SendMoney2MeV1/
---

SendMoney2Me is a small web page that lists every way someone can send money to Fayaz Bin Salam, so there is one link to share instead of typing account numbers again and again.

1. **Pick where you are sending from:** choose Bangladesh or Worldwide.
2. **See every way to pay** from there, like bKash, bank transfer, Payoneer and more, with the account details.
3. **Works on phone and desktop.**

It is made with React and Material UI and runs on GitHub Pages.

This version is no longer being worked on, and a newer one is planned. You are free to use it however you want: fork it, put your own payment details in `src/Components/Constants.js`, and it becomes your own payment links page.

## Run it yourself

```bash
git clone https://github.com/p32929/SendMoney2MeV1.git
cd SendMoney2MeV1
npm install
npm start
```

To put it online, run `npm run predeploy` and then `npm run deploy`.

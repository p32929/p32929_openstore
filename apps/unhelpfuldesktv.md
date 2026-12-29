---
title: Unhelpful Desk
icon: screenshots/unhelpfuldesktv/icon.png
screenshots:
  - screenshots/unhelpfuldesktv/1.png
  - screenshots/unhelpfuldesktv/2.png
category: Entertainment
kind: personal
summary: Very bad advice for your tech. The link-in-bio page for Unhelpful Desk, with its funny videos and every app you can watch them on
tags: [Unhelpful Desk, Link in bio, Funny videos, Short videos, YouTube, TikTok, Instagram, GitHub Pages, Tailwind CSS]
website: https://p32929.github.io/unhelpfuldesktv/
source: https://github.com/p32929/unhelpfuldesktv

platforms:
  Web: https://p32929.github.io/unhelpfuldesktv/
---

Unhelpful Desk is a channel of funny videos with very bad advice for your tech. Please do not follow it. This is its link-in-bio page. Instead of one link that only goes to one app, it shows the Unhelpful Desk videos with their thumbnails, and for each one every place you can watch it. People come here from any social profile and pick the app they already use.

1. **The latest video at the top,** with its date and a "Watch it on" list.
2. **Every video,** newest first, with its thumbnail and title. The videos up to December 1, 2026 are older true stories, and the page says so.
3. **Every place to watch each one:** tap a video to see its links, like YouTube, TikTok, Instagram, Facebook, Threads, Pinterest or Tumblr.
4. **A direct link to one video:** `?v=<slug>` opens that video straight away, handy for sharing.
5. **Follow links** to all Unhelpful Desk profiles, plus the WhatsApp channel, the Telegram channel and the Discord server, in one place.
6. **Light and dark mode.**

## Follow Unhelpful Desk

[YouTube](https://www.youtube.com/@unhelpfuldesktv), [TikTok](https://www.tiktok.com/@unhelpfuldesktv), [Instagram](https://www.instagram.com/unhelpfuldesktv/), [Facebook](https://www.facebook.com/unhelpfuldesktv), [Threads](https://www.threads.com/@unhelpfuldesktv), [Pinterest](https://www.pinterest.com/unhelpfuldesktv/), [Tumblr](https://www.tumblr.com/unhelpfuldesktv), [LinkedIn](https://www.linkedin.com/in/unhelpfuldesktv/), [Medium](https://medium.com/@unhelpfuldesktv), [Dev.to](https://dev.to/unhelpfuldesktv), [Telegram](https://t.me/unhelpfuldesktv) and [Discord](https://discord.gg/xPVwhUertj).

## How it works

It is one static page with no build step and no server. `index.html` is the whole page, `videos.json` holds the list of videos, `thumbs/` has the thumbnails and `brand/` has the logo and header pictures. To add a video, add it to `videos.json`, add its thumbnail to `thumbs/`, and push. GitHub Pages puts the change online.

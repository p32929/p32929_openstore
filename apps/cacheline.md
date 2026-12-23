---
title: CacheLine
icon: screenshots/cacheline/icon.png
screenshots:
  - screenshots/cacheline/1.png
  - screenshots/cacheline/2.png
category: Entertainment
kind: personal
summary: The link-in-bio page for CacheLine, short funny tech stories with real facts. Every video, and every app you can watch it on
tags: [CacheLine, Link in bio, Tech stories, Short videos, YouTube, TikTok, Instagram, GitHub Pages, Tailwind CSS]
website: https://p32929.github.io/cacheline/
source: https://github.com/p32929/cacheline

platforms:
  Web: https://p32929.github.io/cacheline/
---

CacheLine is a channel of short, funny tech stories with real facts. This is its link-in-bio page. Instead of one link that only goes to one app, it shows every CacheLine video with its thumbnail, and for each one every place you can watch it. People come here from any social profile and pick the app they already use.

1. **The newest story at the top,** with its date and a "Watch it on" list.
2. **Every video,** newest first, with its thumbnail and title.
3. **Every place to watch each one:** tap a video to see its links, like YouTube, TikTok, Instagram, Facebook, X, Threads, Pinterest or Tumblr.
4. **A direct link to one video:** `?v=<slug>` opens that story straight away, handy for sharing.
5. **Follow links** to all CacheLine profiles, including the WhatsApp channel, in one place.
6. **Light and dark mode.**

## How it works

It is one static page with no build step and no server. `index.html` is the whole page, `videos.json` holds the list of videos, `thumbs/` has the thumbnails and `brand/` has the logo. To add a video, add it to `videos.json`, add its thumbnail to `thumbs/`, and push. GitHub Pages puts the change online.

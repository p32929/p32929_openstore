---
title: Blackline
icon: screenshots/blackline/icon.png
screenshots:
  - screenshots/blackline/1.png
category: Productivity
kind: personal
summary: Black out text in PDFs and images in your browser. The covered text is removed, not hidden, and nothing is ever uploaded
tags: [PDF redaction, Redact PDF, Black out text, Remove metadata, Privacy, Offline, No upload, GDPR, PWA]
website: https://p32929.github.io/blackline/
source: https://github.com/p32929/blackline
license: Source-available

platforms:
  Web:
    - version: "1.0.0"
      date: 2026-09-21
      changelog: First release
      url: https://p32929.github.io/blackline/
---

Blackline blacks out text in a PDF so it is really gone, not just covered up. It runs fully in your browser, so the file never leaves your computer.

A black box drawn in Preview, Acrobat or Word sits on top of the text. The words are still in the file, and anyone can select and copy them. Blackline rebuilds every page as a flat image with your boxes burned in, then writes a fresh PDF from those images, so there is no text left to recover.

1. **Real redaction:** the covered words are never written into the new file.
2. **Nothing is uploaded:** your own browser opens the file. Turn off your wi-fi and it still works.
3. **Metadata removed:** title, author and other details come out empty, and images lose their EXIF and GPS data.
4. **Images too:** JPEG, PNG and WebP, as well as PDF. Scans work the same as digital documents.
5. **No account, no install, no extension:** one page, one file in, one file out.
6. **Install it and use it offline:** after the first visit it works with no connection.

## How to use it

1. Open https://p32929.github.io/blackline/
2. Drop a PDF or an image onto the page.
3. Drag across anything you want removed. A black box appears; click the × to undo one.
4. Press **Redact & download**.

It is free for documents up to 3 pages, with no watermark and no sign-up. Longer documents need a licence key from https://p32929.gumroad.com/l/blackline

The code is source-available, not open source: you may read it, run it on your own machine and use the hosted tool. See the LICENSE file in the repo.

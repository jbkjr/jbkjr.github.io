---
title: plex-archive privacy policy
description: How plex-archive, a personal backup tool, accesses, uses, and stores Google Drive data.
date: 2026-12-23
# Left out of the Explorer, search, graph, RSS feed, and sitemap (see contentIndex.tsx).
unlisted: true
---

_Last updated: December 23, 2026_

plex-archive is a personal tool that Jack Koch uses to store his own media files in his own Google Drive and copy them back when needed. It isn't offered to the public.

**What it accesses.** With permission from the Google account's owner, plex-archive can view, create, change, and delete only the Google Drive files it creates or that the owner opens with it. It can't see anything else in the account's Drive.

**How it uses that access.** It uploads files the owner chooses, checks that each upload matches the original, lists what's stored, and downloads files when the owner asks.

**What it stores.** The files are stored in the owner's Google Drive. On the owner's computer, the tool keeps the Google sign-in token and a list of archived titles with their sizes and dates. Restored files are also saved there.

**What it shares.** Nothing. Files move directly between the owner's computer and Google Drive, using the open-source program rclone. There's no plex-archive server, and no analytics or advertising. The data isn't sold, shared with anyone else, or used to train AI models. Google handles files in Drive under [its own privacy policy](https://policies.google.com/privacy).

**Google's data rules.** plex-archive's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Keeping and deleting data.** Archived files stay in Google Drive until the owner deletes them. The owner can remove the tool's access at any time in [Google Account settings](https://myaccount.google.com/connections), and can delete the token and list from the computer.

**Changes and contact.** Any changes will be posted on this page. Questions can be sent to [plex-archive@jbkjr.com](mailto:plex-archive@jbkjr.com).

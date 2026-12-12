# Repo setup sheet: musalem/easyvouch-mini

Copy-paste values for the GitHub settings page. Nothing here needs code.

---

## 1. Create the repo

- Owner: **musalem** (personal account; an org is not needed)
- Name: **easyvouch-mini**
- Visibility: **Public**
- Initialize with: **Add a README** → no (you will upload the one prepared)
- Add .gitignore / license: **none**
- **Do not** enable GitHub Pages for this repo. The site stays on `musalem.github.io/easyvouch`.

## 2. Description (paste in "About", top right of the repo page)

```
EasyVouch Mini: Windows app for managing MikroTik RouterOS servers and generating, designing and printing hotspot, User Manager and Broadband vouchers. Arabic and English.
```

Character count: 178 of GitHub's 350 limit.

## 3. Website field (in "About")

```
https://musalem.github.io/easyvouch/mini.html
```

## 4. Topics (Settings → About → Topics, one at a time)

```
mikrotik
mikrotik-routeros
routeros
hotspot
hotspot-voucher
voucher-generator
user-manager
pppoe
broadband
isp
network-management
windows
arabic
easyvouch
```

14 topics, all lowercase, within GitHub's 20 limit. These are what GitHub search and the "related repositories" sidebar match on.

## 5. Files to upload

| File | Where |
| --- | --- |
| `README.md` | repo root |
| `screenshots/` folder (m1.png … m12.png, 12 files) | repo root |
| `mini-og.png` | the **easyvouch** repo root, next to mini.png (it is the og:image the new head block points to) |

The screenshots are the same 12 images already in `easyvouch/screenshot/`. Copying them into this repo makes the README render them, and gives this repo real visual content, which search and AI crawlers both pick up.

## 6. Social preview

Repo → Settings → General → Social preview → **Upload** → `mini-og.png` (1200×630).
This is the image that appears when the repo link is shared.

## 7. License

Leave it as **no license file**. GitHub then shows "No license", which correctly means all rights reserved for a paid product. The README already carries the commercial terms.

If you prefer an explicit file, create `LICENSE` with:

```
Copyright (c) 2026 Mustafa Shaheen — MusaleM for Software. All rights reserved.

EasyVouch Mini is commercial software. This repository contains product
documentation and screenshots only. No source code is published, and no
permission is granted to copy, redistribute, modify or reverse engineer the
software. Activation keys are issued per machine. A 7-day trial is available
from https://musalem.github.io/easyvouch/mini.html
```

## 8. Profile

- Pin **easyvouch-mini** and **easyvouch** on your profile (Customize your pins).
- The profile repo `musalem/musalem` is currently empty. Adding a README there makes your profile page say what you build. A 6-line version:

```markdown
### Mustafa Shaheen — MusaleM for Software

I build practical Windows tools for MikroTik and network operators.

- **[EasyVouch Mini](https://github.com/musalem/easyvouch-mini)** — MikroTik voucher manager for Windows
- **[EasyVouch](https://github.com/musalem/easyvouch)** — the product family and site
- **[MusaleM Store](https://github.com/musalem/store)** — the software store

Site: https://musalem.github.io/easyvouch/
```

## 9. When you are ready for releases (you said later)

- Tag the first release `v1.21` and attach `EasyVouch.Mini.v1.21.zip` as the asset.
- The README currently sends people to the website for the trial download. Once the release exists, replace that step 1 line with a link to `../../releases/latest`.
- Also bump `softwareVersion` in `mini-head.html` to the released version.

## 10. After the repo is public

- Google Search Console (you already have the verification file `google2764a1dea4968ad4.html` in the easyvouch repo): submit `https://musalem.github.io/easyvouch/sitemap.xml` and request indexing for `mini.html`.
- Add the site to Bing Webmaster Tools. There is no Bing verification file in the repo today, and Bing also feeds ChatGPT search.
- Then the part that actually moves ranking: a post on the MikroTik forum, r/mikrotik, and a YouTube demo with a title containing "EasyVouch Mini". A repo and a page with no links to them stay near the bottom.

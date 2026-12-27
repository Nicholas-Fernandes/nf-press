# How to Add New Press Coverage or Awards
**Nicholas Fernandes — nf-press archive**

---

## Overview

All archived PDFs and images are stored directly inside this GitHub repository under `articles/` so they never expire and can be viewed inline on the site or directly on GitHub.

The site reads from one file: `manifest.json`. Adding new press or an award = upload the file to `articles/` and add one entry to `manifest.json`.

---

## Step-by-step

### 1. PDF or Image / Award Certificate (hosted directly in Git)

1. Upload your PDF or image into the matching folder under `articles/`:
   - `articles/bright-bloom/` (Real Estate)
   - `articles/memmzyhealth/` (Memmzy Health press & awards)
   - `articles/creditsage/` (CreditSage press)
   - `articles/personal/` (Personal awards & recognition)
2. Open `manifest.json` on GitHub and click the pencil icon to edit
3. Add an entry inside `"articles": [ ... ]` (you can also use the **+ Add Entry** button on the live site to generate the JSON):

```json
{
  "id": "bb-4",
  "sectionId": "realestate",
  "business": "Bright Bloom",
  "title": "Article Headline Here",
  "publication": "Publication Name",
  "date": "2026-12-27",
  "type": "pdf",
  "file": "articles/bright-bloom/bb-4-article-headline.pdf",
  "link": "https://original-article-url.com",
  "acquired": false
}
```

For an **Award**, use `"sectionId": "awards"` and optionally include `"awardCategory"` (e.g. `"Alumni Honor"`, `"Grant Winner"`, `"Pitch Competition"`, `"Accelerator"`, `"Hackathon Winner"`).

### 2. YouTube / Podcast Video

```json
{
  "id": "p-v4",
  "sectionId": "personal",
  "business": "Nicholas Fernandes",
  "title": "Video or Episode Title",
  "publication": "Channel or Show Name",
  "date": "2026-12-27",
  "type": "video",
  "mediaType": "Podcast",
  "url": "https://www.youtube.com/watch?v=VIDEOID",
  "link": "https://www.youtube.com/watch?v=VIDEOID",
  "acquired": false
}
```

---

## Section IDs

| Section | `sectionId` |
|---|---|
| Real Estate (Bright Bloom) | `realestate` |
| Awards & Recognition | `awards` |
| Businesses & Ventures | `businesses` |
| Podcasts & Media | `personal` |

---

## Live site

**https://nicholas-fernandes.github.io/nf-press/**

Changes go live ~60 seconds after committing to `main`.

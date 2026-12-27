# How to Add Press, Awards & Media (Owner-Only)

Only you (as the owner of `Nicholas-Fernandes/nf-press`) can add new entries. Visitors cannot add or edit anything on the public site.

## Fastest Way: 1-Click Form in GitHub (30 seconds)

Bookmark this link:
**https://github.com/Nicholas-Fernandes/nf-press/actions/workflows/add-press.yml**

1. Click **Run workflow** (top right).
2. Fill in **Title**, **Publication**, **Date** (`YYYY-MM-DD`, or leave blank for today), **Venture**, **Section**, and **Entry type**.
3. For a **news article (`type: pdf`)**: just paste the **Live URL** and leave `file_path` blank — GitHub Actions automatically captures a full browser PDF with the URL & date header, generates the card thumbnail, updates `manifest.json`, and publishes live in ~60 seconds.
4. For an **award photo or already-saved PDF**: first drag-and-drop the file into `articles/personal/` (or the matching venture folder) in GitHub, then paste that path into `file_path` and run the workflow.
5. For a **YouTube/Spotify video or podcast (`type: video`)**: paste the URL into `link` and run the workflow.
6. Check **Highlight as the top Latest Feature spotlight?** if you want it featured at the top of the page.

---

## Manual Option (Optional)

You can also upload files directly to `articles/` and edit `manifest.json` in GitHub's web editor. Every commit to `main` automatically deploys to **https://nicholas-fernandes.github.io/nf-press/**.

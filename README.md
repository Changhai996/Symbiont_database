# Symbiont Database

A collaborative, GitHub-backed catalogue of **insect ↔ bacterium symbioses**.
Anyone can view the live data; editors with a GitHub Personal Access Token
can modify records and the changes are committed straight back to this repo,
so the **commit log itself is the audit trail** (who changed what, when).

* Live app: <https://Changhai996.github.io/Symbiont_database/>
* Source: <https://github.com/Changhai996/Symbiont_database>
* Single-file static site (`index.html`) — no build step, no backend.

---

## 1. Repo layout

```
.
├── index.html                  ← the app (open this in a browser)
├── data/
│   ├── index.json              ← list of record ids + repo metadata
│   ├── references.json         ← DOI / URL mapping
│   └── records/
│       ├── r01.json
│       ├── r02.json
│       └── …r37.json           ← one file per record
├── README.md
└── .gitignore
```

Each `data/records/rNN.json` looks like:

```json
{
  "id": "r01",
  "symbiont": "Acetobacter pomorum",
  "symbiontTaxid": "",
  "host": "Drosophila melanogaster",
  "hostTaxid": "",
  "localization": "E",
  "symbiosisType": "Gut",
  "hostFunction": "Nutrition",
  "symbiontAccession": "",
  "hostAccession": "",
  "reference": "",
  "note": "",
  "_meta": {
    "modifiedBy": "Changhai996",
    "modifiedAt": "2025-06-05T00:00:00Z",
    "commitSha": "abc1234…"
  }
}
```

`_meta` is **auto-managed by the app** — do not edit by hand. It records who
last touched the file, when, and the commit that wrote it.

---

## 2. One-time setup (already done for this repo)

1. Created the GitHub repo `Changhai996/Symbiont_database`.
2. Created the `data/`, `data/records/` folders with the initial 37 records.
3. Enabled **GitHub Pages** → branch `main`, root `/` so the app is served
   at <https://Changhai996.github.io/Symbiont_database/>.

If you ever need to redo the seed:

```bash
# from inside the project root
git clone https://github.com/Changhai996/Symbiont_database.git
cd Symbiont_database
mkdir -p data/records
# generate the JSON files (see the sym.py / gen_data2.py helpers)
# …
git add data/
git commit -m "seed: initial 37 symbiont records"
git push origin main
```

---

## 3. For collaborators — how to edit

### 3.1 Open the app
Go to <https://Changhai996.github.io/Symbiont_database/>.

### 3.2 Create a GitHub Personal Access Token (PAT)
1. Visit <https://github.com/settings/tokens?type=beta>.
2. **Generate new token** → **Fine-grained**.
3. Token name: anything (e.g. `symbiont-editor`).
4. **Repository access**: select `Changhai996/Symbiont_database` only.
5. **Permissions → Repository → Contents: Read and write**.
6. Generate, copy the token (starts with `github_pat_…`).

> The token is stored only in **your** browser's `localStorage` — it is never
> sent anywhere except `api.github.com`. Sign out to clear it.

### 3.3 Sign in
1. Click **Sign in (GitHub)** → paste the PAT → **Sign in with PAT**.
2. The app auto-pulls the latest data from the repo.

### 3.4 Edit
* **+ Add** a new record, or click **Edit** in any row.
* The **Edit summary** field becomes the Git commit message.
* Save stages the change locally (the row turns yellow).
* Multiple edits can be batched into a single push.

### 3.5 Push
1. Click **Push changes** → review the staged list → edit the commit message.
2. **Commit & push**. Each record creates one Git commit. The conflict check
   uses GitHub's SHA tag, so if someone else pushed a change to the same
   file after your last pull, you'll get a clear 409 error and can re-pull.

### 3.6 View history
Click **History** → pick `data/records/r01.json` (or any other file) to see
who committed what and when, with direct links to the diff on GitHub.

---

## 4. Read-only mode

If you only want to **view or download** data, you don't need a PAT:

* The app silently fetches `data/index.json` and each `data/records/rNN.json`
  from `raw.githubusercontent.com` on first load.
* You can **Export HTML / CSV / JSON** and **Download accession lists** /
  **Download genomes (FASTA)** from the action bar.

---

## 5. Optional: OAuth (for a hosted version you control)

If you host the app on your own domain and want users to sign in via
"Sign in with GitHub" instead of pasting a token, register an OAuth App
(<https://github.com/settings/applications/new>) and paste the Client ID in
the OAuth tab of the sign-in modal. The current build only **initiates** the
OAuth flow — the redirect handler (`?code=…`) needs a small backend or
GitHub Action to exchange the code for an access token, because the
client_secret cannot live in the browser. See [TODO: oauth-handler.md] when
this is set up.

For our use case (a small group of trusted collaborators), **the PAT path is
simpler and recommended.**

---

## 6. Local development

The app is a single static file. To preview it locally:

```bash
cd /Users/duanchanghai/Downloads/tools/Symbiont
open index.html            # macOS — opens in default browser
# or:
python3 -m http.server 8000  # then visit http://localhost:8000
```

You can edit the file, refresh the browser, and changes appear immediately.

---

## 7. Versioning

* `v1` — initial password-protected static HTML
* `v2` — black/white/blue theme, references, two accessions, two function
         columns, HTML export
* `v3` — English UI, taxid/accession cleared for user verification
* `v4` — **collaborative GitHub-backed edition** (this version)

To compare versions:

```bash
git diff v3..v4 -- index.html
```

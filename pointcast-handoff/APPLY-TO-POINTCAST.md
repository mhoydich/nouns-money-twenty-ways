# PointCast `/chain/posters/` Merge Guide — Publish All (28 New Posters + 8 Art Notes)

Rebased & verified cleanly against `mhoydich/pointcast` `main` `ff701c3db8c62210234ea1eb0922975056c9f2cd` (`git apply --check` passed).
Adds **2 editions / 28 original CC0 posters / 8 companion art notes / 3 print-ready PDFs** (19 → 21 editions, 174 → 202 posters):

1. **`public/chain/posters/twenty-ways/`** — *Twenty Ways to Be Rich* (`R01`–`R20`, 20 archival styles × 20 unique CC0 whole Nouns, `posters.pdf`, `social.jpg`, `index.html`)
   - `manifest.json` SHA-256: `72b19c550bcc3d1883110bce556d68bd6b2a4dce6b67c0f25113d6eeea16e8ca`
2. **`public/chain/posters/prosperity-press/`** — *Prosperity Press* (`W01`–`W08`, 8 Library of Congress posters + 8 engraved 2:1 companion art notes `note/W01–W08.png` + `posters.pdf` + `notes.pdf` + 2027 Digital Whisper interactive slot press `index.html`)
   - `manifest.json` SHA-256: `6cdce32abed51be81272f0cd05f360c51aad4f8e29bd7fc6aaa167d64d3793fb`
3. **`pointcast-handoff/wall-integration-all-28.patch`** (`30847` bytes, SHA-256 `4e0d83b5e6175f1efb465b407d3c4331cd75053e68313ed315e53fe69e4c5bea`)

## One-Minute Merge Steps (Pull Directly From This Public Repo)
```bash
git clone --depth=1 https://github.com/mhoydich/nouns-money-twenty-ways.git /tmp/nm28
mkdir -p public/chain/posters/twenty-ways public/chain/posters/prosperity-press
cp -R /tmp/nm28/art /tmp/nm28/thumb /tmp/nm28/manifest.json /tmp/nm28/posters.pdf /tmp/nm28/social.jpg /tmp/nm28/index.html public/chain/posters/twenty-ways/
cp -R /tmp/nm28/prosperity-press/. public/chain/posters/prosperity-press/
git apply /tmp/nm28/pointcast-handoff/wall-integration-all-28.patch
# Stamp twenty-ways/manifest.json and prosperity-press/manifest.json on Devnet-2 -> receipt.json
```

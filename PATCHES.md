# arabic-patches.json — how KLAUS installs translations

KLAUS reads this file live (cached 5 min). Adding a game needs no launcher build.

Per entry:
- `id`, `name`, `version`, `credits` (leave ""), `description`
- `games`: `[{ "shop": "steam", "objectId": "<steam app id>" }]`
- `titles`: store titles, for duplicate catalogue cards with other ids
- `installMode`: `"zip"`
- `url` + `sha256` + `sizeBytes`: one zip, extracted into the target folder
- `parts`: files downloaded one by one (each `url`, `path`, `sha256`, `sizeBytes`).
  `"archive": true` = archive or split volume (`x.7z.001`, `x.7z.002` …), extracted instead of copied.
  GitHub release assets max 2 GB each; host big ones as **pre-release** assets.
- `remove`: game files to delete (backed up, restored on uninstall)
- `base`: `"exe"` (folder of the game exe) or `"root"` (game install root)
- `anchor`: relative path that must exist; KLAUS walks up to 3 folders from the exe to find it
- `subfolder`: optional sub-folder of the target
- `requires`: tools installed first if `detect` file is missing
  (`githubRepo` + `assetPattern` for latest release, or `url` + `sha256`)
- `minAppVersion`: older KLAUS builds hide the entry

Rule: translation only. Intro, logos, loading screens, posters and credits stay original; no team credits.

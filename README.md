# ensemble-plugin-template-sample

Official starter template for Ensemble `.er` plugins released via **GitHub Releases** and verified by `Ensemble-by-MizProject/ensemble-plugin-scan-ci`.

## Sample Plugin: `ao3_pacing_coach`

`plugins/ao3_pacing_coach.er` demonstrates a least-privilege, read-only pacing helper:

- Scans chapter paragraphs on `@on_chapter_change`, toolbar click, and context menu click.
- Highlights long paragraphs (`> 80` words) with non-destructive `editor.add_overlay` markers and `linter.report_warning` diagnostics.
- Displays a compact `ui.*` summary window with a `Re-scan Chapter` callback button.
- Updates the editor status badge via `status.set_badge`.
- Demonstrates safe, offline URL validation via `http.inspect_link("https://archiveofourown.org")` without requiring `allowNetwork: true`.
- Performs zero clipboard reads and zero chapter writes.

## Repository Layout

```text
.
├── .github/workflows/plugin-release.yml
├── plugin-manifest.json
├── plugins/
│   └── ao3_pacing_coach.er
├── LICENSE
└── README.md
```

## Declared Permissions (`plugin-manifest.json`)

| Key | Value | Reason |
|---|---|---|
| `allowEditorRead` | `true` | Read plain text, chapter title, and word count |
| `allowEditorWrite` | `false` | Never modifies chapter HTML or Work Skin CSS |
| `allowEditorOverlays` | `true` | Add/clear non-destructive paragraph overlays |
| `allowLinterDiagnostics` | `true` | Report pacing warnings in the Diagnostics panel |
| `allowStorage` | `false` | Stateless |
| `allowUi` | `true` | Render the summary window and refresh button |
| `allowNetwork` | `false` | No outbound network requests |
| `allowBrowser` | `false` | Does not open external browser URLs |
| `allowedDomains` | `[]` | No external domains needed |

## Releasing a Version

1. Bump `# @version:` in `plugins/ao3_pacing_coach.er` and `"version"` in `plugin-manifest.json` using strict SemVer (`MAJOR.MINOR.PATCH`).
2. Run a pull request check so `Ensemble-by-MizProject/ensemble-plugin-scan-ci@v1` verifies static hygiene, manifest accuracy, and all 6 behavioral probes.
3. Push a matching annotated tag (`git tag -a v1.0.0 -m "Release v1.0.0" && git push origin v1.0.0`).
4. On a passing verdict, `.github/workflows/plugin-release.yml` publishes these four release assets:
   - `ao3_pacing_coach.er`
   - `plugin-manifest.json`
   - `behavioral-audit-report.json`
   - `SHA256SUMS.txt`

## Local Verification

```bash
python3 /path/to/ensemble-plugin-scan-ci/scripts/run_action.py \
  --plugin-file plugins/ao3_pacing_coach.er \
  --manifest-file plugin-manifest.json \
  --output-dir dist/plugin-release
```

Note: Skills (`SKILL.md`) use a separate repository pipeline (`Ensemble-by-MizProject/ensemble-skillchecks-ci`). Plugins MUST be distributed via versioned GitHub Releases.

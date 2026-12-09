# Drift sperrt: Pflicht-Check in der CI (url-shortener)

Teil des Changes `drift-sperrt` (Proposal, Tasks und Specs in `ecke-lt-landscape/openspec/changes/drift-sperrt/`), Variante a „Sperrklinke“ (Inhaber, 2026-10-25). Basis: `origin/master` von url-shortener.

## Warum
Modell (`twin.json`) und Specs sollen nicht still gegen den Code driften; heute zeigt der Twin Drift nur an.

## Was
- Neuer Workflow `.github/workflows/twin-check.yml` (Kopie der Vorlage aus ecke-lt-landscape): bei Pull Request, als Vorstufe des Deploys (`workflow_call`) und bei Pushes auf `master`, die nicht deployen; ruft `scripts/twin-check url-shortener=. --basis <before bzw. PR-Basis>`. Je Push genau ein Lauf.
- `.github/workflows/deploy.yml`: Job `twin-check` (`uses: ./.github/workflows/twin-check.yml`, `secrets: inherit`), `needs` am Deploy-Job.
- Neue Struktur-Drift dieses Repos sperrt den Deploy; Bestand, Hinweise und Abdeckung (z.B. Szenarien ohne Test) nie. Notausgang: Trailer `Drift-Ok: <Grund>` im Kopf-Commit; die Drift bleibt dann „quittiert“ im Twin.

## Auswirkungen
- Dateien: `.github/workflows/twin-check.yml`, `.github/workflows/deploy.yml`, ADR `docs/adr/2026-10-25-drift-sperrt.md`. Das Manifest ändert sich nicht (der Workflow erscheint als Pipeline im Betrieb).
- Voraussetzung: Der Inhaber nimmt url-shortener in das Token „github/twin-read“ auf (Contents und Metadata lesen) und setzt `gh secret set TWIN_READ_TOKEN -R eckelt/url-shortener`.

## Alternativen
Gewählt: Variante a „Sperrklinke“; b „Nur melden“ und c „Stufen je Bereich“ verworfen, Abwägung im ADR.

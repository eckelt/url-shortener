# Neue Struktur-Drift sperrt Push und Deploy (Sperrklinke); der Check kommt als dünne Workflow-Kopie in jedes Repo

Status: angenommen
Datum: 2026-10-25
Change: drift-sperrt
Variante: a

## Kontext
Specs und Modell sollen nicht still gegen den Code driften. `build-twin` rechnet Drift aus und zeigt sie (Explorer, oao.ecke.lt), aber nichts hält einen Push auf; `change-branch abschluss` sperrt nur Werkbank-Changes und nur für Fundstellen-Drift und Zyklen. Zugleich muss sich Bestandssoftware einbinden lassen, und Neues muss man ausprobieren dürfen („No Tech Debt ist auch keine Lösung“). Die Prüflogik (`build-twin`, Schemas, `landscape.yaml`) liegt im privaten Repo `eckelt/ecke-lt-landscape`; blog und url-shortener sind öffentlich, die übrigen Repos privat. Das Konto ist ein Nutzerkonto (keine Organisation, keine Konto-Secrets). Deploys laufen per CI, der Inhaber setzt nur Secret-Werte. Actions-Minuten privater Repos und das GitHub-Abruflimit sind knapp, aber kein Grund, eine Prüfung auszusetzen: gespart wird durch Bauweise, nicht durch Pausen.

## Entscheidung
Gesperrt wird nur neue Struktur-Drift gegenüber der Basis eines Pushs bzw. Pull Requests (Sperrklinke); Bestand, Hinweise und Abdeckungs-Drift (z.B. `szenario-ohne-test`) sperren nie. Jedes Repo bekommt dafür `.github/workflows/twin-check.yml` als Kopie einer Vorlage aus `templates/twin-check.yml`, die `eckelt/ecke-lt-landscape` mit `TWIN_READ_TOKEN` auscheckt und `scripts/twin-check` aufruft; der Deploy hängt per `needs` am Check, Notausgang ist der Trailer `Drift-Ok: <Grund>`.

## Betrachtete Optionen

### Sperrregel (Varianten der Werkbank)
- **a) Sperrklinke (gewählt).** Für: Bestandssoftware und heutige Altlasten blockieren nichts, trotzdem kann Drift nur sinken; Knoten ohne Spec bleiben frei; Deploys hängen am Check. Wider: Bestand wird nie erzwungen abgebaut; der Check baut zwei Aggregate und braucht stabile Drift-Schlüssel ohne Zeilennummern (gibt es seit `drift_key`). Grund der Wahl: einzige Variante, die „driftet nicht weiter“ garantiert, ohne vorher aufräumen zu müssen.
- **b) Nur melden.** Für: kein Risiko für Deploys, kleinster Umbau. Wider: erfüllt „driftet garantiert nicht“ nicht, rote Hinweise werden übersehen, Deploys laufen auch bei kaputtem Modell. Verworfen.
- **c) Stufen je Bereich (`aus`/`melden`/`sperren`, `spike/**` meldet).** Für: feinste Steuerung. Wider: Stufen sind Konfiguration, die gepflegt werden muss; in `sperren`-Bereichen blockiert auch Bestand, vor dem Umschalten muss aufgeräumt werden. Verworfen; als spätere Feinsteuerung über der Sperrklinke denkbar.

### Bereitstellung
- **Dünne Kopie + zentrales Skript per Checkout (gewählt).** Für: funktioniert für öffentliche und private Repos gleich; die Logik ändert sich zentral, ohne Kopien anzufassen; lokal identisch aufrufbar. Wider: Secret `TWIN_READ_TOKEN` in sieben weiteren Repos (auch öffentlichen; Fork-PRs sehen es nicht); Kopien können veralten (abgefangen durch die Warnung „Vorlage veraltet“). Grund der Wahl: einzige Option ohne neues Repo oder Sichtbarkeitsänderung, die alle Repos erreicht.
- **Wiederverwendbarer Workflow (`workflow_call`) aus ecke-lt-landscape.** Für: eine Datei. Wider: aus einem privaten Repo nur für private Repos desselben Kontos teilbar, also nicht für blog und url-shortener; der aufgerufene Workflow bräuchte trotzdem ein Token zum Lesen der Landscape. Verworfen.
- **Composite Action in einem neuen öffentlichen Repo.** Für: versionierbar, für alle Repos aufrufbar. Wider: Werkzeug-Code würde öffentlich bzw. dupliziert, eigener Release-Fluss, die Landscape-Daten brauchen ohnehin ein Token. Zurückgestellt bis zur Veröffentlichung des Werkzeugs.
- **Prüfung in der Landscape-CI, Status zurück ans Produkt-Repo.** Für: kein Secret in Produkt-Repos. Wider: Rückkanal mit Schreibrecht auf alle Repos, Verzögerung, der Deploy kann nicht per `needs` darauf warten. Verworfen.
- **Volle Kopie der Prüflogik in jedes Repo.** Für: keine Abhängigkeit. Wider: Kopien von `build-twin`, Schema und Landscape driften selbst. Verworfen.

## Folgen
- Neues Secret je Repo (`gh secret set TWIN_READ_TOKEN -R eckelt/<repo>`), ein Token mit einem Ablauf für alle.
- Ein Fehler in `twin-check` kann alle Deploys aufhalten; dagegen helfen Tests und der Notausgang `Drift-Ok`.
- Quittierte Drift bleibt im Twin sichtbar, bis Modell bzw. Spec nachgezogen sind.
- Je Push läuft der Check genau einmal (eigenständig oder als Vorstufe des Deploys), Antworten von GitHub kommen aus einem Zwischenspeicher.

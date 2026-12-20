# Strumenti di compilazione

Unica dipendenza sull'host: **Docker** (Docker Desktop su macOS/Windows). Nessuno script bash da lanciare a mano.

## Compilare
Dalla radice del progetto, identico su macOS, Linux e Windows (anche PowerShell):

    docker compose run --rm latex mod01-base/00_intro_da_gis_a_qgis_09_2023.tex

Il PDF viene scritto in `mod01-base/dist/`. La prima volta l'immagine viene costruita (alcuni minuti).

Opzioni dopo il percorso: `--clean` (svuota `dist/`), `--skip-name-check`.
Ricostruire l'immagine dopo modifiche al Dockerfile: `docker compose build`.

## Controllo nomi file
`tools/docker/check-filenames.sh` segnala nomi problematici tra sistemi diversi
(spazi, caratteri speciali, estensioni maiuscole, collisioni maiuscole/minuscole).

- `NAME_CHECK=warn` (default): stampa e prosegue. `error`: interrompe. `off`: salta.
  Esempio PowerShell: `$env:NAME_CHECK="error"; docker compose run --rm latex ...`
- Bypass per una sola esecuzione: `--skip-name-check`.
- Regole: variabile `RULES` e funzioni `rule_*` nello script; si può lanciare da solo
  su qualsiasi cartella: `bash tools/docker/check-filenames.sh . --rules spaces`.

## Dev Container (VS Code)
`.devcontainer/` apre il progetto nello stesso ambiente, con LaTeX Workshop.
Su host Linux i file creati dal Dev Container risultano di root.

## Struttura
    compose.yaml                      punto d'ingresso
    tools/docker/Dockerfile           immagine TeX Live
    tools/docker/build-tex.sh         logica di build (gira nel container)
    tools/docker/check-filenames.sh   controllo nomi (isolato)
    .gitattributes                    fine riga LF per script e sorgenti
# Build pubblicate

Il sito (`https://dvdred.github.io/simple-web-games/`) serve l'arcade più l'ultima
build di PumpWars caricata come **asset di release**: i binari non entrano in
git, il workflow `.github/workflows/pages.yml` li scarica e li scompatta in
`pumpwars/`.

**Perché questo file esiste**: GitHub Pages lega ogni build al commit del repo,
e un `workflow_dispatch` sullo stesso commit viene considerato un doppione (il
deploy risponde «success» ma il sito non cambia). Ogni ripubblicazione di
PumpWars aggiunge quindi una riga qui: è il commit che fa ricostruire il sito, e
insieme la traccia di cosa è in linea.

| pubblicata | gioco | tag di release | zip |
|---|---|---|---|
| 2026-12-05 17:44 | PumpWars 0.31.0+114 | `pumpwars-0.31.0-114` | 41.542.333 B |
| 2026-12-05 20:58 | PumpWars 0.32.1+117 | `pumpwars-0.32.1-117` | 43.118.931 B · sha256 `92ae745d…` |

## Cosa contiene 0.32.1+117

- il pulsante **FEEDBACK SULLA RUN** della fine run apre
  `pumpwars/feedback/`, la pagina dei collaudi che vive accanto al gioco, con la
  run nel frammento dell'URL (`#run=…`): niente token, niente dati nei log;
- i **bug** hanno una strada sola, la issue su GitHub (`issues/new?template=pumpwars-feedback.yml`):
  il form della pagina non li accetta;
- **segnalazioni, note e idee** finiscono nel registro, servito dal Worker
  `pumpwars-feedback` (Cloudflare + D1).

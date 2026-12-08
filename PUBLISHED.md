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
| 2026-12-05 22:27 | PumpWars 0.33.0+119 | `pumpwars-0.33.0-119` | 43.119.790 B · sha256 `3646964c…` |
| 2026-12-05 23:28 | PumpWars 0.34.0+120 | `pumpwars-0.34.0-120` | 43.119.987 B · sha256 `67a3b670…` |
| 2026-12-06 14:21 | PumpWars 0.35.0+121 | `pumpwars-0.35.0-121` | 43.129.919 B · sha256 `4a9abb33…` |
| 2026-12-06 15:03 | PumpWars 0.36.0+122 | `pumpwars-0.36.0-122` | 43.132.146 B · sha256 `fd4bbd0a…` |
| 2026-12-06 19:19 | PumpWars 0.36.1+123 | `pumpwars-0.36.1-123` | 43.132.755 B · sha256 `4f441d4f…` |
| 2026-12-06 20:44 | PumpWars 0.36.2+124 | `pumpwars-0.36.2-124` | 43.132.882 B · sha256 `5896a319…` |
| 2026-12-08 22:56 | PumpWars 0.40.0+128 | `pumpwars-0.40.0-128` | 43.238.236 B · sha256 `7b112866…` |

## Cosa contiene 0.40.0+128

- **il livello 2, il deserto**, con il **tornado che attraversa lo schermo**: entra
  da fuori a sinistra, spazza la fascia dei nemici ed esce a destra in **18 s**
  (~46 px/s), e la tromba è il **20% più grande** della prima versione (216 px);
- **la rotazione è uno shader**, non un atlante: ogni riga della sprite 132×192
  scivola in orizzontale in funzione della quota e del tempo, arrotondata al
  pixel, piede fermo e cima che sbandiera. Attorno: strato posteriore in
  controfase, 26 granelli di sabbia in orbita dentro il cono, gonna a terra e
  getto di polvere quando un corpo viene sbalzato;
- **vento in loop** per tutto l'evento, spento all'uscita del nodo;
- **boss del deserto più robusto** e **rifornimento con UFO**, raggio e suoni
  prima del primo boss;
- 🐛 **il tornado fantasma**: al livello 1, che non dichiara l'evento, ne partiva
  uno **invisibile** alla 3ª ondata che catturava e sbalzava comunque i corpi.
  Ora un livello senza il blocco `tornado` non ce l'ha, e senza sprite l'evento
  si annulla invece di esistere senza farsi vedere;
- 63 controlli in `make test-tornado` (erano 34), e il PNG della tromba ha un
  costruttore deterministico (`art/build_tornado_funnel.py --check`) dentro
  `make check-art`.

## Cosa contiene 0.36.2+124

- **il joystick non compare più sui PC, davvero.** La 0.36.1 aveva corretto il
  rilevamento del dito nel browser, ma `Main` accendeva il layer con il solo
  stato del gioco (`set_active(state == PLAYING)`): in partita i comandi
  comparivano su qualunque macchina. Ora l'unico ingresso è
  `TouchControls.set_playing(playing)`, che dentro applica
  `playing and is_touch_device()` — dimenticarsi il controllo del dispositivo
  non è più possibile;
- **`?diag=1` porta `ta=`** accanto a `touch=`: il primo dice se il layer è
  acceso adesso, il secondo se il gioco crede di avere un dito. Erano diversi
  (0 e 1) ed era il difetto;
- 87 controlli in `make test-touch`, quattro dei quali sul layer.

## Cosa contiene 0.36.1+123

- **sul PC i comandi mobile non compaiono più.** Nel browser
  `DisplayServer.is_touchscreen_available()` è `"ontouchstart" in window`, che su
  Chrome desktop è vero anche senza un dito: da lì joystick, tasti e HUD mobile
  su qualunque PC. Ora sul web contano `navigator.maxTouchPoints > 0` **e**
  `(pointer: coarse)`: un portatile col touchscreen ma col trackpad resta a
  tastiera, un telefono no;
- **lo schermo intero automatico torna a essere solo del telefono**: la
  migrazione ricalcola il default col segnale giusto (`display_v2`), quindi chi
  l'aveva acceso per errore su un PC torna in finestra;
- `?diag=1` porta anche `touch=0/1`, per capire da che parte sta il gioco senza
  guardare lo schermo.

## Cosa contiene 0.36.0+122

- **sul telefono lo schermo intero parte da solo**: la voce SCHERMO INTERO nasce
  accesa su un dispositivo col dito, e un salvataggio vecchio la accende una
  volta sola (chi la spegne poi resta in finestra). Il browser accetta la
  richiesta solo dentro un gesto, quindi parte al primo tocco; su iOS Safari,
  dove l'API non esiste, si resta in finestra senza insistere;
- **F11 e la riga di OPZIONI leggono il salvataggio**, non lo stato del motore:
  nel browser `DisplayServer` non sa di essere a schermo intero;
- **reflect: la pipeline di pubblicazione adesso parte dalla release**. I run
  nati dall'evento `release` fallivano in 1 secondo senza eseguire nessuno step
  perché l'ambiente `github-pages` accettava solo il branch `main`: aggiunta la
  policy dei tag `pumpwars-*`.

## Cosa contiene 0.35.0+121

- **sul telefono si gioca col dito**: joystick virtuale a sinistra (nasce sotto
  il pollice), FUOCO tondo a destra da tenere premuto, SPECIALE sopra di lui
  (l'ornitottero scatta, il leone carica l'onda), PAUSA in alto a destra e barra
  del nitro in alto a sinistra — solo su mobile, con l'HUD riposizionata;
- **menu e sottopannelli pilotabili col dito**: opzioni, scelta del livello,
  garage, classifica, istruzioni, officina. I veli decorativi non si mangiano
  più i click (era un difetto vero, anche col mouse: la scelta del livello non
  rispondeva e metà della schermata iniziale era morta);
- **a fine run un tocco riparte**; solo la targa FINE RUN porta al menu.

## Cosa contiene 0.34.0+120

- i mezzi hanno il colore che gli spetta nelle barre sotto i nomi: la
  **tartaruga è verde** (`#6BC24C`) e l'**assiolo è ciano** (`#5CF2F2`), presi
  dall'`accent` di `vehicles.json`, quindi alone in gioco e serbatoio seguono;
- nella pagina dei collaudi, col tipo **bug** il pulsante di invio non si spegne
  più: dice «APRI LA SEGNALAZIONE SU GITHUB» e apre la issue con la run e la
  nota già dentro (il link duplicato nel box informativo è sparito);
- tagline: «Gioca per lasciare un collaudo: un minuto, e il prossimo giro è
  migliore.»

## Cosa contiene 0.33.0+119

- la pagina dei collaudi è **di sola lettura**: il modulo compare solo quando ci
  si arriva dal gioco, con la partita nel frammento (`#run=…`); il Worker
  rifiuta con `400` un invio che non porta i numeri di una run, quindi la
  regola non è solo nell'interfaccia;
- dopo l'invio l'URL torna pulito (`history.replaceState`) e la pagina mostra la
  conferma: «indietro» porta al gioco, non a un modulo già usato — per un altro
  collaudo serve un'altra run;
- il registro ha un **pannello** (`/admin` sul Worker) per correggere, nascondere
  o cancellare una riga: accesso con parola d'ordine, cookie di 12 ore, freno ai
  tentativi. Non è linkato e non è nel pacchetto pubblico.

## Cosa contiene 0.32.1+117

- il pulsante **FEEDBACK SULLA RUN** della fine run apre
  `pumpwars/feedback/`, la pagina dei collaudi che vive accanto al gioco, con la
  run nel frammento dell'URL (`#run=…`): niente token, niente dati nei log;
- i **bug** hanno una strada sola, la issue su GitHub (`issues/new?template=pumpwars-feedback.yml`):
  il form della pagina non li accetta;
- **segnalazioni, note e idee** finiscono nel registro, servito dal Worker
  `pumpwars-feedback` (Cloudflare + D1).

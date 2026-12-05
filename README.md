# 🎮✨ Simple Web Games  
*Un arcobaleno di esperimenti, bug e idee troppo folli per restare chiuse nel cassetto.*

TL;DR
[![Arcade](https://img.shields.io/badge/🕹-Play%20Now-0f0)](https://dvdred.github.io/simple-web-games)

---

## 🌈 Cos’è questo posto?

Qui si trovano **giochi, prototipi, sketch interattivi** nati per giocare con il Web in tutte le sue forme:  
WebGL che fa paura, Canvas che danza, Service-Worker che sussurrano, CSS che si crede Unity.  
Ogni cartella è un **micro-universo** con la sua storia, il suo README e il suo *“e se…?”*.  
Niente build, niente framework obbligatori: apri l’`index.html` e **boom**, sei dentro.

---

## 🧪 Filosofia del laboratorio

1. **Fail fast, play faster** – se rompiamo qualcosa, almeno ci siamo divertiti.  
2. **Copy-paste è amore** – prendi, smonta, ricolora, rispedisci la PR.  
3. **Ogni bug è un feature seed** – documentalo, potrebbe diventare la meccanica del prossimo gioco.  
4. **Web = piattaforma infinita** – dal Game Boy CSS all’holodeck WebXR, tutto è lecito.

---

## 🪄 Cosa troverai (e cosa potrai inventare)

- **HoloDice Momento** 🎲 – dadi 3D che si fanno fotografare sulle facce.  
- **MatrixEscape 3D** 🕶️ – fuggi dal code-rain prima che il System ti mangi.  
- **PumpWars** 🛠️ – shooter steampunk a pixel art, **build di collaudo** in
  sviluppo: quindici ondate, un idrovettore da tenere in pressione. Desktop e
  tastiera; le segnalazioni vanno nelle issue (vedi
  [PUMPWARS-NOTICE.md](PUMPWARS-NOTICE.md)).  
- Prossimi idee? (chi le potrebbe scrivere sei tu):  
  – un platform che si gioca nel DOM inspector  
  – un rhythm-game che usa le Web Speech API per cantare gli enigmi  
  – un “idle clicker” che mina bitcoin… di carta nel Service Worker  
  – un visual-novel ipertestuale scritto solo in CSS counters  

---

## 🛠️ Tecnologie in libertà

Vanilla JS, WebGL, WebGPU, WebXR, WebAssembly (se ti va di compilare Doom in Rust), SharedArrayBuffer, WebCodecs, WebTransport…  
**Se esiste una API, qui deve diventare un gioco.**  

---

## 🚀 Come arriva qui la build di PumpWars

Il sito è statico e pubblicato da GitHub Actions: `main` contiene solo testo
(questo file, i giochi vecchi, i template delle issue), mentre la build del gioco
— **~70 MB di WASM e pacchetto** — vive in un **asset di release**. Così il repo
non cresce di 70 MB a ogni ripubblicazione.

1. Nel repo del gioco: `make publish-pages` → `tmp/pumpwars-web-<versione>.zip`
   (controlla che nel pacchetto non finiscano test né sorgenti).
2. `gh release create <tag> tmp/pumpwars-web-<versione>.zip`
3. Il workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml)
   prende lo zip dell'ultima release, lo mette in `pumpwars/` accanto
   all'arcade e pubblica su Pages.

La pagina delle segnalazioni è il modulo
[`.github/ISSUE_TEMPLATE/pumpwars-feedback.yml`](.github/ISSUE_TEMPLATE/pumpwars-feedback.yml);
il pulsante *FEEDBACK SULLA RUN* dentro al gioco apre lo stesso modulo già
compilato con versione, livello, punteggio e difficoltà.

---

## 🤝 Come partecipare

1. Forka, clona, apri la cartella `mie-idee-pazze`.  
2. Butta dentro il tuo esperimento (anche un singolo file `index.html` va benissimo).  
3. Scrivi un README mini-ma-gico: *“Cos’è, come si gioca, cosa non funziona, cosa sogno”.  
4. PR → review → merge → party! 🎉  

*(PS: ogni PR che aggiunge almeno un’emoji nel titolo ottiene +10 karma)*

---

## 📜 Regole di convivenza

Leggi il [CODE_OF_CONDUCT](CODE_OF_CONDUCT.md) – in sintesi: **rispetto, curiosità, niente gatekeeping**.  
Le issues sono spazio sicuro per domande da principiante e idee strampalateggianti.

---

## 🚀 Roadmap onirica

- [ ] Template “hello-web-game” con boilerplate minimal (HTML + CSS + JS)  
- [ ] Github Page automatica che fa da arcade gallery   
- [ ] Speedrun-contest: chi fa il gioco più assurdo in ≤ 13 KB?  
- [ ] Workshop “Web Game Jam” a tema *“API obsolete”*  

---

## 🎈 Ultima missione

Apri una cartella, lancia `python -m http.server 8000`, gioca.  
Se mentre giochi pensi *“e se…?”*, **quel “se” è già la prossima PR.**  

*See you in the source!* 👾

Done with Lulz by dvd.red@gmail.com
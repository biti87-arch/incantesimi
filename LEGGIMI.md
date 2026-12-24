# Libro degli incantesimi

Incantesimi dei personaggi della Collana (Vol. 4 Libro degli incantesimi 2.4.5, Vol. 2 Classi 2.5.21, Vol. 5 Libro dei Talenti 3.0): più personaggi, conosciuti con le R, preparati e slot del giorno, CD, livello di incantatore, raggi, durate e danni calcolati, bonus permanenti, metamagia, Concentrazione, pergamene e bacchette, regola opzionale dei Venti della magia (Forzare i Venti, tiro dei Venti, manifestazioni, effetti). Pensata per il telefono, con tema chiaro e scuro.

## Scaricare l'app
Nella pagina **Releases** del repository:
- **Android**: il file `Incantesimi-N.apk` (release `v1.0.N`). Scaricalo dal telefono e aprilo per installarlo.
- **Windows**: release `win-1.0.N`, versione *portatile* (doppio clic, niente installazione) o *installazione*.

Le app si ricompilano da sole a ogni aggiornamento del ramo `main`.

## Come si aggiorna quando cambia il manuale
1. Metti il .docx aggiornato in `sorgenti/docx/` (togli il vecchio) e scrivi il nome nuovo nelle costanti `VOL4`, `VOL2`, `VOL5` in cima a `parse_incantesimi.py`.
2. `python3 sorgenti/estrai_testo.py` → testo e paragrafi in `sorgenti/txt/` (non nel repo: si rigenerano)
3. `python3 sorgenti/parse_incantesimi.py` → `sorgenti/incantesimi.json`; le anomalie dei manuali vanno in `sorgenti/segnalazioni.txt` (vanno lette). La metamagia viene tutta dal Vol. 5 (61 talenti); se il Vol. 5 cambia il nome di un talento, aggiungere il vecchio nome a `META_RINOMINATI` in `template.html` (migrazione dei personaggi salvati).
4. `node sorgenti/test_motore.js` → test del motore di calcolo
5. `python3 sorgenti/build.py` → `www/index.html` (con un percorso come argomento scrive anche la versione web, da pubblicare come pagina di prova)

Le icone si rigenerano con `python3 sorgenti/icone.py`.

## Decisioni di design
Vedi `Incantesimi_app_design_v8.md` (Venti della magia: §15; metamagia dal Vol. 5: §7.1).

## Struttura
- `sorgenti/parse_incantesimi.py`: schede, liste numerate, tabelle del Cap. 1, sezione «Venti della magia (regola opzionale)» del Cap. 1 (testo, Forzare i Venti, 9 tabelle d12, tipo di ogni voce ricavato dal testo), controllo delle tabelle del Vol. 2, metamagia; in fondo `CORREZIONI` per le formule di danno che i modelli non riconoscono.
- `sorgenti/motore.js`: calcoli (slot, conosciuti, preparati, CD, livello di incantatore, raggi, durate, formule, metamagia, Concentrazione, oggetti), testati da `test_motore.js`.
- `sorgenti/template.html`: interfaccia (Personaggio · Oggi · Libro · Oggetti); i personaggi stanno nel `localStorage` con la chiave `libro-incantesimi-v1`.

## Licenza
Si può scaricare, usare e modificare gratuitamente; il programma e i testi originali non si possono vendere. Le regole di gioco sono distribuite con la Open Game License 1.0a. Dettagli in [LICENZE.md](LICENZE.md), testo completo in [OGL.md](OGL.md).

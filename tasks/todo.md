# TODO — Allenamento

## Sessione corrente (2026-12-07)
Obiettivo: audit completo, riorganizzazione sedute (più trazioni da fresco, zero sovrapposizioni Mar→Mer) e motori di progressione forza/corsa v2 basati su evidenze.
- [x] Audit codice, volumi e progressioni + verifica fonti scientifiche aggiornate (Seiler 2013, Casado 2023, Helgerud 2007, Scherr 2013, Seiler & Sylta 2017, Barnes & Kilding 2015, Grgic 2018, Schoenfeld 2019, Youdas 2010)
- [x] Nuova suddivisione sedute mantenendo i 5 giorni fissi e 1 solo cambio dischi (A: spinta/gambe/core · C: tirata pesante/spalle · B: parte alta completa + 2ª trazioni)
- [x] Motore corsa v2: alternanza Soglia 3×8′ / VO2max 4×4′ a serie fisse con autoregolazione VDOT su passo + RPE; giovedì 50–60 min alternato Z2+allunghi / progressivo; efficienza aerobica e passo ripetute nei Progressi
- [x] Motore forza v2: progressione distribuita realistica (+2 rip sui range pesanti), salita immediata con RIR ≥ 1, ponte `Tempo 3 s` prima dei salti >20% (`ohp`, `bcurl`), tetto zaino 19 kg, carico mediano (`workingKg`), switch `Giornata no (−1 serie)`, retrocompatibilità `logOf()`
- [x] Verifica automatizzata (12 test su tutti i casi e casi limite + verifica UI mobile)
- [x] Documentazione aggiornata (`CLAUDE.md`, `docs/decisioni/0003-...`, `docs/archivio.md`)
- [x] Push su `main` per pubblicare su GitHub Pages
- [x] Heat map muscolare anatomica interattiva (Fronte + Retro, 14 gruppi, 4 livelli termici chiaro/scuro, dettaglio al tocco) su ogni giornata e vista settimanale
- [x] Push su `main` per pubblicare la heat map
- [x] Fix storico dati e progressi: lookup cross-sessione + alias legacy (`pushup`, `roll`, `gcurl`) in `exHTML`/`progress`/`logOf`, fallback grafici corsa storici, vista `Storico` completa in Progressi, stato `Registrata` in Settimana
- [x] Restyling minimal-premium: 3 tab in basso (Guida spostata in alto a destra con struttura Strumenti → Il metodo → Approfondimento), via heat map settimanale, heat map giornaliera che si richiude da sola appena si inizia la seduta, barra strumenti compatta (`Riscaldamento` + `−1 serie`)
- [x] Push su `main` per pubblicare su GitHub Pages
- [x] Mini-database Supabase dedicato (`Allenamento` in org `Training`, `eu-central-1`): tabella `public.diary` con RLS `owner_only`, `disable_signup = true`, utente unico confermato, sync offline-first in `index.html`, test live di sicurezza RLS/Auth e sync cross-device passati
- [x] Push su `main` per pubblicare il sync cloud su GitHub Pages

## Backlog
- [ ] Peso del manubrio scarico: se serve, calcolare i dischi esatti da togliere il sabato
- [ ] Controllo sul diario reale esportato dal telefono dopo 3–4 settimane con le nuove soglie

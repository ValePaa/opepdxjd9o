# CLAUDE.md — Allenamento

## Cos'è
Scheda di forza e corsa di Valerio, sempre gli stessi 5 giorni ogni settimana, con progressione
autoregolata dal diario. Una pagina HTML statica pubblicata su GitHub Pages da usare dal telefono.

## Stack e comandi
- Un solo file, `index.html`: HTML, CSS e JavaScript senza dipendenze (font di sistema).
- Anteprima: si apre `index.html` nel browser.
- Online: https://valepaa.github.io/opepdxjd9o/ · repo `ValePaa/opepdxjd9o`, Pages dal ramo
  `main`. **Un push su `main` pubblica**: si fa solo quando Valerio lo chiede.

## Architettura in breve
- Quattro viste disegnate dal JavaScript (Oggi, Settimana, Progressi, Guida), con la barra in
  basso. All'apertura si vede sempre **Oggi**: la seduta del giorno già aperta.
- Giorni fissi (`PLAN`): Lun qualità (`q`), Mar Forza A (spinta, gambe e core), Mer Forza C
  (tirata pesante da fresco e spalle), Gio corsa base (`l`), Ven riposo, Sab Forza B (parte
  alta completa + 2ª seduta di trazioni a 72 h), Dom riposo. `SESS` descrive le sedute in
  coppie e `PLATES` il cambio dischi unico del sabato; `EX` descrive gli esercizi (serie,
  range `lo`–`hi`, attrezzo `eq`, `max`, `preStep`, varianti `lv`).
- **Forza (`prescribe()`):** progressione distribuita realistica (+2 rip totali sui range ≤12,
  +3 su 15, +1/serie su ≥20 o RIR 3+), salita immediata con RIR ≥ 1 (conferma solo a RIR 0),
  ponte automatico `Tempo 3 s` prima dei salti >20% (`ohp`, `bcurl`), micro-incrementi zaino
  fino a 19 kg poi varianti lente, settimana leggera dopo 2 settimane ferme, switch
  `Giornata no (−1 serie)` (`low.wN.S`), carico di seduta calcolato come mediana (`workingKg`).
  `logOf()` cerca nella seduta corrente e fa fallback su `A`/`B`/`C` per retrocompatibilità.
- **Corsa (`vdotState()`, `qPlan()`, `lPlan()`):** ritmi con formule VDOT di Daniels
  (`VDOT_PROVV` finché non c'è test o passo/RPE). Lunedì alterna Soglia `3 × 8 min` (`T`) e
  VO2max `4 × 4 min` (`I`) a serie fisse: il VDOT operativo si aggiorna da **passo medio + RPE**
  (RPE ≤ 7 al passo → sale; RPE 8–9 → conferma; 2 sedute fallite/RPE 10 → scende leggermente),
  con Test 5 km opzionale/suggerito. Giovedì 50–60 min (tetto 60 min + cap +10% km sui 30
  giorni), alternando `Z2 + 4 allunghi` e `Progressivo` (ultimi 15 min Medio `M`).
- **Progressi:** forza stimata (`series()`, Epley concatenato, `BW` 68 kg, push-up `BWSH` 0,64)
  + passo ripetute (asse invertito), efficienza aerobica (`velocità ÷ FC`), evoluzione VDOT.
- **Heat map muscolare (`dayMuscles()`, `weekMuscles()`, `heatmapHTML()`):** sagoma anatomica
  SVG Fronte + Retro (14 gruppi muscolari, 4 livelli termici in chiaro/scuro) su ogni giornata
  (calcolata live dalle serie effettive e dal tipo di corsa, si aggiorna con `Giornata no`) e
  mappa cumulativa settimanale nei giorni di riposo e in Settimana. Interattiva: tocco su un
  muscolo o pill per il dettaglio di esercizi/giorni.
- **Diario:** `localStorage` del browser (chiave `scheda-fc-2026`), esporta/importa JSON (mai
  nel repo). Settimane dal 2 novembre 2026. Gli id degli esercizi e le chiavi storiche
  (`w1.A.gsq.1.r`, `.kg`, `.lv`, `.rir`, `.dl`, `t5k1`, `w3.q.n`, `.reps`, `.test`, `.t5k`,
  `w3.l.pres`, `.min`, `.km`, `done.w1.A`, `lastExport`, `vdot`) restano compatibili; nuove
  chiavi: `wN.q.type`, `.rpe`, `.pace`, `wN.l.mode`, `low.wN.S`, `vdotManual`.

## Vincoli specifici
- Attrezzatura di Valerio: manubri regolabili fino a 25 kg per mano, coppia fissa da 3 kg,
  bilanciere da 16 kg con dischi aggiungibili, dischi 8 × 5 kg e 4 × 2,5 kg, panca piana,
  parallele, sbarra, rotella, zaino da 8,5 kg più bottiglie da 1,5 L, cyclette. Cambi dischi
  al minimo: martedì e mercoledì mai, sabato una volta sola a metà seduta. Un esercizio con i
  manubri si fa in coppia con uno che non li usa.
- Esercizi che Valerio non vuole: salti (jump squat, salto su una gamba), hip thrust su panca,
  leg curl con asciugamano, push-up con i piedi sulla panca, rollout con il bilanciere,
  esercizi unilaterali gambe con 50 kg.
- Ogni scelta di programmazione cita una fonte verificata nella sezione «Le evidenze».

## Documenti in `docs/`
- `docs/decisioni/0001-pubblicazione-su-github-pages-con-indirizzo.md` — perché la pagina è
  pubblica su GitHub Pages con indirizzo non indicizzato.
- `docs/decisioni/0002-scheda-fissa-con-progressione-calcolata-dal-diario.md` — passaggio dal
  blocco fisso 8 settimane alla scheda fissa con progressione dal diario.
- `docs/decisioni/0003-riorganizzazione-scheda-e-progressione-corsa-forza.md` — prima di
  toccare split, trazioni o motori di progressione forza/corsa, leggi questa decisione.
- `docs/archivio.md` — storico delle sessioni chiuse di `tasks/todo.md`.

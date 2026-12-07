# 0003 — Riorganizzazione sedute, trazioni 2×/sett e progressione corsa/forza v2
**Data:** 2026-12-07

## Contesto
Dopo il primo mese di utilizzo della scheda fissa (decisione 0002), sono emersi due problemi
concreti segnalati da Valerio e confermati dall'audit del codice:
1. **Trazioni e calendario muscolare:** le trazioni prone erano solo 4×5–8 il martedì (20–32
   ripetizioni settimanali), con i chin-up il mercoledì (<24 h dopo, quindi in stato di fatica
   residua) seguiti da 6 giorni di vuoto. Inoltre Forza A (martedì) e Forza C (mercoledì)
   allenavano entrambe dorso e petto in giorni consecutivi.
2. **Progressione corsa non supportata dalle evidenze:** `qPlan()` aggiungeva una serie per
   volta (`4×4 → 5×4 → 6×4`, fino a 24 minuti in Z5) tenendo fisso il ritmo, senza raccogliere
   passo effettivo né RPE e senza mai usare la zona Soglia (`T`). Il lungo di giovedì saliva
   fino a 90 minuti, poco coerente con l'obiettivo di Valerio (ottimizzare il tempo e puntare
   a 10 km veloci verso 4:30/km invece di 20 km lenti).
3. **Colli di bottiglia forza:** `+1` ripetizione su tutte le serie insieme era troppo
   aggressivo sui range bassi; la conferma obbligatoria a RIR 1 rallentava la progressione;
   il salto minimo da +5 kg su lento avanti (15→20 kg, +33%) e curl (16→21 kg, +31%) creava
   un muro matematico sul range 8–12.

## Decisione
Si mantengono identici i 5 giorni di allenamento (Lun qualità, Mar Forza A, Mer Forza C,
Gio corsa base, Sab Forza B; Ven e Dom riposo) e i cambi dischi (zero mar/mer, uno solo
sabato), riorganizzando i contenuti e i due motori:
- **Split senza collisioni Mar→Mer:** Martedì = Spinta, gambe (quadricipiti il giusto + catena
  posteriore) e core (`dip`, `gsq`, `rdl`, `push`, `tri`, `wheel`); Mercoledì = Tirata pesante
  da fresco e spalle (`pull`, `rear`, `row1`, `bridge`); Sabato = Parte alta completa con 2ª
  seduta fresca di trazioni a 72 h (`bench`, `chin`, `row`, `lat`, `ohp`, `bcurl`).
- **Corsa qualità (lunedì):** alternanza tra Soglia `3 × 8 min` (`T`, Z4; Seiler 2013, Casado
  2023) e VO2max `4 × 4 min` (`I`, Z5; Helgerud 2007) a serie fisse. Progressione del VDOT
  operativo guidata da **passo medio + RPE** (Scherr 2013, Seiler & Sylta 2017): con seduta
  chiusa al passo e RPE ≤ 7 il VDOT sale (+0,8/+1,5), con RPE 8–9 si conferma, dopo 2 sedute
  fallite/RPE 10 scende (−0,5). Test 5 km opzionale/suggerito ogni ~6 sedute.
- **Corsa base (giovedì):** compatta a 50–60 min (tetto 60 min + cap +10% km sui 30 giorni,
  Frandsen 2025), alternando Z2 + 4 allunghi (Barnes & Kilding 2015) e progressivo con ultimi
  15 min a ritmo Medio (`M`). Nei Progressi: grafico passo ripetute (asse invertito) ed
  efficienza aerobica (`velocità ÷ FC`).
- **Forza 2.0:** progressione distribuita realistica (+2 rip totali sui range ≤12, +3 su 15,
  +1/serie su ≥20 o con RIR 3+), salita immediata con RIR ≥ 1 (conferma solo a RIR 0), ponte
  automatico `Tempo 3 s` prima dei salti >20% su `ohp` e `bcurl` (range 8–15), tetto zaino a
  19 kg con passaggio a varianti lente, carico di seduta calcolato come mediana (`workingKg`),
  switch `Giornata no (−1 serie)`.
- **Retrocompatibilità diario:** `logOf()` cerca nella seduta attuale e fa fallback sulle
  altre lettere `A`/`B`/`C` per mantenere intatto tutto lo storico pre-riorganizzazione.

## Conseguenze
Trazioni raddoppiate in volume utile (~60–80 rip fresche/settimana in 2 sedute separate), zero
sovrapposizioni muscolari tra giorni consecutivi, corse sempre sotto i 60 minuti orientate ai
10 km veloci e ritmi auto-calibrati senza aspettare il muro delle 6 ripetute. Le chiavi nuove
del diario (`wN.q.type`, `.rpe`, `.pace`, `wN.l.mode`, `low.wN.S`, `vdotManual`) si affiancano
alle precedenti senza romperle.

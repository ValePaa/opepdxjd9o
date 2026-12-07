# 0004 — Sync cloud offline-first su Supabase dedicato
**Data:** 2026-12-07

## Contesto
Il diario viveva solo nel `localStorage` del browser sul singolo dispositivo. Su iOS Safari lo
storage locale può essere svuotato dopo periodi di inattività o risultare separato tra Safari,
icona Home (PWA) e Mac, causando la perdita visiva dello storico.

## Decisione
Si affianca al `localStorage` un piccolo database Postgres dedicato su Supabase, separato da
Consulrent (organizzazione `Training`, progetto `Allenamento`, regione `eu-central-1`, piano Free):
- **Schema minimo:** una sola tabella `public.diary` (`user_id uuid primary key`, `data jsonb`,
  `updated_at timestamptz`).
- **Sicurezza:** Row Level Security attiva (`owner_only`: `auth.uid() = user_id` solo per ruolo
  `authenticated`) e registrazioni pubbliche disattivate (`disable_signup = true`). L'app usa
  esclusivamente `Project URL` e chiave pubblica `sb_publishable_...`; nessun segreto entra nel
  codice né nel repository.
- **Sync offline-first in `index.html`:** senza dipendenze esterne (solo `fetch` nativo). Ogni
  modifica scrive subito in `localStorage` e avvia un `UPSERT` debounced (~900 ms, immediato a
  fine seduta o su importazione JSON). All'apertura e al ritorno in primo piano l'app esegue un
  pull che confronta i timestamp (`_ts` vs `updated_at`) e allinea i dispositivi senza perdere
  modifiche fatte offline. Il token si rinnova automaticamente (`refresh_token`).
- **UI:** login email + password una tantum dentro `Guida → Sync cloud`, mantenendo
  `Esporta / Importa JSON` come backup extra.

## Conseguenze
Storico e progressi restano sincronizzati tra iPhone, PWA e Mac e al riparo dallo svuotamento
della cache di Safari. Sul piano Free Supabase mette in pausa il progetto dopo 7 giorni di
inattività totale: con 5 sedute a settimana resta attivo da solo; in caso di pausa dopo una
vacanza, l'app continua a salvare offline e il progetto si risveglia con un clic su Supabase.

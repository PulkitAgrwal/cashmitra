# CashMitra — बोलिए. देखिए. बढ़िए.

**Voice-first AI cash flow prediction & early risk flagging for rural micro enterprises.**

*NABARD Hackathon @ Global Fintech Fest 2026 · Theme: AI for Rural Finance · Team LedgerMind*

---

## The problem

India has 6 crore+ rural micro enterprises — SHGs, FPOs, individual entrepreneurs — operating outside formal credit scoring. Their financial health is monitored manually, so stress is discovered only when a repayment is already missed, even though the warning signals sit in the data **3–6 months earlier**.

And there's a second failure hiding inside the first: the data needed to see those signals never gets captured, because rural users don't type into forms. A hundred rural fintech pilots have died at exactly that step.

CashMitra solves detection and adoption **together**.

## The solution

One lightweight, offline-first platform serving both sides of rural finance:

**For the micro enterprise**
- **Voice-first entry** — speak income and expenses in Hindi or regional languages; parsed into ledger entries on-device, fully offline
- A 6-month cash flow forecast, explained in plain words
- Traffic-light risk alerts, each paired with one concrete suggested action
- A shareable **Credit-Readiness Passport** for the bank

**For the field officer**
- A portfolio watchlist ranked by risk (green / amber / red)
- Enterprise profiles with forecast charts and named risk drivers
- A **Shock Simulator** — drag commodity prices or rainfall, watch the whole portfolio re-score live
- Early-intervention prompts before a repayment slips

## What makes it different

1. **Voice-first vernacular entry** — no forms, no literacy barrier. Offline recognition runs a 42 MB on-device model (Vosk small-hi) restricted to a ~200-word financial vocabulary for high task accuracy; online, it upgrades to **Sarvam Saaras v3** (India's sovereign speech AI) for code-mixed Hinglish. Every entry is confirmed with one tap before saving.
2. **Real shocks, not toy shocks** — enterprise books are simulated (per the hackathon brief), but the market and climate signals stressing them are **real public data**: Agmarknet mandi prices, IMD rainfall/heat anomalies, and published NPCI aggregate UPI statistics. No circular validation.
3. **Offline-first, demoed WiFi-off** — local-first IndexedDB storage with a background sync queue; the full app runs on zero connectivity.
4. **Explainable AI** — gradient boosting + a SARIMAX baseline, backtested; every risk flag names its top three drivers and one plain-language action.
5. **A passport, not a dashboard** — each enterprise can export a one-page, bank-consumable credit-readiness profile: the bridge from monitoring to credit access.

## Architecture

```mermaid
flowchart LR
    subgraph capture [1 · Capture]
        V[Voice: Vosk on-device STT<br/>domain-restricted · Sarvam online] --> C[One-tap confirm]
        C --> DB[(IndexedDB<br/>offline-first)]
        DB -->|background sync| API
    end
    subgraph signals [Real public signals]
        AG[Agmarknet mandi prices]
        IMD[IMD rainfall & heat anomalies]
        NPCI[NPCI aggregate UPI statistics]
    end
    subgraph engine [2 · Engine — FastAPI + Python ML]
        API[REST + sync API] --> FS[(SQLite feature store)]
        AG --> FS
        IMD --> FS
        NPCI --> FS
        FS --> F1[Layer 1 · Forecast<br/>gradient boosting + SARIMAX]
        F1 --> F2[Layer 2 · Risk score 0–100<br/>shortfall · deterioration · shocks]
        F2 --> SIM[Shock Simulator<br/>what-if re-scoring]
        F2 --> INS[Insight generator<br/>drivers → plain-language advice]
    end
    subgraph deliver [3 · Deliver]
        INS --> EA[Enterprise app<br/>multilingual · offline]
        INS --> OD[Officer dashboard<br/>watchlist · profiles · simulator]
        F2 --> PP[Credit-Readiness Passport<br/>one-page PDF]
    end
```

## Technology stack

| Layer | Stack |
|---|---|
| Frontend | React PWA (Vite) · Tailwind · Recharts · Dexie (IndexedDB) · service-worker offline cache · react-i18next |
| Voice | Offline: Vosk `small-hi` on-device (42 MB, streaming, domain-restricted vocabulary) · Online: Sarvam Saaras v3 API · self-hosted IndicWhisper as vendor-independent fallback |
| Backend | FastAPI (Python) · SQLite · REST + sync-queue endpoints · Passport PDF generation |
| AI / ML | pandas · scikit-learn HistGradientBoosting · statsmodels SARIMAX baseline · feature-importance explainability · deterministic seeds · backtested vs naive seasonal baseline |
| Data | Simulated enterprise books (50+ enterprises, 5 sectors, 24–36 months, zero PII) + real Agmarknet, IMD, and NPCI aggregate feeds |

## Privacy by design

Only aggregate transaction patterns are used — no counterparties, no message narrations, no personal identifiers. Voice is parsed on-device when offline; online, audio is processed with consent via Sarvam's India-hosted AI and is never stored.

## Roadmap

- [x] **Idea stage** — concept, architecture, real-data integration plan, idea deck
- [ ] **Prototype** — working PWA: voice entry · both user views · forecast + risk on 50+ simulated enterprises with real price/climate feeds · Shock Simulator · Passport export · backtests vs baseline
- [ ] **Grand Finale** — live demo: a judge speaks a transaction with WiFi off → risk re-scores → simulator sweep → Passport printed and handed over

## Sector coverage

Dairy · Poultry · Food processing · Handicrafts · Rural retail — each with its own seasonality, cash-cycle, and leading risk signals, stress-tested against climate and market shocks with realistic 1–3 month lags.

## Value for NABARD

Enhanced credit flow to the underserved through cash-flow-based appraisal · a graduation path from grants to institutional finance · a reusable digital public good for enterprise profiling and risk monitoring · a force multiplier for field officers.

---

**Team LedgerMind** · NABARD Hackathon @ GFF 2026

*All enterprise data in this repository is simulated per the hackathon brief. Market and climate signals are drawn from real public government data sources.*

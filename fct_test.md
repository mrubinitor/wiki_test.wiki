# 📊 Report Power BI - Vendite Globali 2024

## 📝 Descrizione
Il report **Vendite Globali 2024** consente di monitorare l’andamento delle vendite a livello internazionale, con focus su:
- Performance per regione geografica
- Prodotti più venduti
- Analisi dei margini di profitto
- Indicatori di crescita anno su anno

---

## 📂 Struttura del Report
Il report è suddiviso in 5 pagine principali:

1. **Overview Generale**
   - KPI principali: Ricavi, Utile Netto, Margine %
   - Andamento temporale delle vendite (line chart)
   - Ripartizione geografica (mappa interattiva)

2. **Analisi Prodotti**
   - Classifica Top 10 prodotti per ricavi
   - Analisi vendite per categoria merceologica
   - Margini per prodotto

3. **Analisi Regionale**
   - Vendite per continente, nazione e area
   - Indicatori di crescita YoY (Year-over-Year)
   - Heatmap con performance per regione

4. **Clienti**
   - Segmentazione clienti (nuovi vs ricorrenti)
   - Fatturato medio per cliente
   - Analisi retention

5. **Previsioni**
   - Modello di previsione vendite a 12 mesi
   - Scenario best/worst case
   - Indicatori di rischio

---

## ⚙️ Fonti Dati
Il report utilizza le seguenti fonti dati:
- Database SQL interno (tabella: `Sales_Transactions`)
- File Excel fornito dal reparto Marketing (`budget_forecast.xlsx`)
- API esterne per tassi di cambio valute

---

## 🔑 KPI Principali
- **Revenue (Ricavi):** Totale vendite in valuta locale convertita in EUR
- **Profit Margin (%):** (Profitto netto / Ricavi) x 100
- **YoY Growth (%):** Crescita anno su anno delle vendite
- **Customer Retention Rate (%):** % di clienti che hanno acquistato più volte

---

## 👥 Utenti Target
Il report è pensato per:
- **Direzione Commerciale:** Monitoraggio vendite e obiettivi
- **Marketing:** Analisi clienti e segmentazione
- **Finance:** Verifica margini e forecast

---

## 🔒 Sicurezza e Accessi
- Accesso consentito solo agli utenti del reparto Vendite e Management
- Alcuni dati sensibili (es. margini netti) visibili solo al livello **Manager**
- Row Level Security (RLS) implementata per mostrare i dati solo alle regioni di competenza

---

## 📌 Note Aggiuntive
- Aggiornamento dati: **giornaliero** (ore 06:00 CET)
- Versione attuale del report: **v1.2 (Gennaio 2025)**
- Owner: **Team BI & Analytics**
- Contatti: `bi-support@azienda.it`

---

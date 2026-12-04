# Dafne’s Workout

Web app statica, responsive e installabile. Non richiede account, database o servizi a pagamento.

## Aprirla in locale

Apri PowerShell nella cartella `dafnes-workout` e avvia un piccolo server:

```powershell
python -m http.server 4173
```

Poi visita `http://localhost:4173`. Per fermare il server premi `Ctrl+C`.

## Pubblicarla con GitHub Pages

1. Crea un repository GitHub e carica il contenuto di questa cartella nella sua radice.
2. Nel repository apri **Settings → Pages**.
3. In **Build and deployment**, seleziona **Deploy from a branch**, scegli `main` e `/ (root)`, quindi salva.
4. GitHub mostrerà il link pubblico della web app nella stessa pagina Pages.

Essendo un sito statico, non c’è un server da configurare. Le immagini sono incluse nel repository e la scheda funziona anche offline dopo la prima apertura online. Non pubblicare informazioni personali nei file del progetto.

## Contenuto

- 3 giornate e i 18 esercizi della scheda originale.
- Panoramica di ogni seduta con esercizi riordinabili e accesso diretto a quello scelto.
- Serie registrate manualmente e contatore per esercizio.
- Recupero modificabile, pausa, ripresa, azzeramento e segnale sonoro.
- Timer basato sull’orario reale: il tempo residuo viene ricalcolato quando la pagina torna in primo piano.
- Timer mostrato subito dopo serie e ripetizioni; istruzioni e dettagli seguono il recupero.
- Navigazione precedente/successiva e conclusione della seduta anche se si decide di fermarsi prima.
- Layout adattivo per desktop e smartphone.

Lo stato della sessione vive solo nella pagina aperta e si azzera avviando una nuova seduta. La home spiega in parole semplici il margine di 2–3 ripetizioni (RIR) e i tempi consigliati. Le illustrazioni schematiche sono disegni esplicativi; le fotografie generate mostrano Hip Thrust, Romanian Deadlift e Smith Machine Squat. Non sono stati aggiunti link video non verificati.

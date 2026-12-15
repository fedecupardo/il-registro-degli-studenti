# Il registro degli studenti

Progetto didattico Angular del laboratorio **Servizi: il registro degli studenti**.

L'applicazione completa si trova nella cartella `registro-studenti/`.

## Requisiti

- Node.js `22.22.3+` nella linea 22, oppure `24.15.0+` nella linea 24, oppure la linea 26.
- npm.

## Avvio

```bash
cd registro-studenti
npm install
npm start
```

Apri poi `http://localhost:4200/`.

Per generare la versione di produzione:

```bash
npm run build
```

## Funzionalità

- Servizio condiviso con signal privato e dati in sola lettura.
- Home con conteggio degli studenti e media più alta.
- Elenco filtrabile, ordinabile e con media della classe.
- Inserimento e rimozione degli studenti.
- Scheda riutilizzabile e pagina di dettaglio con navigazione allo studente successivo.
- Esercizi aggiuntivi dei livelli 1 e 2 in `PROVA_TU.md`.
- Risposte alle dieci domande del laboratorio in `RISPOSTE.md`.

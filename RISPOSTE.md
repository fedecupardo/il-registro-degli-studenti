# Risposte alle domande - Il registro degli studenti

## 1. Che cos'è app.routes.ts e che cosa contiene in questo progetto?

Il file `app.routes.ts` contiene le route, cioè le regole che collegano gli URL ai componenti da visualizzare. In questo progetto ci sono:
- `/home` → componente `Home`;
- `/elenco` → componente `Elenco`;
- `/inserimento` → componente `Inserimento`;
- `/elenco/:id` → componente `DettaglioStudente`, dove `:id` è il parametro dello studente.

L'URL vuoto viene reindirizzato a `/home`, mentre un percorso non riconosciuto viene riportato alla home.

## 2. Che cos'è un service e perché lo si usa? Perché gli studenti stanno in StudentiService e non nel componente Elenco?

Un service è una classe che contiene dati o funzionalità che possono essere condivisi da più componenti. Si usa per non duplicare la stessa logica e per mantenere i dati in un unico punto.

Gli studenti sono in `StudentiService` perché devono essere utilizzati dalla home, dall'elenco, dal form e dal dettaglio. In questo modo tutte le pagine leggono e modificano lo stesso registro: quando aggiungo o elimino uno studente, il cambiamento è visibile anche nelle altre pagine.

## 3. Come si legge l'id dello studente dall'URL? Perché va convertito con Number?

Nel componente `DettaglioStudente` si usa `ActivatedRoute` e si legge il parametro con `paramMap`:

```ts
const id = Number(parametri.get('id'));
```

Il parametro dell'URL viene restituito come stringa, mentre nel modello `Studente` l'id è un numero. `Number()` serve quindi a convertirlo, così il confronto con l'id numerico presente nel servizio funziona correttamente.

## 4. Perché il signal dati è privato e i componenti leggono studenti? Che cosa potrebbe succedere se Elenco potesse chiamare set sul signal?

Il signal `dati` è privato perché deve essere modificato solamente attraverso i metodi del servizio, come `aggiungi()` e `rimuovi()`. I componenti leggono `studenti`, che è la versione in sola lettura ottenuta con `asReadonly()`.

Se Elenco potesse chiamare direttamente `set()`, potrebbe modificare il registro senza passare dai metodi del servizio. In questo modo la gestione dei dati sarebbe meno controllata e la logica sarebbe distribuita tra più componenti.

## 5. Come viene calcolato l'id di un nuovo studente? Perché "numero di studenti + 1" sarebbe sbagliato?

Il metodo `prossimoId()` cerca l'id più grande tra quelli presenti e aggiunge uno:

```ts
return Math.max(0, ...this.dati().map(s => s.id)) + 1;
```

Per esempio, se gli id sono 1, 3, 4 e 5 perché lo studente 2 è stato eliminato, ci sono quattro studenti. Usando "numero di studenti + 1" si otterrebbe 5, che è già utilizzato. Il metodo corretto prende il massimo, cioè 5, e restituisce 6.

## 6. Che cosa succede, passo per passo, quando scrivi una lettera nel campo del filtro?

Quando scrivo nel campo del filtro:
1. `ngModel` comunica il nuovo testo e il signal `filtroClasse` viene aggiornato.
2. Il computed `filtrati` si accorge che il signal è cambiato e viene ricalcolato.
3. Il testo viene ripulito con `trim()` e trasformato in maiuscolo con `toUpperCase()`.
4. Il servizio fornisce l'elenco completo e il computed mantiene solamente gli studenti della classe richiesta.
5. La tabella si aggiorna automaticamente. Se non ci sono risultati, compare il messaggio che avvisa che nessuno studente è stato trovato.

## 7. A che cosa servono #modulo="ngForm" e [disabled]="modulo.invalid"? Quali condizioni rendono il form non valido?

`#modulo="ngForm"` crea una variabile che permette ad Angular di controllare lo stato del modulo. `modulo.invalid` indica se il form contiene campi non validi.

Con `[disabled]="modulo.invalid"` il pulsante Salva rimane disabilitato finché il form non è valido. Nel nostro modulo:
- nome e cognome sono obbligatori (`required`);
- classe è obbligatoria (`required`);
- la media è obbligatoria e deve essere compresa tra 1 e 10, con incrementi di 0,1.

## 8. Perché dopo il salvataggio si usa router.navigate(['/elenco']) invece di un link?

Si usa `router.navigate(['/elenco'])` perché il passaggio all'elenco deve avvenire automaticamente dopo il salvataggio. Non serve un link che l'utente debba cliccare: la navigazione è una conseguenza dell'operazione eseguita dal metodo `salva()`.

## 9. Quali input e quale output ha StudenteCard? Perché la card non chiama direttamente il servizio per rimuovere lo studente?

`StudenteCard` ha due input:
- `studente`, obbligatorio, che riceve i dati dello studente;
- `azioni`, facoltativo, che decide se mostrare il pulsante di rimozione e che vale `true` di default.

Ha anche l'output `rimosso`, che emette lo studente da rimuovere. La card non chiama direttamente il servizio perché il componente figlio deve solamente comunicare l'evento. È il componente padre a decidere che cosa fare: nel dettaglio, per esempio, il padre richiama il servizio e poi torna all'elenco.

## 10. Perché Studente successivo funziona solo con paramMap.subscribe? Che cosa vedresti con lo snapshot?

Quando si passa da uno studente al successivo, Angular può riutilizzare lo stesso componente perché la route rimane `elenco/:id`. Con `paramMap.subscribe` il componente ascolta i cambiamenti del parametro e aggiorna il signal dello studente ogni volta che cambia l'id.

Con lo snapshot, invece, il parametro verrebbe letto solamente nel momento in cui il componente viene inizializzato. Quindi l'URL potrebbe cambiare, ma la scheda continuerebbe a mostrare lo studente precedente.

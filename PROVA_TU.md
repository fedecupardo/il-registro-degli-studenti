# Prova tu - livelli 1 e 2

Sono stati completati due esercizi aggiuntivi della sezione "Prova tu" della traccia.

## Livello 1 - Media della classe

In `Elenco` è presente il signal derivato `mediaClasse`, calcolato a partire dagli studenti filtrati. Se la lista è vuota il risultato è `undefined`, così si evita la divisione per zero. La media viene mostrata con due cifre decimali usando `toFixed(2)`.

**Controllo richiesto:** filtrando la classe `4A), gli studenti sono Marco Verdi (8.2) e Giulia Neri (6.4). La media visualizzata è:

`(8.2 + 6.4) / 2 = 7.30`

## Livello 2 - Ordinamento

Sono presenti i pulsanti **Per nome** e **Per media**. Entrambi modificano il signal `ordine`. Il computed `visibili` crea una copia dell'elenco filtrato e la ordina:
- per nome, in ordine alfabetico, con `localeCompare()`;
- per media, in ordine decrescente.

L'ordinamento non modifica l'array conservato nel servizio.

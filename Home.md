# Spiegazione dei vari codici:

## *  **?PhP **
 Apre una porta seriale e legge via via ogni riga, controllando che sia presente tutto il codice necessario e che sia tutto apposto, inoltre, rimuove automaticamente i caratteri inutli e prende in entrata la data del sistema.

## *  **Index.html**
Non è altro che il codice per il recupero dei dati dal database.

## *  **Doc**
 Sono le indicazioni per la corretta gestione del database.

## *  **Arduino**
 Codice che rileva la temperatura in entrata del sensore lm35. Dopo aver fatto la conversione, il codice inizia una serie di condizioni per cui si attivano vari fattori: i.e.: se la temperatura>20 gradi, si accende il led bianco, altrimenti il codice va avanti ininterrotto. Stampa sullo schermo una volta arrivato alla fine la temperatura finale rilevata.
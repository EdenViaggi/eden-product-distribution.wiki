#Verifica effettiva disponibilità

Una volta individuata una struttura/pacchetto di proprio interesse, viene effettuata una chiamata di tipo checkRooms (checkRooms, checkRoomsAll). 
Questo tipo di chiamata verifica l’effettiva disponibilità della struttura selezionata, e restituisce l’elenco completo di combinazioni fra sistemazioni e trattamenti disponibili per il numero di persone richieste. 
I prezzi visualizzati, da questa fase in poi, tengono conto delle condizioni commerciali dell’ADV che effettua le interrogazioni.

A partire dai dati restituiti in risposta, è possibile conoscere l’eventuale importo nettizzato del pacchetto, applicando, per ciascuna camera, il seguente calcolo:

    Prezzo netto = prezzo - commissione_imp

Nel caso in cui vengano ricercate più camere, il totale sarà ovviamente dato dalla sommatoria dei prezzi di ciascuna camera.

Il prezzo così calcolato sarà applicato in fase di booking solo se il codice ADV con cui è stata fatta la prenotazione risulta abilitato sul gestionale Eden ad acquistare prodotto al netto delle commissioni.

Si noti infine che il prezzo così calcolato può subire ulteriori variazioni prima della conferma, nel momento in cui verranno passati i dati anagrafici dei passeggeri, che permettono di calcolare eventuali riduzioni o supplementi non prevedibili in questa fase.

Se il campo “netto” vale 1, la pratica è già netta, e non è necessario applicare calcoli.

Ad ogni modo, tutti gli eventuali calcoli applicati sui dati ricevuti in risposta dalle chiamate di ricerca devono essere concordati con Eden Viaggi in fase di integrazione e validati in fase di certificazione. 

I dati ricevuti in risposta dalle chiamate di verifica disponibilità (e loro eventuali rielaborazioni), in ogni caso, richiedono **TASSATIVAMENTE** di essere validati da una conferma preventivo, dal momento che solo in fase di preventivo vengono effettivamente bloccate disponibilità e fissati i prezzi definitivi. Il prezzo che Eden fatturerà al cliente è quello ottenuto in risposta alle chiamate di conferma, a prescindere da quanto ricevuto negli step precedenti.
 
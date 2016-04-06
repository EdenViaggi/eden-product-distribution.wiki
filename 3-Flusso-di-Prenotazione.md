# Flusso di Prenotazione

Il processo di prenotazione avviene tramite una sequenza di chiamate che vanno eseguite secondo un flusso logico, che procede dalla ricerca di prodotto alla conferma di una prenotazione.
Le informazioni generali sul prodotto Eden Viaggi (anagrafica strutture, immagini strutture, sistemazioni ecc.) possono essere reperite tramite apposite chiamate e messe in relazione con le informazioni sulla disponibilità delle strutture o dei pacchetti.

***

Il flusso può essere riassunto come segue:

0.	Importazione dell’elenco strutture (getHotels) o località (getPlaces): restituiscono l’elenco di tutte le strutture o località su cui è presente prodotto, parametri obbligatori nelle ricerche di disponibilità. È **FONDAMENTALE** eseguire questa importazione quotidianamente, perché l’elenco può variare in base alle variazioni di disponibilità o apertura/chiusura di destinazioni.
1.	Ricerca strutture/pacchetti disponibili (getFltCacheData, getFltCacheDataAll, getFltCacheDataDep, getCacheData, getCacheDataAll, getCacheDataDep): la ricerca restituisce l’elenco delle strutture disponibili su una o più località e la sistemazione più conveniente (best price da catalogo o “prezzo a partire da”) per ciascuna struttura/pacchetto. 
2.	Verifica effettiva disponibilità (checkRooms, checkRoomsSSO, checkRoomsAll): verifica l’effettiva disponibilità e restituisce l’elenco completo di combinazioni fra sistemazioni e trattamenti disponibili per il numero di persone richieste.
3.	Ricerca Transfer (getTransfert, getTransfertSSO): verifica la presenza di transfer da un aeroporto alla struttura desiderata.
4.	Prenotazione pacchetto o struttura (bookingRooms, bookingRoomsAll): passa le informazioni dei passeggeri e conferma la pratica restituendo il codice pratica e il prezzo finale. 
Il processo di acquisto può venire ulteriormente suddiviso in:  
4a.	Creazione preventivo (getQuoteSSO, quoteRooms, quoteRoomsAll): indicando tutti i dettagli della prenotazione, viene restituito il dettaglio pratica con l’elenco di servizi, note, supplementi e riduzioni. Il preventivo resta valido per un tempo limitato (attualmente circa 15 minuti).  
4b.	Conferma preventivo (buyQuoteSSO, buyQuoteNR): indicando i dettagli di un preventivo effettuato, lo si conferma.
5.	Importazione delle informazioni generali sulle strutture (getInfos, getDetails, getImages, getVideo, getTreatments, getAccomodations): vengono restituite le informazioni sulle strutture disponibili e la trascodifica dei trattamenti e delle sistemazioni. Queste informazioni sono da mettere in relazione con le informazioni restituite nel flusso di prenotazione, secondo il flusso del proprio sistema.

Attualmente, il flusso di prenotazione NON prevede la funzionalità di opzione preventivi né quella di annullamento di pratiche confermate. In caso di necessità di annullamento, esso potrà avvenire secondo le modalità descritte nelle condizioni generali e di contratto, contattando il booking Eden Viaggi.
#Pacchetti Volo + Soggiorno

Questo flusso di prenotazione può essere utilizzato per l’acquisto di pacchetti volo più soggiorno.  
Prevede inizialmente una verifica dei dati sui pacchetti e successivamente verifica della disponibilità e acquisto dei pacchetti.  
Vengono eseguite una serie di chiamate in sequenza che permettono di acquistare i pacchetti desiderati, alle proprie condizioni commerciali.  
Si noti che nei flussi sono riportate le chiamate getPlaces e getHotels: queste chiamate sono evidenziate nei flussi perché restituiscono i dati necessari come input per le chiamate successive, ma non è richiesto che vengano eseguite ogni volta nel flusso di prenotazione: come indicato, possono essere eseguite giornalmente.

La prima chiamata del flusso logico è la getPlaces seguita dalla getCacheDataAll, analoga alla getCacheData definita per il flusso di prenotazione di pacchetti in Solo Soggiorno.  
È inoltre disponibile una variante della getCacheDataAll, la getCacheDataDep, che permette di interrogare la disponibilità di pacchetti standard (7-14 notti) date una località (o un elenco di località) e un range di date partenza. 

Segue flusso logico delle chiamate da eseguire:

![Volo + Soggiorno 1](file:///C:/Users/antonio.gaglio/Documents/GitHub/eden-product-distribution.wiki/Images/booking_flow_flightAndHotel_it_1.jpg)

I codici delle sistemazioni e dei trattamenti, restituiti in risposta alle chiamate, possono essere messi in relazione con le descrizioni ricavate dalle chiamate getTreatments e getAccomodations.

Utilizzando i servizi alternativi, in particolare la ricerca per struttura e i servizi di creazione e conferma preventivo, il flusso può essere alternativamente schematizzato come segue:

![Volo + Soggiorno 2](file:///C:/Users/antonio.gaglio/Documents/GitHub/eden-product-distribution.wiki/Images/booking_flow_flightAndHotel_it_2.jpg)

A differenza del flusso precedentemente descritto, questo flusso verifica la disponibilità di un elenco di strutture, a prescindere dalla località in cui si trovano, tramite le chiamate di tipo getFltCacheData. Questa funzionalità permette di svincolare il cliente integrato dalla mappatura delle destinazioni di Eden Viaggi, e di verificare la disponibilità di singoli prodotti mappati sul proprio sistema.

Inoltre, la chiamata bookingRoomsAll è stata suddivisa in due distinte chiamate: quoteRoomsAll e buyQuoteNR. In questo modo, è possibile suddividere il flusso di checkout in due step: 
* Preventivo, che mostra un prezzo definitivo, l’elenco dei servizi, e blocca la disponibilità sul sistema per 15 minuti
* Conferma Preventivo, da eseguire entro 15 minuti, che conclude l’acquisto sui sistemi Eden. 

Compatibilmente con la propria interfaccia di prenotazione, è consigliabile utilizzare questa suddivisione, ad esempio eseguendo la quoteRooms prima di finalizzare l’acquisto lato client, e confermandolo se la finalizzazione è andata a buon fine.

Si noti che i due flussi sono intercompatibili, ad esempio è possibile implementare la getFltCacheDataAll utilizzando la bookingRoomsAll, o viceversa. 
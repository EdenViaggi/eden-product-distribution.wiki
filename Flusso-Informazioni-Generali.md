#Flusso Informazioni Generali

Questo flusso include le chiamate che permettono di importare tutte le informazioni generali (anagrafiche, immagini, video) relative alle strutture.

Queste informazioni possono essere messe in relazione con le strutture restituite in fase di prenotazione, o importate a fini di mappatura o importazione anagrafiche, a seconda del funzionamento del sistema in cui si desidera integrare il prodotto fornito da Eden Viaggi.

![Flusso Dati Statici](file:///C:/Users/antonio.gaglio/Documents/GitHub/eden-product-distribution.wiki/Images/static_data_it_1.jpg)

Inoltre, sono considerate informazioni generali anche le sistemazioni e i trattamenti, reperibili secondo il seguente flusso logico:

![Flusso Dati Statici](file:///C:/Users/antonio.gaglio/Documents/GitHub/eden-product-distribution.wiki/Images/static_data_it_2.jpg) 

***

È **fondamentale** per il corretto funzionamento eseguire queste chiamate in sequenza, in modo da ottimizzare le modalità di aggiornamento delle informazioni. 
Le informazioni reperite tramite questo flusso vengono aggiornate periodicamente da Eden, in funzione dell’apertura delle vendite di nuove strutture o di nuove destinazioni, in occasione dell’apertura alle vendite di nuovi cataloghi, o semplicemente in caso di aggiornamenti sui dati statici. 

Le risposte alle precedenti chiamate restituiscono la trascodifica fra sigla e descrizione delle sistemazioni e dei trattamenti che verranno restituiti in risposta alle chiamate eseguite in fase di prenotazione.


Si consiglia di eseguire aggiornamenti periodici, con frequenza giornaliera o al massimo settimanale.  
Per ottimizzare i flussi di aggiornamento, si suggerisce di adottare una logica incrementale: eseguire una prima importazione, effettuando le chiamate in sequenza e mettendo in relazione i risultati in base agli ID ottenuti in risposta. Periodicamente si può rieseguire un’importazione completa.
I successivi aggiornamenti periodici possono essere fatti come segue:

1.	Eseguire una chiamata getHotels, e confrontare l’elenco delle strutture con quelle precedentemente importate. Aggiungere eventuali nuove strutture, rimuovere eventuali strutture non più presenti. NB: ciascuna struttura può comparire più volte in elenco, in base al fatto che sia associata a più località diverse. Non è da considerarsi un errore.
2.	Eseguire una chiamata getInfos per ciascuna nuova struttura
3.	Eseguire una chiamata getImages per ciascuna nuova struttura
4.	Eseguire una chiamata getVideo per ciascuna nuova struttura


Questo flusso di prenotazione può essere utilizzato per l’acquisto di pacchetti volo più soggiorno.  
Prevede inizialmente una verifica dei dati sui pacchetti e successivamente verifica della disponibilità e acquisto dei pacchetti.  
Vengono eseguite una serie di chiamate in sequenza che permettono di acquistare i pacchetti desiderati, alle proprie condizioni commerciali.  
Si noti che nei flussi di prenotazione sono riportate le chiamate getPlaces e getHotels: queste chiamate restituiscono i dati necessari come input per le chiamate successive, ma **non devono essere eseguite ogni volta** nel flusso di prenotazione: come indicato, possono essere eseguite giornalmente.
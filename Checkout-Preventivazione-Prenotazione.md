#Check-Out: Preventivazione e prenotazione.

Il flusso di check-out può avvenire in due distinte modalità:

- **Creazione e conferma preventivo:** Viene invocato un servizio che genera un preventivo, bloccando disponibilità e fissando il prezzo per c.a. 15 minuti. Il preventivo può essere confermato tramite un apposito servizio.
- **Conferma diretta:** Viene invocato un unico servizio che genera e conferma un preventivo.

Si noti che **i prezzi e le disponibilità restituiti in fase di preventivo (e successiva conferma) sono definitivi e certificati da Eden Viaggi.** Le informazioni visualizzate in questa fase fissano il prezzo di vendita di un pacchetto e la sua eventuale disponibilità effettiva a un determinato momento, e restano validi  per tutta la durata del preventivo: annullano e sostituiscono eventuali informazioni diverse ricevute in precedenza nel flusso di prenotazione (in fase di ricerca e/o verifica di disponibilità). Sono infatti possibili differenze di disponibilità o prezzi dovute all'attività ordinaria dei clienti sul sistema, o al dettaglio dei dati anagrafici dei passeggeri. 
Per confermare disponibilità e prezzi di un preventivo è infine necessario che esso venga confermato in tempo utile: non è possibile garantire che lo stesso preventivo fatto a distanza di tempo anche breve abbia lo stesso prezzo o sia ancora disponibile.  

Eventuali vincoli di consistenza sui dati ripetto al flusso precedente vanno definiti e condivisi con Eden Viaggi in fase di integrazione e devono essere oggetto di certificazione: è comunque responsabilità del cliente integrato gestire eventuali casistiche di variazione sul proprio sistema, ad esempio i casi in cui una sistemazione disponibile in ricerca e verifica disponibilità non sia più disponibile in fase di preventivo o in caso di conferma diretta.


##Creazione e conferma preventivo

Questo flusso permette di bloccare la disponibilità di un pacchetto per il tempo necessario a gestire il check-out ed eventualmente il pagamento sul proprio sistema.  
I dati di dettaglio sui passeggeri (ivi comprese le date di nascita) vanno passati nella chiamata di creazione preventivo, quindi solo a partire dal preventivo è possibile intercettare eventuali riduzioni o variazioni di quote dovute alle età dei passeggeri. Ad esempio, eventuali riduzioni under 30 o over 65 possono essere intercettate solo in fase di preventivo, non in fase di ricerca o verifica disponibilità, dove le età dei pax adulti non sono dichiarate.

La creazione di un preventivo avviene tramite le chiamate quoteRooms e quoteRoomsAll: indicando tutti i dati necessari alla prenotazione, viene restituito il riepilogo del preventivo comprensivo di elenco di servizi, note, informazioni di dettaglio su supplementi e riduzioni, eventuali importi associati alle quote non a pacchetto, totale del preventivo e delle commissioni.

Il preventivo resta valido per un tempo limitato (attualmente circa 15 minuti), durante i quali è possibile elaborare le informazioni da presentare al passeggero, notificare eventuali variazioni di quota, contattare eventuali gateway di pagamento per gestire il pagamento del cliente finale.

Una volta creato un preventivo è possibile confermarlo, tramite la chiamata buyQuoteNR, indicando i parametri identificativi del preventivo precedentemente creato (idSessione e numPreventivo). Vengono restituiti in risposta il codice pratica, l’importo di eventuali commissioni e il prezzo definitivo, che corrisponde al prezzo di vendita che Eden applicherà al cliente (all’agenzia se in regime netto, al cliente finale se commissionabile). 


##Conferma diretta

Passando tutte le informazioni dei passeggeri e sulle sistemazioni scelte, è possibile confermare direttamente la pratica (tramite i servizi bookingRooms, bookingRoomsAll).  
Vengono restituiti il codice pratica, l’importo di eventuali commissioni e il prezzo definitivo, che corrisponde al prezzo di vendita che Eden applicherà al cliente (all’agenzia se in regime netto, al cliente finale se commissionabile).

Si noti che questo flusso non restituisce il riepilogo pratica: per il dettaglio dei servizi, è necessario fare riferimento ai documenti emessi da Eden Viaggi. 

Dal momento che l'output di questa chiamata è una prtatica confermata sul sistema di Eden, è inoltre necessario invocare questo servizio prima di richiedere il pagamento al cliente, in modo da mostrare il prezzo attualizzato.
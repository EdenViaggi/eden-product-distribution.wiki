#Creazione Preventivo
In alcuni casi, è possibile suddividere il processo di prenotazione in due ulteriori passaggi, ovvero creazione e conferma preventivo.
Attualmente, questi due passaggi sono previsti nel flusso di acquisto pacchetti SoloSoggiorno con SSO e nel processo di prenotazione di pacchetti Volo + Soggiorno.
la creazione di un preventivo avviene tramite le chiamate getQuoteSSO e quoteRoomsAll: indicando tutti i dati della prenotazione, viene restituito il dettaglio pratica con l'elenco di servizi, note, supplementi e riduzioni, con gli importi associati.
Il preventivo resta valido per un tempo limitato (attualmente 15 minut).
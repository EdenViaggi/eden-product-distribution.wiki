#Informazioni Generali

Verranno ora descritte le chiamate che permettono di reperire informazioni accessorie sulle strutture, nonchè su sistemazioni e trattamenti.

Queste informazioni possono essere messe in relazione con le strutture restituite in fase di prenotazione, o importate a fini di mappatura o importazione anagrafiche, a seconda del funzionamento del sistema in cui si desidera integrare il prodotto fornito da Eden Viaggi.

E' fondamentale per il corretto funzionamento eseguire queste chiamate in sequenza, in modo da ottimizzare le modalità di aggiornamento delle informazioni.

Le informazioni reperite tramite questo flusso vengono aggiornate periodicamente da Eden, in funzione dell'apertura delle vendite di nuove strutture o di nuove destinazioni, o in occasione dell'apertura delle vendite di nuove strutture o di nuove destinazioni, o in occasione dell'apertura alle vendite di nuovi cataloghi.

Si consiglia di eseguire aggiornamenti periodici, su base settimanale. Per ottimizzare i flussi di aggiornamento, si suggerisce di adottare una logica incrementale.
Eseguire una prima importazione, effettuando le chiamate in sequenza e mettendo in relazione i risultati in base agli ID ottenuti in risposta. Periodicamente si può rieseguire un'importazione completa.

I successivi aggiornamenti periodici possono essere fatti come segue:

1) Eseguire una chiamata getHotels, e confrontare l'elenco delle strutture con quelle precedentemente importate. Aggiungere eventuali nuove strutture, rimuovere eventuali strutture non più presenti. NB: ciascuna struttura può comparire più volte in elenco, in base al fatto che sia associata a più località diverse; non è da considerarsi un errore;

2) Eseguire una chiamata getInfos per ciascuna nuova struttura

3) Eseguire una chiamata getImages per ciascuna nuova struttura

4) Eseguire una chiamata getVideos per ciascuna nuova struttura
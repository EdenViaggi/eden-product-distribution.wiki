Nella presente documentazione sono descritte le funzionalità rese disponibili dai WebServices di Eden Viaggi, interrogabili da terze parti, con esempi espliciti realizzati in PHP.

I WebServices permettono di ricercare, verificare disponibilità e prenotare i prodotti forniti da Eden Viaggi, nonché di recuperare informazioni generali sulle strutture.  
Ogni funzione è descritta dettagliatamente sia dal punto di vista dei parametri richiesti che dal punto di vista della risposta.

Per poter accedere ai WebServices, occorre aver compilato il questionario fornito da Eden Viaggi, e aver ricevuto le abilitazioni necessarie.

Per utilizzare i WebServices, occorre inoltre avere delle credenziali agenzia valide, costituite come segue:
* Username: una stringa di 5 caratteri costituiti da numeri (es. 00001, 01234, 43210, ecc.), corrispondenti al codice ADV pre-caricato all’interno dei sistemi GESTIONALI di Eden. E’ quindi necessario, prima di proseguire, essere in possesso di tali informazioni e abilitazioni.
* Password: una stringa di 6 caratteri alfanumerici (es. A1B2C3, ABCDEF, 123456, ecc.), fornita al momento della creazione agenzia.

Tali credenziali vengono fornite da Eden Viaggi, e corrispondono a quelle utilizzate dalle Agenzie per iscrivere i propri operatori al Portale Agenti Eden. 

In tutti gli esempi viene utilizzato, a scopo dimostrativo, il codice agenzia 00100, Password XXXXXX (esempio: “$res = $client->getPlaces(‘00100’, ‘XXXXXX’, 'it');”). 
Tali credenziali non sono valide, e non permettono di concludere prenotazioni.

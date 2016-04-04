## Definizioni:
**Passeggero:** singola persona fisica che acquisisce un servizio. Sinonimo: **Pax**  
**Neonato:** ogni individuo con età da 0 a 23 mesi. Sinonimo: **Infant**  
**Bambino:** ogni individuo con età da 2 a 11 anni. Sinonimo: **Child**  
**Adulto:** ogni individuo con età da 12 anni in avanti. Sinonimo **Adult**  

## Lingue:
Le lingue in cui è possibile interrogare i WebServices sono:  
* it – italiano
* es – spangolo
* fr – francese
* en – inglese
* de - tedesco  
Se una informazione non è presente nella lingua richiesta, questa viene restituita in lingua italiana.

## Codici struttura:
Ciascuna struttura può essere identificata da codici diversi in momenti diversi del flusso di prenotazione.  
Di seguito una sintetica mappatura di come un codice struttura può essere identificato e di come è possibile mettere in relazione i codici ricevuti nei vari passaggi del flusso di prenotazione.  

### id: corrisponde al codice struttura pubblicato sui cataloghi Eden Viaggi
* sequenza di 5 caratteri numerici, inclusi zeri iniziali (es. 47746, 12345, 00123). 
* è restituito in risposta alle chiamate getHotels, getInfos, getImages, getVideo
* può essere utilizzato come parametro di interrogazione nelle chiamate getInfos, getImages, getVideo

### codice_struttura: il codice di una determinata pubblicazione di una struttura, corrisponde all’identificativo di una struttura pubblicata in un determinato catalogo.
* sequenza di 12 caratteri alfanumerici (es. 001MML47746H) in cui è possibile identificare il programma di riferimento (campo “program” ricevuto in risposta alla chiamata getHotels), che corrisponde alla sigla MML nell’esempio, nonché l’id struttura già descritto, corrispondente alla sigla 47746 nell’esempio.  
* è restituito in risposta alle chiamate di tipo "getCacheData"
* è utilizzato come codice identificativo di una struttura obbligatorio per le chiamate di verifica disponibilità: checkRooms, checkRoomsAll, checkRoomsSSO
* possono coesistere diversi codici_struttura associati a un unico id, ad esempio possono coesistere i due seguenti codici struttura: 001AAA12345H e 001BBB12345H, entrambi associati alla struttura con id 12345. 

### key_hotel: il codice struttura necessario per la prenotazione.
* sequenza di 8 caratteri, di cui i primi tre a sinistra sono alfanumerici, i restanti cinque sono numerici (es. MML47746). Identificano il programma di riferimento (campo “program” ricevuto in risposta alla chiamata getHotels), che corrisponde alla sigla MML nell’esempio, nonchè l’id struttura già descritto, corrispondente alla sigla 47746 nell’esempio
* è restituito in risposta alle chiamate checkRooms checkRoomsAll e checkRoomsSSO
* è utilizzato come codice identificativo di una struttura obbligatorio per le chiamate di ricerca transfer (getTransfert, getTransfertSSO), creazione preventivo (getQuoteSSO, quoteRoomsAll), acquisto pacchetto (bookingRooms, bookingRoomsAll)

## Sistemazioni:
Ciascuna struttura può avere disponibilità su diverse sistemazioni, che possono variare a seconda della tipologia di camera o degli occupanti.  
All’interno del flusso di prenotazione, le sistemazioni vengono restituite tramite sigle, la cui trascodifica può essere richiesta tramite l’apposita chiamata getAccomodations.  
Di seguito, un esempio parziale (il numero totale può arrivare a più di mille diverse sistemazioni) di trascodifica delle sistemazioni:

|SIGLA	|DESCRIZIONE|
|-------|-----------|
|DB 	|Camera doppia|
|TB 	|Camera doppia con 3°letto|
|DB COM	|Camera doppia comfort|
|DB DEL	|Camera doppia Deluxe|
|DB SUP	|Camera doppia superior|
|DBSCOM	|Camera doppia uso singola comfort|
|DBSSUP	|Camera doppia uso singola superior|
|JS2 	|Junior Suite 2 persone|
|SU2 	|Suite 2 persone|
|SU3 	|Suite 3 persone|

## Trattamenti:
Ciascuna sistemazione può essere associata a più trattamenti diversi.
All’interno del flusso di prenotazione, i trattamenti vengono restituiti tramite sigle, la cui trascodifica può essere richiesta tramite l’apposita chiamata getTreatments.

Di seguito, una parziale trascodifica dei trattamenti disponibili:

|SIGLA	|DESCRIZIONE|
|-----|------|
|BB	|PERNOTTAMENTO E 1a COLAZ.|
|HB	|MEZZA PENSIONE|
|AI	|ALL INCLUSIVE|
|HBV	|MEZZA PENSIONE + BEVANDE H|
|HBB	|MEZZA PENSIONE+ACQUA/VINOH|
|FB	|PENSIONE COMPLETA|
|HBO	|HB + BEVANDE CAT. ON LINE|
|PE	|SOLO PERNOTTAMENTO|
|SAI	|SOFT ALL INCLUSIVE|
|FBO	|FB + BEVANDE CAT. ON LINE|
|HAI	|HARD ALL INCLUSIVE       H|
|BB3	|PERNOT + COLAZ. + 3 CENE H|


## Model:
Ciascuna struttura può essere contraddistinta da un marchio, a seconda della tipologia di prodotto cui appartiene (es. Eden Village, Selected by Eden, Elite...) secondo la suddivisione dei prodotti Eden Viaggi e come da catalogo.

Questa informazione è restituita nel flusso XML in risposta alle chiamate di tipo getCacheData.

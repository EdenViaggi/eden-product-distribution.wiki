#Ricerca Strutture / Pacchetti disponibili

La ricerca viene eseguita indicando una località di destinazione (o un elenco di strutture) e una combinazione di date (altri parametri possono essere obbligatori a seconda del servizio utilizzato). 

Restituisce l’elenco di tutte le strutture disponibili e la sistemazione più conveniente (best price da catalogo o “prezzo a partire da”) per ciascuna struttura. Ad esempio, cercando una stanza per due persone in una determinata località, per una struttura disponibile viene restituita disponibilità e prezzo di una Doppia Standard, anche se in quella struttura sono disponibili altre sistemazioni per due persone (ad es. la Doppia Superior Vista Mare).

I risultati possono essere messi in relazione con le informazioni generali precedentemente importate, a seconda del funzionamento del proprio sistema di vendita, per meglio presentare il prodotto.

Si tenga presente che i prezzi visualizzati corrispondono ai prezzi commissionabili da catalogo, gli stessi visualizzabili sul B2C di Eden Viaggi, e non tengono conto di eventuali condizioni commerciali particolari applicate al codice agenzia che effettua l’interrogazione.

A partire dai dati restituiti in risposta, è comunque possibile calcolare l’eventuale importo netto della pratica, a condizione che si conoscano le percentuali di commissioni a cui si ha diritto (nell’esempio sottostante, questo valore sarà chiamato %commissioni), e che l’accordo commerciale con Eden Viaggi preveda l’acquisto al netto.

Il calcolo, da applicare a ciascuna sistemazione che compone il preventivo, è strutturato come segue:

![Calcolo prezzo netto in ricerca](file:///C:/Users/antonio.gaglio/Documents/GitHub/eden-product-distribution.wiki/Images/search_netPrice_it_1.jpg)

Segue un esempio pratico, relativo a un’Agenzia che ha diritto all’8% di commissioni.

Data la seguente parte di risposta json:

	"cod_trattamento":"BB ",
	"cd_sistemazione":"DB STD",
	"pax":"2",
	"chd":"0",
	"best_price":"596.00",
	"totalePratica":"724.00",
	"importoCommissionabile":"541.82",
	"importoCommissioni":"27.09",
	"prenotaSicuro":"104.00",
	"prenotaSicuroPlus":"24.00",
	"ad_valutari":"0.00",
	"ad_carburante":"0.00",
	"carbon_tax":"0.00"

Il prezzo nettizzato di questa soluzione sarà:

![Esempio di calcolo prezzo netto in ricerca](file:///C:/Users/antonio.gaglio/Documents/GitHub/eden-product-distribution.wiki/Images/search_netPrice_it_2.jpg)

Da questo totale può essere sottratto l’importo relativo all’assicurazione facoltativa Prenota Sicuro Plus, qualora il cliente intenda rinunciarvi.

Ad ogni modo, tutti gli eventuali calcoli applicati sui dati ricevuti in risposta dalle chiamate di ricerca devono essere concordati con Eden Viaggi in fase di integrazione e validati in fase di certificazione. 

I dati ricevuti in risposta dalle chiamate di ricerca (e loro eventuali rielaborazioni), in ogni caso, richiedono **TASSATIVAMENTE** di essere validati da una conferma preventivo, dal momento che solo in fase di preventivo vengono effettivamente bloccate disponibilità e fissati i prezzi definitivi. Il prezzo che Eden fatturerà al cliente è quello ottenuto in risposta alle chiamate di conferma, a prescindere da quanto ricevuto negli step precedenti.
 
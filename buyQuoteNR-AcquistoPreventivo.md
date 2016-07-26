#buyQuoteNR - Acquisto Preventivo
Tramite questa funzione è possibile acquistare un preventivo precedentemente generato dalla funzione getQuoteSSO senza registrare le tratte aeree. Questa funzione è identica alla precedente se non per l'assenza dell'array routes. I parametri necessari sono quindi due:
- **idSessione**
- **numPreventivo**
Entrambi ottenuti dalla funzione getQuoteSSO.

Sintassi:
soap buyQuoteNr(String id_session, String id_quote)

Parametri:
- id_session: identificativo della sessione; è il valore idSessione restituito dalla funzione getQuoteSS; obbligatorio
- id_quote: identificativo del preventivo; è il valore numPreventivo restituito dalla funzione getQuoteSSO; obbligatorio

Esempio:
Si supponga di aver generato in precedenza un preventivo con id_session 130315934959000005169574 e id_quote 2113970.

	client = new SoapClient("http://192.168.20.24/webservice/cache/service");
	res = client.buyQuoteNr("130315934959000005169574", "2113970");

Risposta (esito positivo) JSON:

{
	"status": "OK",
	"cod_pratica": "1328484",
	"prezzo": "553,50",
	"prezzoPsPlus": "123,50",
	"commissioni": "0",
	"netto": 0
}

Risposta (esito positivo) XML:

	<status>OK</status>
	<cod_pratica>1328484</cod_pratica>
	<prezzo>553,50</prezzo>
	<prezzoPsPlus>123,50</prezzoPsPlus>
	<commissioni>0</commissioni>
	<netto>0</netto>

Parametri:
- **status**: identifica l'esito dell'operazione
- **cod_pratica**: indica l'identificativo della pratica
- **prezzo**: importo totale
- **prezzoPsPlus**: importo dell'assicurazione Prenota Sicuro Plus
- **commissioni**
- **netto**

Risposta (esito negativo) JSON:

{
	"status": "KO",
	"message": "Impossibile confermare un preventivo: CNF0002 - PRATICA NON TROVATA"
}

Risposta (esito negativo) XML:

	<status>
		KO
	</status>
	<message>
		Impossibile confermare un preventivo: CNF0002 - PRATICA NON TROVATA
	</message>
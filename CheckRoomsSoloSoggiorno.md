#checkRooms: Solo Soggiorno

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

|**Descrizione:**||
|----------------||
||usata per verificare la reale disponibilità delle stanze, mostrando le diverse tipologie e caratteristiche delle stesse.|
|**Esempio Request:**|
|--------------------|
|richiesta di una stanza per 2 adulti e una stanza per 2 adulti e 1 bambino di 5 anni. Il soggiorno inizia in data 11/12/2013 e termina in data 25/12/2013 presso la struttura Sharm Reef Resort di Scharm El Sheik (codice struttura 001MSS38120H)|
|**REST**|**SOAP**|
|{
	"username": "00100",
	"password": "XXXXXX",
	"codice_struttura": "001MSS72047H",
	"data_inizio": "2013-12-11",
	"data_fine": "2013-12-25",
	"rooms": [
		{
			"adults": 2
		},
		{
			"adults": 2,
			"childs": "5"
		}
	]
}|


	<?xml version="1.0" encoding="UTF-8" ?>
	<checkRoomsSoloSoggiornoRQ>
		<username>00100</username>
		<password>XXXXXX</password>
		<codice_struttura>001MSS72047H</codice_struttura>
		<data_inizio>2013-12-11</data_inizio>
		<data_fine>2013-12-25</data_fine>
		<rooms>
			<room>
				<adults>2</adults>
			</room>
			<room>
				<adults>2</adults>
				<childs>5</childs>
			</room>
		</rooms>
	</checkRoomsSoloSoggiornoRQ>

	

**Input:**
- **username**
- **password**
- **codice_struttura**: identificativo della struttura presso la quale il cliente vuole soggiornare (codice ottenuto dalla funzione "getCacheData")
- **data_inizio**: formato YYYY-MM-DD (2012-07-10)
- **data_fine**: formato YYYY-MM-DD (2012-07-10)
- **rooms**: tipologia di camera (la struttura di questo elemento è **IDENTICA** a quella della funzione "getCacheData")
- **lang**


Sintassi:
	soap checkRooms(string usesrname, string password, string codice_struttura, date data_inizio, date data_fine, Avrooms rooms, [string lang])


	client = new SoapClient("http://195.96.200.202/webservice/ws/service");
    codice_localita = "655";
    List<Avroom> rooms = new ArrayList<>();
    Avroom avroom_1 = new Avroom();
    avroom_1.setAdults(2);
    rooms.add(avroom_1);
    Avroom avroom_2 = new Avroom();
    avroom_2.setAdults(2);
    avroom_2.setChilds("5");
    rooms.add(avroom_2);
    res = client.checkRooms("00100", "XXXXXX", "001MSS72047H", "2013-12-11", "2013-12-25", rooms);

**Esempio Response:**

**REST**

Response JSON:
	{ 
		"info": {
			"key_hotel": "MSS38120"
		},
		"rooms": {
			"1": [
				{
					"codice_hid": "DB",
					"codice_hid_ext": "Camera doppia",
					"netto": "0",
					"commissione": "5.00",
					"codice_trattamento": "AI",
					"codice_sistemazione": "DB",
					"prezzo": "241.40",
					"prezzoPsPlus": "49.40",
					"commissione_imp": "8.10",
					"disponibilita": "5",
					"pax": "2",
					"chd": "0",
					"desc_sistemazione": "Camera doppia"
				}
			],
			"2": [
				{
					"codice_hid": "C3",
					"codice_hid_ext": "Camera 3 persone",
					"netto": "0",
					"commissione": "5.00",
					"codice_trattamento": "AI",
					"codice_sistemazione": "C3",
					"prezzo": "312.10",
					"prezzoPsPlus": "74.10",
					"commissione_imp": "9.65",
					"disponibilita": "5",
					"pax": "3",
					"chd": "1",
					"desc_sistemazione": "Camera 3 persone"
				}
			]
		}
	}

**SOAP**

	<?xml version="1.0" encoding="UTF-8" ?>
	<checkRoomsSoloSoggiornoRS>
		<response>
			{ "info": { "key_hotel": "MSS38120" }, "rooms": { "1": [ { "codice_hid": "DB", "codice_hid_ext": "Camera doppia", "netto": "0", "commissione": "5.00", "codice_trattamento": "AI", "codice_sistemazione": "DB", "prezzo": "241.40", "prezzoPsPlus": "49.40", "commissione_imp": "8.10", "disponibilita": "5", "pax": "2", "chd": "0", "desc_sistemazione": "Camera doppia" } ], "2": [ { "codice_hid": "C3", "codice_hid_ext": "Camera 3 persone", "netto": "0", "commissione": "5.00", "codice_trattamento": "AI", "codice_sistemazione": "C3", "prezzo": "312.10", "prezzoPsPlus": "74.10", "commissione_imp": "9.65", "disponibilita": "5", "pax": "3", "chd": "1", "desc_sistemazione": "Camera 3 persone" } ] } }
		</response>
	</checkRoomsSoloSoggiornoRS>

Response XML:

	<?xml version="1.0" encoding="UTF-8" ?>
	<info>
		<key_hotel>MSS38120</key_hotel>
	</info>
	<rooms>
		<1>
			<codice_hid>DB</codice_hid>
			<codice_hid_ext>Camera doppia</codice_hid_ext>
			<netto>0</netto>
			<commissione>5.00</commissione>
			<codice_trattamento>AI</codice_trattamento>
			<codice_sistemazione>DB</codice_sistemazione>
			<prezzo>241.40</prezzo>
			<prezzoPsPlus>49.40</prezzoPsPlus>
			<commissione_imp>8.10</commissione_imp>
			<disponibilita>5</disponibilita>
			<pax>2</pax>
			<chd>0</chd>
			<desc_sistemazione>Camera doppia</desc_sistemazione>
		</1>
		<2>
			<codice_hid>C3</codice_hid>
			<codice_hid_ext>Camera 3 persone</codice_hid_ext>
			<netto>0</netto>
			<commissione>5.00</commissione>
			<codice_trattamento>AI</codice_trattamento>
			<codice_sistemazione>C3</codice_sistemazione>
			<prezzo>312.10</prezzo>
			<prezzoPsPlus>74.10</prezzoPsPlus>
			<commissione_imp>9.65</commissione_imp>
			<disponibilita>5</disponibilita>
			<pax>3</pax>
			<chd>1</chd>
			<desc_sistemazione>Camera 3 persone</desc_sistemazione>
		</2>
	</rooms>

La risposta mostra una soluzione per ogni camera richiesta.

**Output:**
**key_hotel**: è l'id della struttura; necessario per portare a termine l'acquisto di una pratica. Viene rihiesto in input dalle funzioni "bookingRooms" e "getQuoteSSO";
**codice_hid**: sequenza di caratteri che identifica la stanza ed è richiesto (obbligatorio) per effettuare una prenotazione
**codice_hid_ext**: descrizione estesa del **"codice_hid"**
**netto**: può assumere i valori 0 oppure 1 ed è riferito al **"prezzo"**
*+commissioni**: indica il valore della commissione in percentuale;
**commissione_imp**: indica l'importo della commissione
**codice_trattamento**: sigla che definisce il trattamento applicato durante il soggiorno. Un elenco completo dei trattamenti si può ottenere mediante la funzione "getTratments"; questo valore deve essere usato in fase di prenotazione e/o richiesta preventivo
**codice_sistemazione**: codice che identifica la descrizione estesa della stanza; fare riferimento ai valori restituiti dalla funzione "getAccomodations" per le descrizioni esete
**prezzo**: indica l'importo totale per il soggiorno nel periodo richiesto con i trattamenti riportati; Nell'importo presentato è inclusa la quota assicurazione "prenota Sicuro Plus" e l'assicurazione obbligatoria;
**prezzoPsPlus**: importo dell'assicurazione facoltativa (Prenota Sicuro Plus) gia inclusa nel **prezzo** al punto sopra
**disponibilità**: n° di stanze ancora disponibili presso la struttura
**pax**: n° totale di persone (bambini inclusi)
**chd**: n° di bambini; il numero di adulti è dato dalla formula: pax - chd
**desc_sistemazione**: un ulteriore descrizione

Parametri obbligatori:
- **kay_hotel**
- **codice_hid**
- **codice_trattamento**
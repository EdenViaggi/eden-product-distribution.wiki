#getHotels - Anagrafica Strutture
Permette di ottenere tutte le informazioni anagrafiche sulle strutture di Eden Viaggi.

Sintassi
soap getHotels(String username, String password, String lang)

Parametri:
- username/password: username e password assegnati
- lang: facoltativo; lingua in cui si vogliono prelevare le informazioni

Esempio:

	client = new SoapClient("http://195.96.200.202/webservice/Ws/service");
	res = client.gethotels("00100", "XXXXXX", "it");

Risposta JSON:

{
	"0": {
		"id": "72145",
		"program": "MKR",
		"name": "Pensione Esperida",
		"type": "Aparthotel",
		"publication_name": "MARGO' GRECIA 2013",
		"publication_type": "margo_greciaturchia",
		"table_name": "",
		"category": "Chiavi 2 ",
		"indirizzo": ".",
		"zip_code": "",
		"latitude": "35.4748670",
		"longitude": "27.1908570",
		"phone": "",
		"fax": "",
		"number_of_rooms": "0",
		"currency": "EUR",
		"credit_card_accepted": "",
		"checkin_time": "",
		"checkout_time": "",
		"min_price": "",
		"max_price": "",
		"id_loc": "311"
	},
	...
}

Risposta XML:

	<0>
		<id>72145</id>
		<program>MKR</program>
		<name>Pensione Esperida</name>
		<type>Aparthotel</type>
		<publication_name>MARGO' GRECIA 2013</publication_name>
		<publication_type>margo_greciaturchia</publication_type>
		<table_name></table_name>
		<category>Chiavi 2 </category>
		<indirizzo>.</indirizzo>
		<zip_code></zip_code>
		<latitude>35.4748670</latitude>
		<longitude>27.1908570</longitude>
		<phone></phone>
		<fax></fax>
		<number_of_rooms>0</number_of_rooms>
		<currency>EUR</currency>
		<credit_card_accepted></credit_card_accepted>
		<checkin_time></checkin_time>
		<checkout_time></checkout_time>
		<min_price></min_price>
		<max_price></max_price>
		<id_loc>311</id_loc>
	</0>
	...
	<n>
	</n>

Ogni blocco rappresenta una struttura con le proprie generalità. Il capo **id_loc** corrisponde alla località di appartenenza della struttura, per identificare esplicitamente il nome della località si faccia riferimento al campo **id** restituito dalla funzione **getPlaces**.
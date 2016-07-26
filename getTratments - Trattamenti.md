#getTratments - Trattamenti
Permette di ottenere tutte le tipologie di trattamento.

Sintassi:
	soap getTratments(String username, String password, String lang)

Parametri:
- username/password: username e password assegnati
- lang: facoltativo; lingua in cui si vogliono prelevare le informazioni

Esempio:
	
	client = new SoapClient("http://195.96.200.202/webservice/Ws/service");
	res = client.getTreatments("00100", "XXXXXX");

Risposta JSON:

{
	"0": {
		"id": "BB ",
		"txt": "PERNOTTAMENTO E 1a COLAZ."
	},
	"1": {
		"id": "PE ",
		"txt": "SOLO PERNOTTAMENTO"
	},
	....,
	"lang": "it"
}

Risposta XML:

	<0>
		<id>BB </id>
		<txt>PERNOTTAMENTO E 1a COLAZ.</txt>
	</0>
	<1>
		<id>PE </id>
		<txt>SOLO PERNOTTAMENTO</txt>
	</1>
	...
	<lang>it</lang>
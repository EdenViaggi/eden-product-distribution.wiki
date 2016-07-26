#getAccomodations - Sistemazioni
Permette di ottenere tutte le tipologie di sistemazione.

Sintassi:
	soap getAccomodations(String username, String password, String lang)

Parametri:
- username/password: username e password assegnati
- lang: facoltativo; la lingua in ciu si vogliono prelevare le informazioni

Esempio:
	client = new SoapClient("http://195.96.200.202/webservice/Ws/service");
	res = client.getAccomodations("00100", "XXXXXX", "it");

Risposta JSON:

{
	"0": {
		"id": "DB*STD",
		"txt": "Camera doppia standard"
	},
	"1": {
		"id": "SB*STD",
		"txt": "Camera singola standard"
	},
	"2": {
		"id": "C3*STD",
		"txt": "Camera 3 persone standard"
	},
	"3": {
		"id": "DB****",
		"txt": "Camera doppia"
	},
	"4": {
		"id": "SB****",
		"txt": "Camera singola"
	},....,
	"lang": "it"
}

Risposta XML:

	<0>
		<id>DB*STD</id>
		<txt>Camera doppia standard</txt>
	</0>
	<1>
		<id>SB*STD</id>
		<txt>Camera singola standard</txt>
	</1>
	<2>
		<id>C3*STD</id>
		<txt>Camera 3 persone standard</txt>
	</2>
	<3>
		<id>DB****</id>
		<txt>Camera doppia</txt>
	</3>
	<4>
		<id>SB****</id>
		<txt>Camera singola</txt>
	</4>
	<lang>it</lang>
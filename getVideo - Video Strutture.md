#getVideo - Video Strutture
Restituisce i video relativi alle strutture di Eden Viaggi: viene restituito l'elenco dei link video (e una serie di informazioni aggiuntive) relativi alle strutture.

Sintassi:
soap getVideo(String username, String password, String ids)

Parametri:
- username/password: username e password assegnati
- ids: facoltativo; se NON presente, la procedura restituisce l'elenco dei link alle immagini di tutte le strutture. Se PRESENTE, deve essere una stringa dai valori (separati da virgola) corrispondenti agli ID delle strutture di Eden Viaggi

Esempio (ricerca di tutti i video):

	client = new SoapClient("http://195.96.200.202/webservice/cache/service");
	res = client.getVideo("00100", "XXXXXX");

Risposta JSON:

[
	{
		"id":"55077",
		"titolo":"Hotel Playa Esmeralda - Costa Calma, Spagna",
		"descrizione":"L'Hotel Playa Esmeralda si trova in Costa Calma all'inizio della spiaggia di Sotavento...",
		"durata":"76",
		"link":"http://www.youtube.com/watch?v=wJwyyXHzeN8",
		"thumb":"http://i1.ytimg.com/vi/wJwyyXHzeN8/hqdefault.jpg"
	},
	{
		"id":"80026",
		"titolo":"Hotel Marianna - Mykonos Town, Grecia",
		"descrizione":"La struttura Hotel Marianna si trova a Mykonos Town, Isola di Mykonos, Isole Cicladi, Grecia...",
		"durata":"89",
		"link":"http://www.youtube.com/watch?v=ZyFF28B985E",
		"thumb":"http://i1.ytimg.com/vi/ZyFF28B985E/hqdefault.jpg
	}
]

Risposta XML:

	<0>
		<id>72081</id>
		<index>0</index>
		<link>http://195.96.200.202/images/3174/51694_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg</link>
	</0>
	<1>
		<id>72081</id>
		<index>1</index>
		<link>http://195.96.200.202/images/3174/53250_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg</link>
	</1>
	<2>
		<id>72081</id>
		<index>0</index>
		<link>http://195.96.200.202/images/3174/49216_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg</link>
	</2>
	<3>
		<id>56109</id>
		<index>1</index>
		<link>http://195.96.200.202/images/6944/93901_Residence_Villaggio_Turistico_Defensola Vieste_z_.jpg</link>
	</3>
	<4>
		<id>56109</id>
		<index>0</index>
		<link>http://195.96.200.202/images/6944/93902_Residence_Villaggio_Turistico_Defensola_Vieste_z_.jpg</link>
	</4>

Esempio (ricerca per due strutture):

	client = new SoapClient("http://195.96.200.202/webservice/cache/service");
	res = client.getVideo("00100", "XXXXXX", "55077", "80026");

Descrizione campi:
- **id**: identificativo della struttura
- **titolo**: titolo del video
- **descrizione**: breve descrizione del video
- **durata**: durata del video in secondi
- **link**: link al video
- **thumb**: url completo dove reperire l'immagine del video
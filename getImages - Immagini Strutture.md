#getImages - Immagini Strutture
Le immagini delle strutture di Eden Viaggi possono essere ottenute con la chiamata alla procedura getImages(): viene restituito iun elenco di link verso le immagini relative alle strutture.
**NB: le immagini presenti agli indirizzi restituite devono essere scaricate e importate sul proprio sistema.**

Sintassi:
soap getImages(String username, String password, String ids)

Parametri:
- username/password: username e password assegnati
- ids: facoltativo; se NON presente, le procedura restituisce l'elenco dei link allae immagini di tutte le strutture. Se presente, deve essere una stringa dai valori (separa da virgola) corrispondenti agli ID delle strutture di Eden Viaggi.

Esempio (ricerca di tutte le immagini):
	client = new SoapClient("http://195.96.200.202/webservice/Ws/service")
	res = client.getImages("00100", "XXXXXX")

Risposta JSON:

[
	{
		"id": "72081",
		"index": "0",
		"link":
		"http://195.96.200.202/images/3174/51694_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg"
	},
	{
		"id": "72081",
		"index": "1",
		"link":
		"http://195.96.200.202/images/3174/53250_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg"
	},
	{
		"id": "72081",
		"index": "0",
		"link":
		"http://195.96.200.202/images/3174/49216_Hotel_Punta_Arabi_Club_Es_Canar_z_.jpg"
	},
	{
		"id": "56109",
		"index": "1",
		"link":
		"http://195.96.200.202/images/6944/93901_Residence_Villaggio_Turistico_Defensola Vieste_z_.jpg"
	},
	{
		"id": "56109",
		"index": "0",
		"link":
		"http://195.96.200.202/images/6944/93902_Residence_Villaggio_Turistico_Defensola_Vieste_z_.jpg"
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

Esempio (ricerca descrizione per due strutture):

	client = new SoapClient("http://195.96.200.202/webservice/cache/service");
	id = "56109", "72089";

Descrizione campi:
1. id: identificativo della struttura
2. index: può assumere i valori 1 o 0. Nel primo caso (1) indica l'immagine di riferimento (principale) della struttura, nel secondo (0) un immagine della galleria.
3. link: indica la locazione in cui si trova l'immagine
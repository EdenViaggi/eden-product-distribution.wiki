#getInfos - Descrizione Strutture
Le informazioni dettagliate sulle strutture di Eden Viaggi possono essere ottenute con la chiamata alla procedura getInfos(), la quale restituisce un elenco di link a files html contenenti le descrizioni.

Sintassi:
soap getInfos(String username, String password, String ids, String lang)

Parametri:
- username/password: username e password assegnati
- ids: facoltativo; se NON presente, la procedura restituisce un elenco di link alle descrizioni di tutte le strutture. Se presente, DEVE essere un stringa contenente gli id (separati da virgola) delle strutture di Eden Viaggi (campo id) ottenuti dalla chiamata a getHotels vista precedentemente
- lang: facoltativo; lingua in cui si vogliono prelevare le informazioni

Esempio (ricerca di tutte le descrizioni):

client = new SoapClient("http://195.96.200.202/webservice/Ws/service");
res = client.getInfos("00100", "XXXXXX", "it");

Risposta JSON:

[
	{
		"id": "1000",
		"link": "http://a.b.c.d/info/fheyh.html"
	},
	...
]

Risposta XML:

	<0>
		<id>1000</id>
		<link>http://a.b.c.d/info/fheyh.html</link>
	</0>
	...
	<n>
		...
	</n>

Esempio (ricerca descrizione per due strutture):

	client = new SoapClient("http://195.96.200.202/webservice/Ws/service"); 
	res = client.getInfos("00100", "XXXXXX", ids);

Risposta JSON:

[
	{
		"id": "72275",
		"link": "http://195.96.200.202/info/18965.html"
	},
	{
		"id": "80007",
		"link": "http://195.96.200.202/info/19190.html"
	}
]

Risposta XML:

	<0>
		<id>72275</id>
		<link>http://195.96.200.202/info/18965.html</link>
	</0>
	<1>
		<id>80007</id>
		<link>http://195.96.200.202/info/19190.html</link>
	</1>
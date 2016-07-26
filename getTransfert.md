#getTransfert
La funzione restituisce l'elenco dei transfert data una struttura alberghiera, un eroporto, una data di inizio e una data di fine soggiorno.
E' necessario indicare l''identificativo della struttura prescelta (key_hotel), la data di arrivo all'aeroporto (data_inizio), la data di partenza dalla struttura ospitante (data_fine) e il codice IATA dell'aeroporto di arrivo (apt).
L'elemento "transferts" contiene le informazioni relative ai singoli transfert.
L'importo è da intendersi a persona.

Sintassi:
soap getTransgert(string username, string password, string key_hotel, date data_inizio, date data_fine, string apt, string lang)

Descrizione parametri:

username/password: username e password assegnati
key_hotel: indica l'id della struttura presso la quale il cliente vuole soggiornare
data_inizio/fine: data di inizio/fine soggiorno; formato YYYY-MM-DD (2013-07-10)
apt: codice IATA dell'aeroporto di arrivo
lang: lingua in cui si vogliono prelevare le informazioni; facoltativo

	client = new SoapClient("http://195.96.200.202/webservice/ws/service");
	res = client.getTransfert("00100, "XXXXXX", "71838", "2013-09-21", "2013-09-26", "OLB");

Risposta JSON (esito positivo):

{
	"status":"OK",
	"transferts": [
		{
			"descrizione":"Auto 1/3 posti",
			"persone":"03",
			"importoAd":"138,00",
			"importoTipo":"T",
			"importoCh":"0,01",
			"etaChild":"12",
			"importoIn":"0,01",
			"etaInfant":"2",
			"keyvendita":"1130921AOLBHORMA1303000000003000000000",
			"dataTransfert":"21/09/2013",
			"pickupDa":"A",
			"servizioDa":"OLBIA",
			"pickupA":"H",
			"servizioA":"EDEN VILLAGE MARINA COUNTRY"
		},
		{
			"descrizione":"Auto 1/3 posti",
			"persone":"03",
			"importoAd":"138,00",
			"importoTipo":"T",
			"importoCh":"0,01",
			"etaChild":"12",
			"importoIn":"0,01",
			"etaInfant":"2",
			"keyvendita":"1130926AOLBHORMA1301000000003000000000",
			"dataTransfert":"26/09/2013",
			"pickupDa":"H",
			"servizioDa":"EDEN VILLAGE MARINA COUNTRY",
			"pickupA":"A",
			"servizioA":"OLBIA"
		}
	]
}

Risposta XML (esito positivo):

	<status>OK</status>
	<transferts>
		<descrizione>Auto 1/3 posti</descrizione>
		<persone>03</persone>
		<importoAd>138,00</importoAd>
		<importoTipo>T</importoTipo>
		<importoCh>0,01</importoCh>
		<etaChild>12</etaChild>
		<importoIn>0,01</importoIn>
		<etaInfant>2</etaInfant>
		<keyvendita>1130921AOLBHORMA1303000000003000000000</keyvendita>
		<dataTransfert>21/09/2013</dataTransfert>
		<pickupDa>A</pickupDa>
		<servizioDa>OLBIA</servizioDa>
		<pickupA>H</pickupA>
		<servizioA>EDEN VILLAGE MARINA COUNTRY</servizioA>
	</transferts>
	<transferts>
		<descrizione>Auto 1/3 posti</descrizione>
		<persone>03</persone>
		<importoAd>138,00</importoAd>
		<importoTipo>T</importoTipo>
		<importoCh>0,01</importoCh>
		<etaChild>12</etaChild>
		<importoIn>0,01</importoIn>
		<etaInfant>2</etaInfant>
		<keyvendita>1130926AOLBHORMA1301000000003000000000</keyvendita>
		<dataTransfert>26/09/2013</dataTransfert>
		<pickupDa>H</pickupDa>
		<servizioDa>EDEN VILLAGE MARINA COUNTRY</servizioDa>
		<pickupA>A</pickupA>
		<servizioA>OLBIA</servizioA>
	</transferts>

Descrizione dei campi:
- **descrizione**: descrizione della tipologia di transfert proposto
- **persone**: identifica il numero di persone del transfert. **attenzione**: non indica il n° di persone che stiamo chiedendo nella prenotazione, ma il n° di persone per cui il transfert è stato concepito. Alcuni servizi sono per più persone, a prescindere poi da quelle effettive che lo utilizzeranno. Esempio: servizio di transfert [macchina da 4 persone] avrà sempre lo stesso costo, a prescindere che ad usufruirne saranno 1,2,3 o 4 persone.
- **importoAd**: indica l'importo del transfert
- **importoTipo**: può avere come valore, P (a persona) oppure T (totale)
- **importoCh**: importo per i bambini (da 2 a 11 anni), se non presente significa che non è previsto
- **etaChild**: indica l'età dalla quale un bambino è da considerarsi adulto; esempio: 12 significa che a partire dal dodicesimo anno di età (compreso) è da considerarsi come adulto.
- **importoIn**: indica l'importo per neonato (da 0 a 1 anno), se non presente significa che non è previsto
- **etaInfant**: indica l'età dalla quale un neonato è da considerarsi bambino, Esempio: 2 significa che a partire dal secondo anno di età (compreso) è da considerasi come bambino.
- **keyvendita**: indica il transfert che andrà indicato nei campi "keyTransfertA" e "keyTransfertR" della chiamata "getQuoteSSO" a seconda che si tratti di un transfert di andata (keyTransfertA: aeroporto -> hotel) o di ritorno keyTransfertR: hotel -> aeroporto)
- ** dataTransfert**: indica la data dell'effettuazione del transfert
- **pickupDa**: identifica il punto di pickup (partenza) del transfert; A (Aeroporto), H (Hotel)
- **sevizioDa**: indica il punto di partenza del transfert (es: Nome Hotel)
- ** pickupA**: identifica il punto di pickup (arrivo) del transfert; A (Aeroporto), H (Hotel)
- **servizioA**: indica il punto di arrivo del transfert (Es: Nome Hotel).
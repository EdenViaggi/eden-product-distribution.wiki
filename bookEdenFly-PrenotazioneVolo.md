#bookEdenFly - Prenotazione Volo
La prenotazione di un volo avviene tramite la chiamata alla funzione bookFly. Alcuni parametri sono ottenuti dalla funzione precendente (checkFly), in particolare: **key_pacchetto** e **a_dt_partenza**.

Sintassi:
soap bookEdenFly(String username, String password, String key_pacchetto, Date a_dt_partenza, Integer adulti, Integer bambini, Integer infanti, Persons passeggeri)

Parametri:
- username/password: username e password assegnati
- key_pacchetto: codice associato al volo richiesto, ossia il parametro **key_pacchetto** restituito dalla funzione **checkFly**
- a_dt_partenza: data di partenza in formato YYYY-MM-DD, ossia il parametro **a_dt_partenza** restituito dalla funzione **checkFly**
- adulti: n° adulti (più di 12 anni) che viaggeranno; massimo 4
- bambini: n° bambini (da 2 a 12 anni) che viaggeranno; massimo 4
- infanti: n° di neonati (fino a 2 anni non compiuti) che viaggeranno; massimo 4
- passegger: array di Person che comunico a Eden Viaggi i dati dei passeggeri; tanti Person quanti sono i passeggeri; massimo 12.

	Dettaglio:
	List<Person> persons = new ArrayList<>();
	Person person_1 = new Person();
	person_1.setTitle("Mr");
	person_1.setName("Test1");
	person_1.setSurname("TestSurname");
	person_1.setBorn("1976-08-26");
	person_1.setPhone("");
	person_1.setCf("");
	persons.add(person_1);
	Person person_2 = new Person();
	person_2.setTitle("Ms");
	person_2.setName("Test2");
	person_2.setSurname("Test2Surname");
	person_2.setBorn("1974-08-26");
	person_2.setPhone("");
	person_2.setCf("");
	persons.add(person_2);

	- title: identifica il titolo dell'ospite e deve essere uno dei seguenti valori: MR, MS, Sig.ra, Sig. Può essere vuoto se l'ospite in questione è un bambino (meno di 12 anni), altrimenti è sempre obbligatorio
	- name: nome dell'ospite; obbligatorio
	- surname: il cognome dell'ospite; obbligatorio
	- born: data di nascita dell'ospite nel formato YYYY-MM-DD; obbligatorio;
	- phone: numero di telefono dell'ospite; può essere vuoto, ma deve essere sempre dichiarato;
	- cf: codice fiscale dell'ospite; può essere vuoto, ma deve essere sempre dichiarato

Esempio: prenotazione di un volo in data 24/11/2013 da Milano Malpensa a Sharm El Sheik con ritorno per due adulti.

	List<Person> passeggeri = new ArrayList<>();
	Person person_1 = new Person();
	person_1.setTitle("Mr");
	person_1.setName("Test1");
	person_1.setSurname("TestSurname");
	person_1.setBorn("1976-08-26");
	person_1.setPhone("");
	person_1.setCf("");
	passeggeri.add(person_1);
	Person person_2 = new Person();
	person_2.setTitle("Mrs");
	person_2.setName("Test2");
	person_2.setSurname("Test2Surname");
	person_2.setBorn("1974-08-26");
	person_2.setPhone("");
	person_2.setCf("");
	passeggeri.add(person_2);
	
	client = new SoapClient("http://195.96.200.202/webservice/Ws/service");
	res = client.bookEdenFly("00100", "XXXXXX", "2316", "2013-11-24", 2, 0, 0, passeggeri);

Risposta (esito positivo) JSON:

{
	"status": "OK",
	"cod_pratica": "2188096",
	"prezzo": "1.001,00",
	"commissioni": "15,00",
	"netto": 1,
	"righePreventivo": [
		{
			"tipo": "Volo Andata",
			"quantita": " 2",
			"importo": "300,00",
			"segno": "+",
			"descrizione": "Volo MILANO MALPENSA/SHARM EL SHEIKH",
			"in": "24/11/13",
			"out": "",
			"aer_partenza": "MXP",
			"aer_arrivo": "SSH",
			"cod_volo": "BV 744 Y 7:00 12:10",
			"operatore_volo": "BV",
			"classe_volo": "Y",
			"extra": ""
		},
		{
			"tipo": "Descrizione",
			"quantita": "",
			"importo": "",
			"segno": "",
			"descrizione": "BV 744 Y 7:00 12:10 Pax: 2Ad.- 1Ch."
		},
		{
			"tipo": "Voci varie",
			"quantita": " 1",
			"importo": "66,18",
			"segno": "+",
			"descrizione": "Adeguamento carburante"
		},
		{
			"tipo": "Voci varie",
			"quantita": " 2",
			"importo": "188,34",
			"segno": "+",
			"descrizione": "Oneri ADULTI"
		},
		{
			"tipo": "Voci varie",
			"quantita": " 1",
			"importo": "90,38",
			"segno": "+",
			"descrizione": "Oneri CHILD"
		},
		{
			"tipo": "Volo Ritorno",
			"quantita": " 2",
			"importo": "",
			"segno": "",
			"descrizione": "Volo SHARM EL SHEIKH/MILANO MALPENSA",
			"in": "31/11/13",
			"out": "31/11/13",
			"aer_partenza": "SSH",
			"aer_arrivo": "MXP",
			"cod_volo": "BV 745 Y 22:10 2:40",
			"operatore_volo": "BV",
			"classe_volo": "Y",
			"extra": ""
		},
		{
			"tipo": "Descrizione",
			"quantita": "",
			"importo": "",
			"segno": "",
			"descrizione": "BV 745 Y 22:10 2:40 Pax:2Ad.-1Ch."
		},
		{
			"tipo": "Assicurazione Obbligatoria",
			"quantita": " 2",
			"importo": "282,00",
			"segno": "+",
			"descrizione": "Prenota Sicuro"
		},
		{
			"tipo": "Assicurazione facoltativa",
			"quantita": " 2",
			"importo": "74,10",
			"segno": "+",
			"descrizione": "Prenota Sicuro PLUS (facoltativo)"
		}
	]
}

Risposta (esito positivo) JSON:

	<status>OK</status>
	<cod_pratica>2188096</cod_pratica>
	<prezzo>1.001,00</prezzo>
	<commissioni>15,00</commissioni>
	<netto>1</netto>
	<righePreventivo>
		<tipo>Volo Andata</tipo>
		<quantita> 2</quantita>
		<importo>300,00</importo>
		<segno>+</segno>
		<descrizione>Volo MILANO MALPENSA/SHARM EL SHEIKH</descrizione>
		<in>24/11/13</in>
		<out></out>
		<aer_partenza>MXP</aer_partenza>
		<aer_arrivo>SSH</aer_arrivo>
		<cod_volo>BV 744 Y 7:00 12:10</cod_volo>
		<operatore_volo>BV</operatore_volo>
		<classe_volo>Y</classe_volo>
		<extra></extra>
	</righePreventivo>
	<righePreventivo>
		<tipo>Descrizione</tipo>
		<quantita></quantita>
		<importo></importo>
		<segno></segno>
		<descrizione>BV 744 Y 7:00 12:10 Pax: 2Ad.- 1Ch.</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Voci varie</tipo>
		<quantita> 1</quantita>
		<importo>66,18</importo>
		<segno>+</segno>
		<descrizione>Adeguamento carburante</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Voci varie</tipo>
		<quantita> 2</quantita>
		<importo>188,34</importo>
		<segno>+</segno>
		<descrizione>Oneri ADULTI</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Voci varie</tipo>
		<quantita> 1</quantita>
		<importo>90,38</importo>
		<segno>+</segno>
		<descrizione>Oneri CHILD</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Volo Ritorno</tipo>
		<quantita> 2</quantita>
		<importo></importo>
		<segno></segno>
		<descrizione>Volo SHARM EL SHEIKH/MILANO MALPENSA</descrizione>
		<in>31/11/13</in>
		<out>31/11/13</out>
		<aer_partenza>SSH</aer_partenza>
		<aer_arrivo>MXP</aer_arrivo>
		<cod_volo>BV 745 Y 22:10 2:40</cod_volo>
		<operatore_volo>BV</operatore_volo>
		<classe_volo>Y</classe_volo>
		<extra></extra>
	</righePreventivo>
	<righePreventivo>
		<tipo>Descrizione</tipo>
		<quantita></quantita>
		<importo></importo>
		<segno></segno>
		<descrizione>BV 745 Y 22:10 2:40 Pax:2Ad.-1Ch.</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Assicurazione Obbligatoria</tipo>
		<quantita> 2</quantita>
		<importo>282,00</importo>
		<segno>+</segno>
		<descrizione>Prenota Sicuro</descrizione>
	</righePreventivo>
	<righePreventivo>
		<tipo>Assicurazione facoltativa</tipo>
		<quantita> 2</quantita>
		<importo>74,10</importo>
		<segno>+</segno>
		<descrizione>Prenota Sicuro PLUS (facoltativo)</descrizione>
	</righePreventivo>

Questo è lo stesso esempio della funzione checkFly ma con un prezzo molto maggiore. Queto è dovuto al fatto che checkFly non considera l'adeguamento carburante, le età dei bambini ed eventuali assicurazioni. In questo caso il solo volo di a/r per i tre passeggeri è costato 300,00€ mentre gli importi che hanno fatto la differenza sono stati:
- **adeguamento carbunte**: 66,18€
- **oneri adulti**: 188,34€
- **oneri child**: 90, 38€
- **assicurazione obbligatoria**: 282,00€
- **assicurazione facoltativa**: 74,10€

Sommando tutti questi valori alla 300,00€ del viaggio, si ha il totale di 1.001,00€.

Risposta (esito negativo) JSON:

	[
		{
			"status": "KO"
		},
		{
			"message": "Impossibile generare un preventivo"
		}
	]

Risposta (esito negativo) XML:

	<status>KO</status>
	<message>Impossibile generare un preventivo</message>
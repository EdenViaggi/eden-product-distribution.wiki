#checkFly - Ricerca Voli
La ricerca dei voli nel database avviene con la chiamata alla funzione checkFly.

Sintassi:
soap checkFly(String username, String password, String apt_from, String apt-to, Date data_partenza, Date data_rientro, String classe, Integer adulti, Integer children, Integer infant)

Parametri:
- username/password: username e password assegnate
- apt_from: codice IATA dell'aeroporto di partenza
- apt_to: codice IATA dell'aeroport di destinazione
- data_partenza: data di partenza richiesta; formato YYYY-MM-DD (2012-07-10)
- data_rientro: può essere sia una string vuota che un data in formato YYYY-MM-DD; in quest'ultimo caso viene cercata all'interno della base dati di Eden Viaggi una soluzione che abbia come data di partenza il valore specificato in data_partenza e come data di rientro la data specificato in data_rientro. Generalmente i risultati ottenuti sono i voli a/r legati ai pacchetti vacanza
- classe: indica la classe in cui si desidera viaggiare; volori possibili: Y, J, C
- adulti: n° di passeggeri adulti; massimo 4
- children: n° di bambini; massimo 4
- infant: n° di neonati; massimo 4

Esempio:
Viene cercato un volo (solo andata) da Mila Malpensa (MXP) a Sharm El Sheik (SSH) con data di partenza il 24-11-2013 e rientro il 31-11-2013. I viaggiatori sono 2 adulti.

	client = new SoapClient("http://195.96.200.202/webservice/Ws/service");
	res = client.checkFly("00100", "XXXXXX", "MXP", "SSH", "2013-03-24", "2013-03-31", "Y", 2, 0, 0);

Risposta (esito positivo) JSON:

[
	{
		"key_pacchetto": "2316",
		"prezzo_adulto": "200.00",
		"prezzo_child": "0.00",
		"prezzo_infant": "0.00",
		"commisioni": "Y",
		"perc_commissioni": "5.00",
		"a_key_volo": "229803",
		"a_apt_partenza_codice": "MXP",
		"a_apt_destino_codice": "SSH",
		"a_dt_partenza": "2013-11-24",
		"a_ora_partenza": "7.00",
		"a_ora_arrivo": "12.10",
		"a_sigla_compagnia": "BV ",
		"a_nome_compagnia": "BLUE PANORAMA",
		"a_numero_volo": "744",
		"a_classe": "Y",
		"r_key_volo": "229816",
		"r_apt_partenza_codice": "SSH",
		"r_apt_destino_codice": "MXP",
		"r_data_partenza": "2013-11-31",
		"r_ora_partenza": "22.10",
		"r_ora_arrivo": "2.40",
		"r_sigla_compagnia": "BV",
		"r_nome_compagnia": "BLUE PANORAMA",
		"r_numero_volo": "745",
		"r_classe": "Y"
	}
]

Risposta (esito positivo) XML:

	<key_pacchetto>2316</key_pacchetto>
	<prezzo_adulto>200.00</prezzo_adulto>
	<prezzo_child>0.00</prezzo_child>
	<prezzo_infant>0.00</prezzo_infant>
	<commisioni>Y</commisioni>
	<perc_commissioni>5.00</perc_commissioni>
	<a_key_volo>229803</a_key_volo>
	<a_apt_partenza_codice>MXP</a_apt_partenza_codice>
	<a_apt_destino_codice>SSH</a_apt_destino_codice>
	<a_dt_partenza>2013-11-24</a_dt_partenza>
	<a_ora_partenza>7.00</a_ora_partenza>
	<a_ora_arrivo>12.10</a_ora_arrivo>
	<a_sigla_compagnia>BV </a_sigla_compagnia>
	<a_nome_compagnia>BLUE PANORAMA</a_nome_compagnia>
	<a_numero_volo>744</a_numero_volo>
	<a_classe>Y</a_classe>
	<r_key_volo>229816</r_key_volo>
	<r_apt_partenza_codice>SSH</r_apt_partenza_codice>
	<r_apt_destino_codice>MXP</r_apt_destino_codice>
	<r_data_partenza>2013-11-31</r_data_partenza>
	<r_ora_partenza>22.10</r_ora_partenza>
	<r_ora_arrivo>2.40</r_ora_arrivo>
	<r_sigla_compagnia>BV</r_sigla_compagnia>
	<r_nome_compagnia>BLUE PANORAMA</r_nome_compagnia>
	<r_numero_volo>745</r_numero_volo>
	<r_classe>Y</r_classe>

**NB**: il risultato contiene i campi necessari per terminare la prenotazione di un volo: i campi da "ricordare" sono **key_pacchetto** e **a_dt_partenza**.

In dettaglio:
- **key_pacchetto**: codice identificativo del/i volo/i, necessario per acquistare un volo
- **prezzo_adulto**: perzzo totale degli adulti
- **prezzo_child**: prezzo totale dei bambini
- **prezzo_infant**: prezzo totale dei neonati
- **commissioni**: se vale Y indica che sono state applicate delle commissioni
- **perc_commissioni**: percentaule delle commissioni
- **a_**: tutti i parametri che hanno questi due caratteri come prefisso, appartengono al volo di andata
- **r_**: tutti i parametri che hanno questi due caratteri come prefisso, appartengono al volo di ritorno

Risposta (esito negativo) JSON:

{
	"error": "nessuna soluzione trovata"
}

Risposta (esito negativo) XML:

	<error>
		nessuna soluzione trovata
	</error>
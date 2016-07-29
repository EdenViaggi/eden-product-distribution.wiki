**Descrizione:**

Permette di effettuare la conferma di un preventivo; aggiunge al preventivo anche le tratte aeree acquistate tramite sistemi esterni. In questo caso, il prezzo finale della pratica potrebbe differire rispoetto al preventivo precedentemente creato, in quanto vengono aggiunti gli importi relatvi alle tratte aeree.

**Esempio Request:**

**REST**
```json

```

**SOAP**
```xml

```


**Esempio Request (esito negativo):**

**REST**
```json
[  
   {  
      "id_session":"130327746111000005169896",
      "id_quote":"2294850",
      "routes":[  
         {  
            "dap":"Milano Malpensa",
            "caa":"SSH",
            "daa":"Sharm El Sheik",
            "sc":"BV",
            "dc":"BLUE PANORAMA",
            "nv":"1652",
            "dp":"2013-04-03",
            "da":"2013-04-06",
            "ds":"2013-12-21",
            "op":"08,00",
            "oa":"20,00",
            "ar":"a",
            "cv":"Y",
            "icb":"1220,00",
            "ita":"615,00",
            "itc":"0",
            "iti":"0",
            "vc":"euro",
            "ica":"0",
            "pva":"2",
            "pvc":"0",
            "pvi":"0",
            "tickets":[  
               {  
                  "title":"Sig.",
                  "name":"prova11",
                  "surname":"prova11",
                  "nb":"1234567890",
                  "pnr":"000000000"
               },
               {  
                  "title":"Sig.ra",
                  "name":"prova33",
                  "surname":"prova44",
                  "nb":"1qwe67xxx",
                  "pnr":"asd001200"
               }
            ]
         },
         {  
            "cap":"SSH",
            "dap":"Sharm El Sheik",
            "caa":"MXP",
            "daa":"Milano Malpensa",
            "sc":"EJ",
            "dc":"EASY JET",
            "nv":"8888",
            "dp":"2013-04-06",
            "da":"2013-04-06",
            "ds":"2013-12-12",
            "op":"05,00",
            "oa":"16,00",
            "ar":"a",
            "cv":"Y",
            "icb":"1100,00",
            "vc":"euro",
            "ica":"0",
            "ita":"560,00",
            "itc":"0",
            "iti":"0",
            "pva":"2",
            "pvc":"0",
            "pvi":"0",
            "tickets":[  
               {  
                  "title":"Sig.",
                  "name":"prova11",
                  "surname":"prova11",
                  "nb":"123aaa7890",
                  "pnr":"0000ccc00"
               },
               {  
                  "title":"Sig.ra",
                  "name":"prova22",
                  "surname":"prova22",
                  "nb":"123s567xxx",
                  "pnr":"0qq001200"
               }
            ]
         }
      ]
   }
]

{
  "status": "KO",
  "message": "Impossibile confermare un preventivo: INVALID SESSION ID OR SESSION EXPIRED"
}
```

**SOAP**
```xml
	<?xml version="1.0" encoding="UTF-8" ?>
	<0>
		<id_session>130327746111000005169896</id_session>
		<id_quote>2294850</id_quote>
		<routes>
			<route>
				<dap>Milano Malpensa</dap>
				<caa>SSH</caa>
				<daa>Sharm El Sheik</daa>
				<sc>BV</sc>
				<dc>BLUE PANORAMA</dc>
				<nv>1652</nv>
				<dp>2013-04-03</dp>
				<da>2013-04-06</da>
				<ds>2013-12-21</ds>
				<op>08,00</op>
				<oa>20,00</oa>
				<ar>a</ar>
				<cv>Y</cv>
				<icb>1220,00</icb>
				<ita>615,00</ita>
				<itc>0</itc>
				<iti>0</iti>
				<vc>euro</vc>
				<ica>0</ica>
				<pva>2</pva>
				<pvc>0</pvc>
				<pvi>0</pvi>
				<tickets>
					<ticket>
						<title>Sig.</title>
						<name>prova11</name>
						<surname>prova11</surname>
						<nb>1234567890</nb>
						<pnr>000000000</pnr>
					</ticket>
					<ticket>
						<title>Sig.ra</title>
						<name>prova33</name>
						<surname>prova44</surname>
						<nb>1qwe67xxx</nb>
						<pnr>asd001200</pnr>
					</ticket>
				</tickets>
			</route>
			<route>
				<cap>SSH</cap>
				<dap>Sharm El Sheik</dap>
				<caa>MXP</caa>
				<daa>Milano Malpensa</daa>
				<sc>EJ</sc>
				<dc>EASY JET</dc>
				<nv>8888</nv>
				<dp>2013-04-06</dp>
				<da>2013-04-06</da>
				<ds>2013-12-12</ds>
				<op>05,00</op>
				<oa>16,00</oa>
				<ar>a</ar>
				<cv>Y</cv>
				<icb>1100,00</icb>
				<vc>euro</vc>
				<ica>0</ica>
				<ita>560,00</ita>
				<itc>0</itc>
				<iti>0</iti>
				<pva>2</pva>
				<pvc>0</pvc>
				<pvi>0</pvi>
				<tickets>
					<ticket>
						<title>Sig.</title>
						<name>prova11</name>
						<surname>prova11</surname>
						<nb>123aaa7890</nb>
						<pnr>0000ccc00</pnr>
					</ticket>
					<ticket>
						<title>Sig.ra</title>
						<name>prova22</name>
						<surname>prova22</surname>
						<nb>123s567xxx</nb>
						<pnr>0qq001200</pnr>
					</ticket>
				</tickets>
			</route>
		</routes>
	</0>
	

	<?xml version="1.0" encoding="UTF-8" ?>
	<buyQuoteSSORS>
		<response>
			{ "status": "KO", "message": "Impossibile confermare un preventivo: INVALID SESSION ID OR SESSION EXPIRED" }
		</response>
	</buyQuoteSSORS>
```
Suunnitelma: Autokoulu Ajokaista

Asiakas: Tiina Ojala, ajo-opettaja, Autokoulu Ajokaista (Alajärvi) Toimeksianto: Nº 9, kurssilista ja ilmoittautuminen verkossa

1. Tavoite ja vaatimukset

Tavoite: Kävijä löytää sopivan kurssin ja voi lähettää ilmoittautumispyynnön verkossa ilman, että hän luovuttaa kesken.

Vaatimukset (toimeksiannosta):

Sivustolla näytetään tulevat kurssit: auto (B), moottoripyörä (A) ja traktori (T).
Jokaisesta kurssista näkyy alkamispäivä ja vapaiden paikkojen määrä.
Ilmoittautumislomakkeessa kysytään:
nimi
syntymäaika
yhteystiedot
kurssi
aiemmat ajokortit
tarvitaanko teoriakurssi englanniksi
alle 18-vuotiaalta huoltajan tiedot
Lomake huomaa virheet ja kertoo selvästi, miten ne korjataan.
Lomake kertoo selvästi, kun ilmoittautumispyyntö on valmis.
Asiakas vahvistaa paikan puhelimitse, joten lomake lähettää vain pyynnön.
IT-kumppani yhdistää lomakkeen asiakkaan järjestelmään myöhemmin.
Värit:
teksti #2e2a24 (tummanruskea)
tausta #f3ead8 (vanha paperi)
korostus #8a5a2b (nahanruskea)

2. Kävijät ja heidän tehtävänsä

Kävijä	Mitä hän haluaa tehdä
Nuori, ensimmäinen kortti (17–18 v.)	Löytää seuraavan B-kurssin ja ilmoittautua. Huoltaja täyttää omat tietonsa.
Huoltaja	Tarkistaa kurssin hinnan ja aikataulun ja täyttää huoltajan tiedot.
Maatilan nuori (15+ v.)	Löytää T-kurssin ja näkee, onko siellä tilaa.
Aikuinen motoristi	Etsii A-kurssin alkamispäivän ja ilmoittautuu kortin korotusta tai uutta korttia varten.
Muualta muuttanut, ei puhu suomea	Selvittää, saako teoriaopetusta englanniksi.

3. Sivukartta: jokaisen sivun tarkoitus

index.html
├── about.html
├── listing.html
└── contact.html
Sivu	Tarkoitus
index.html	Kertoo heti, kuka asiakas on ja mitä se tekee, ja ohjaa kurssilistaan ja yhteystietoihin.
about.html	Esittelee autokoulun: kuka, missä ja miksi juuri Ajokaista.
listing.html	Näyttää tulevat kurssit alkamispäivineen ja vapaine paikkoineen. Myöhemmin sivulle tulee suodatin (E3) ja tiedot rajapinnasta (E4).
contact.html	Näyttää osoitteen, puhelinnumeron ja sähköpostin. Myöhemmin sivulle tulee ilmoittautumislomake (E3).

4. Rautalankamallit kuvina
![Etusivu puhelimella](wireframes/index-mobiili.png)
![Kurssit puhelimella](wireframes/listing-mobiili.png)

Mobiili ensin, koska suurin osa kävijöistä tulee puhelimella.

Etusivu Tietoa meistä Kurssit Yhteystiedot ja lomake

5. Kolme oikeaa sivustoa, linkkeineen

Etelä-Pohjanmaan Auto-Opisto, Ilmajoki – https://auto-opistoilmajoki.eautokoulu.fi/
Hyvää: kaikki kurssit ovat yhdessä taulukossa (luokka, nimi, ilmoittaudu), ja ne on helppo silmäillä.
Opittavaa: sama taulukkomalli sopii listing.html-sivulle. Siitä puuttuvat kuitenkin alkamispäivät ja vapaat paikat, jotka meillä näkyvät.

CAP-Autokoulu Seinäjoki – https://cap.fi/drivingschool/seinajoki
Hyvää: toimipisteen osoite, yhteyshenkilö ja puhelinnumero löytyvät nopeasti.
Opittavaa: contact.html-sivulla yhteystiedot kannattaa näyttää heti sivun alussa.

Epic Autokoulu Seinäjoki – https://www.epicautokoulu.fi/autokoulu/epic-autokoulu-seinajoki/hinnasto/
Hyvää: sivulla kerrotaan, mitä ilmoittautumisen jälkeen tapahtuu.

Opittavaa: lomakkeen lopussa kerrotaan selvästi, että ilmoittautumispyyntö on valmis ja että paikka vahvistetaan puhelimitse.

6. Sävy ja kolme ydinviestiä

Sävy: lämmin, selkeä ja paikallinen. Puhuttelemme kävijää sinä-muodossa ja käytämme lyhyitä lauseita. Kirjoitamme tutusti mutta asiallisesti.

Ydinviestit:

Kurssi alkaa pian, koska uusia kursseja alkaa noin kerran kuussa.
Kaikki kortit samasta paikasta: auto, moottoripyörä ja traktori.
Tunnemme oppilaamme. Soitamme jokaiselle itse ja vahvistamme paikan henkilökohtaisesti.

7. Mitä tarvitsemme teiltä
Kurssien hinnat ja sisältö luokittain (B, A, T)
Tulevien kurssien alkamispäivät ja paikkamäärät
Autokoulun katuosoite, puhelinnumero ja sähköposti
Aukioloajat tai tieto siitä, milloin toimistoon voi soittaa
Logo, jos sellainen on
Valokuvia autoista, opettajista tai opetustilasta sekä lupa käyttää niitä
Lyhyt kuvaus siitä, miksi oppilaat valitsevat juuri Ajokaistan
Tieto siitä, missä muodossa IT-kumppani haluaa lomakkeen tiedot myöhemmin

8. Seuraavat vaiheet (ehdotuksia)
E1 (nyt): Neljä HTML-sivua, joissa on sama valikko ja sisältö käsin kirjoitettuna.
E2: Ulkoasu CSS:llä asiakkaan väreillä. Mobiili ensin, ja sen jälkeen leveämpi näkymä.
E3:
Kurssisuodatin listing.html-sivulle (esim. luokan mukaan).
Ilmoittautumislomake contact.html-sivulle:
Virheilmoitus näkyy kentän vieressä heti, kun kenttä on täytetty väärin.
Huoltajan kentät näkyvät vain, jos syntymäajan mukaan kävijä on alle 18-vuotias.
Lopuksi näkyy selvä viesti: "Ilmoittautumispyyntösi on valmis. Soitamme sinulle ja vahvistamme paikan."
E4: Kurssit ja yhteystiedot haetaan rajapinnasta, eikä niitä kirjoiteta käsin.
Ehdotus asiakkaalle: Kurssin kohdalla voisi näkyä "Viimeiset paikat", kun vapaita paikkoja on vähän.
AI-loki – E1

Työkalu: Claude (claude.ai). Käytin sitä apuna 4.–6.12.2026.

1. Mitä E1-taulukko tarkoittaa

Kysyin: Mitä neljän sivun taulukko (index, about, listing, contact) tarkoittaa käytännössä?
Vastaus: Se selitti, mitä kullekin sivulle tulee nyt ja mitä myöhemmin, ja antoi pienet HTML-esimerkit.
Mitä muutin: Kirjoitin sivujen sisällön Ajokaistan tiedoilla.

2. about.html-teksti

Kysyin: Riittääkö kirjoittamani about-teksti?
Mitä omassa tekstissäni oli väärin: Ajokorttiluokat olivat väärin. Kirjoitin, että traktori on B ja auto A, vaikka toimeksiannon mukaan auto on B, moottoripyörä A ja traktori T. Tekstissä oli myös kirjoitusvirheitä, ja siitä puuttui "miksi juuri he".
Mitä vastauksessa piti tarkistaa: Tekoäly keksi perustelun "soitamme jokaiselle itse". Tarkistin toimeksiannosta, että asiakas todella vahvistaa paikat puhelimitse, joten perustelu sopii.
Mitä muutin: Korjasin luokat ja kirjoitusvirheet ja lisäsin kolme kappaletta.

3. Kurssilista (listing.html)

Kysyin: Onko pelkkä ul-lista korttiluokista oikein?
Vastaus: Kurssilistaan pitää lisätä alkamispäivä ja vapaat paikat, koska toimeksiannossa niitä pyydetään.
Mitä vastauksessa oli väärin: Ensimmäisessä esimerkissä listalta puuttui id="items", joka on luennon (dia 50) mukaan pakollinen. Huomasimme sen vasta myöhemmin.
Mitä muutin: Lisäsin <ul id="items">, ja jokaisella kurssilla on nyt oma <li> ja <h2>. Päivämäärät ja paikkamäärät ovat keksittyjä.

4. plan.md

Kysyin: Pohjaa plan.md:lle kahdeksalla osiolla.
Vastaus: Tekoäly kirjoitti rungon toimeksiannon pohjalta ja haki kolme oikeaa autokoulusivustoa linkkeineen.
Mitä vastauksessa oli väärin: Se ehdotti neljää rautalankamallia (index, about, listing ja contact) ja eri tiedostonimiä kuin luennolla. Luentodiojen (dia 44 ja 52) mukaan riittää kaksi mallia, index-mobiili.png ja listing-mobiili.png.
Mitä muutin: Kohdassa 4 on nyt vain kaksi kuvaa. Kävijät ja ydinviestit olivat tekoälyn ehdotuksia, joten muokkasin ne omin sanoin.

5. Rautalankamallit ja Excalidraw

Kysyin: Miksi kuva ei näy plan.md:ssä, ja pitääkö sen olla PNG?
Vastaus: .excalidraw-tiedosto on JSON-tekstiä, joka pitää viedä PNG-kuvaksi, jotta Markdown näyttää sen.
Mitä meni pieleen: Tallensin PNG:n vanhan .excalidraw-tiedoston päälle, jolloin tiedostopääte jäi väärin. Sain sen selville, kun tiedosto aukesi VS Codessa merkkisotkuna.
Mitä muutin: Nimesin tiedostot uudelleen (git mv) muotoon listing-mobiili.png ja listing-mobiili.excalidraw ja poistin tyhjät tiedostot.

6. Validointi

Kysyin: Mitä validaattorin virheet tarkoittavat? Virheet: puuttuva doctype, lang ja title.
Vastaus: Sivuiltani puuttui koko HTML-runko, koska ne alkoivat suoraan <h1>-tagilla. Tekoäly antoi rungon, jossa header, nav ja footer ovat samat joka sivulla.
Mitä omassa koodissani oli väärin: contact.html:ssä laitoin yhteystiedot <nav>:n ja <ul>:n sisään. Listing- ja about-sivuilla title oli kopioitu väärältä sivulta, ja listing-sivulta puuttui h1.
Mitä muutin: Korjasin kaikki neljä sivua. Validaattori ei enää näytä virheitä.

Mitä opin
Tekoälyn ehdotukset pitää tarkistaa luentodioista ja toimeksiannosta, koska se ei tiennyt kurssin tarkkoja vaatimuksia, kuten id="items"-tunnistetta ja kahta rautalankamallia.
Header, nav ja footer pysyvät samoina, ja vain <main> vaihtuu.
Verkossa isot ja pienet kirjaimet tiedostonimissä ovat eri asia.
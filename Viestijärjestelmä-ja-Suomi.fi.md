# Kohan viestijärjestelmä ja Suomi.fi

Tämä sivu selittää lyhyesti, miten Kohan viestijärjestelmä toimii ja mitä
Suomi.fi Viestit on. Sivu on tarkoitettu pääkäyttäjille, jotka saavat
toistuvia kysymyksiä viestien muodostumisesta ja lähettämisestä.

## 1. Kohan viestijärjestelmä

### 1.1 Mitä viestit ovat

Koha lähettää asiakkaille (ja henkilökunnalle) automaattisia ilmoituksia
tapauksissa, kuten:

- **CHECKOUT** – lainauskuitti
- **CHECKIN** – palautuskuitti
- **PREDUEDGST** – eräpäivämuistutus ennakkoon
- **DUEDGST** – eräpäivämuistutus eräpäivänä
- **ODUE1, ODUE2** – palautuskehotukset
- **HOLD** – noutoilmoitus varauksesta
- **HOLD_REMINDER** – varauksen noutomuistutus
- **MEMBERSHIP_EXPIRY** – kirjastokortin voimassaolon päättymisilmoitus
- **ACCOUNTS_SUMMARY** – maksukuitti

Jokaisella ilmoituksella on koodi (esim. `HOLD`) ja sille määritellään
pohja (**Työkalut → Ilmoitukset ja kuitit**). Pohja voi olla erilainen
kullekin kielelle ja kullekin **viestityypille**.

### 1.2 Viestityypit (siirtotavat)

Viestityyppi kertoo, mitä reittiä viesti kulkee asiakkaalle:

| Viestityyppi | Nimi Kohassa | Kuvaus |
| --- | --- | --- |
| sähköposti | `email` | Lähetetään sähköpostitse |
| tekstiviesti | `sms` | Lähetetään tekstiviestinä |
| tuloste | `print` | Muodostetaan paperikirjeeksi tulostettavaksi kirjastossa |
| Suomi.fi | `suomifi` | Lähetetään Suomi.fi Viestien kautta (KSMessaging-lisäosa) |

### 1.3 Viestipohjat

Viestipohjat määritellään kohdassa **Työkalut → Ilmoitukset ja kuitit**.
Jokaiselle ilmoituskoodille voi olla pohja eri viestityypeille (sähköposti,
tekstiviesti, tuloste, Suomi.fi) ja eri kielille. Jos pohja puuttuu, viestiä
ei voida muodostaa kyseiselle viestityypille.

### 1.4 Viestiasetukset

**Mitkä viestityypit ovat tarjolla** kullekin ilmoituskoodille (esim. että
HOLD voidaan lähettää sähköpostilla tai tekstiviestillä) määrittyy Kohan
`message_transports`-taulusta. KSMessagingin **Määritä Suomi.fi-viestintä**
-painike lisää tähän `suomifi`-siirtotavan kierto- ja varausilmoituksille.

**Kuka saa minkäkin ilmoituksen ja millä tavalla** määritellään
**Messaging preferences** -matriisissa:

- **Asiakaslajin oletukset**: *Administration → Patron categories*
  (ylläpito → asiakasluokat), lajin muokkauksessa osio "Messaging
  preferences".
- **Yksittäinen asiakas**: patronin tietueen muokkauksessa osio "Messaging
  preferences" (henkilökunta) tai verkkokirjastossa (asiakas itse).

Matriisissa on riveinä ilmoituskoodit (Item due, Advance notice, Hold
filled, …) ja sarakkeina siirtotavat (SMS, Phone, Email, Digest;
KSMessaging lisää Suomi.fi-sarakkeen). Jokaiselle ilmoituskoodille valitaan
halutut siirtotavat. KSMessagingin **Näytä Suomi.fi-sarake** -painike
näyttää/piilottaa Suomi.fi-sarakkeen näissä matriiseissa (asetus
`SuomiFiMessaging`).

### 1.5 Viestijono ja lähettäminen

Kun tapahtuma (esim. varauksen noutovalmius) laukeaa, Koha tarkistaa
asiakkaan viestiasetukset kyseiselle ilmoituskoodille. Jokaiselle
käytössä olevalle ja valitulle viestityypille Koha luo viestin
**viestijonoon** (`messagequeue`).

Viestijonoa käsitellään ajastetuilla skripteillä:

- Kohan oma `process_message_queue.pl` lähettää sähköpostit ja tekstiviestit.
- KSMessaging-lisäosan `pate.pl` lähettää tulosteet ja Suomi.fi-viestit.

### 1.6 Milloin viestiä ei muodostu

Jos asiakkaalla ei ole valittuna yhtään viestityyppiä jollekin
ilmoituskoodille (tai valitulle viestityypille ei ole pohjaa), viestiä **ei
muodostu lainkaan**. Koha näyttää tällöin viestin "Asiakkaalle ei lähde
viestiä" (engl. "Patron is not notified"). Joissakin kimpoissa tämä teksti on
muutettu muotoon "Ilmoitus: kirje".

Historiallisesti tuloste (`print`) toimi automaattisena varajärjestelmänä:
jos asiakkaalla ei ollut sähköpostia tai tekstiviestiä valittuna, muodostui
paperikirje. Kohan yhteisö poisti tämän varajärjestelmän varausilmoituksilta
(tiketti 40960). Siksi jatkossa pelkkä "ei valintaa" ei enää tuota
paperikirjettä.

## 2. Suomi.fi Viestit

### 2.1 Mikä on Suomi.fi Viestit

Suomi.fi Viestit on Digi- ja väestötietoviraston (DVV) tarjoama viestintä-
palvelu, jonka avulla organisaatiot voivat lähettää viestejä kansalaisille
suojatusti. Viesti toimitetaan asiakkaan **Suomi.fi-viestilaatikkoon**
(sähköisesti) ja/tai **paperikirjeenä** (tulostettuna ja postitettuna).

KSMessaging-lisäosa hoitaa Kohan viestien lähettämisen Suomi.fi:n
rajapinnan kautta. Suomi.fi toimii kirjastossa **tulostekanavan korvaajana**:
paperikirjeen sijaan kirje lähetetään PDF-muodossa Suomi.fi:n kautta, joka
tulostaa ja postittaa sen, jos asiakas ei ole valinnut sähköistä toimitusta
(tai sitä ei ole saatavilla).

### 2.2 Miten Suomi.fi Viestit toimii

- Viesti tunnistetaan **asiakkaan henkilötunnuksen (hetu)** perusteella,
  kun sähköinen toimitus (Suomi.fi-viestilaatikko) on kyseessä.
- Asiakkaalla tulee olla **Suomi.fi-viestit käytössä** (aktivoitu
  osoitteessa suomi.fi/viestit), jotta sähköinen toimitus onnistuu.
- **Hetuttomille asiakkaille** (esim. yhteisöt) sähköinen toimitus ei
  onnistu, mutta paperikirje voidaan lähettää Suomi.fi:n kautta Suomi.fi:n
  hetuttoman postin lähetyskanavaa käyttäen (suoraan tulostukseen).
- Viestin sisältö näkyy Suomi.fi-viestilaatikossa otsikkona
  "Kirjaston nimi, kirjastojen viestit". Varsinainen sisältö on viestin
  **PDF-liitteessä**.
- Toimitustapa (sähköinen, paperi tai molemmat) määräytyy asiakkaan omien
  Suomi.fi-asetusten mukaan. Kirjasto ei voi pakottaa vain paperitoimitusta.

### 2.3 Mitä vaaditaan

- Sopimus DVV:n kanssa ja tunnukset Valtion integraatioalustalle (VIA).
- Paperipostisopimus postin kanssa (kirjeiden tulostus, kuoritus, jakelu).
- KSMessaging-lisäosan asennus ja määritys (README).
- Asiakkaiden henkilötunnusten olemassaolo sotusiilossa (sähköistä
  toimitusta varten).

### 2.4 Rajoitteita ja huomioita

- Suomi.fi Viesteissä ei ole viestien poistotoimintoa. Viestit säilyvät
  laatikossa; liitteet poistetaan kahden vuoden kuluttua.
- PDF-dokumentti on A4-kokoinen (SFS-2487), joten se on hankala lukea
  puhelimella. Tämä on palvelun rajoite.
- Väärä henkilötunnus voi johtaa viestin päätyminen väärälle henkilölle.
- **Laskut** (ODUECLAIM) käsitellään Kohassa eri tavalla (laskutustyökalu)
  eivätkä ne lähde Suomi.fi:n kautta normaalina viestinä. Palautuskehotukset
  (ODUE1, ODUE2) sen sijaan lähtevät Suomi.fi-kanavaa pitkin, kun Suomi.fi
  on käytössä.

## 3. Suomi.fi ja Kohan viestijärjestelmä

### 3.1 suomifi-viestityyppi

KSMessaging lisää Kohaan uuden viestityypin `suomifi`. Se toimii kuten
sähköposti: jos asiakkaalla on `suomifi` valittuna ilmoituskoodille, Koha
muodostaa viestin, jonka `pate.pl --suomifi` lähettää Suomi.fi:n
rajapinnan kautta.

### 3.2 Printin korvaaminen

Tuloste (`print`) korvataan Suomi.fi:llä: kirjastot, jotka aiemmin tulostivat
paperikirjeet kirjastossa, voivat lähettää samat viestit Suomi.fi:n kautta.
Tämä onnistuu joko:

- ottamalla `suomifi`-viestityyppi käyttöön asiakasviestiasetuksissa, tai
- ohjaamalla olemassa olevat tulosteviestit Suomi.fi:n kautta
  (`pate.pl --letters-as-suomifi-rest` / `--letters-as-suomifi-ipost`)
  muuttamatta viestien valintaa.

### 3.3 Palautuskehotukset

Palautuskehotukset (ODUE1, ODUE2) toimivat Kohassa eri tavalla kuin muut
ilmoitukset. Niissä voidaan valita tuloste (`print`), ja kun Suomi.fi on
käytössä, ne lähetetään Suomi.fi-kanavaa pitkin automaattisesti. Siksi
palautuskehotuksissa Suomi.fi-vaihtoehtoa ei tarvitse erikseen valita.

### 3.4 Muutos Kohan yhteisössä (tiketti 40960)

Kohan yhteisö poisti tulosteen (`print`) varajärjestelmän varausilmoituksilta.
Tämän seurauksena:

- Jos asiakkaalla ei ole valittuna sähköpostia, tekstiviestiä eikä Suomi.fi:tä
  noutoilmoitukselle, **viestiä ei muodostu lainkaan**.
- Koha näyttää "Asiakkaalle ei lähde viestiä".

Tämä koskee erityisesti Kyytiä, Vaskia ja muita kimppoja, joissa Suomi.fi
ei ole vielä käytössä. Ratkaisu on ottaa Suomi.fi käyttöön ja siirtyä
käyttämään sitä.

### 3.5 Suomi.fi-viestiasetus näkyviin?

Suomi.fi-viestiasetus (`SuomiFiMessaging`) säädetään lisäosan
**Asetukset**-sivulta ("Näytä Suomi.fi-sarake"). Kun asetus on päällä
(arvo 1), Suomi.fi-sarake näkyy asiakkaan viestiasetuksissa.

- Jos asetus jätetään piiloon, Suomi.fi-viestiä ei pysty valitsemaan
  asiakkaan viestiasetuksissa. Olemassa olevat Suomi.fille määritetyt
  viestit toimivat edelleen.
- Jatkossa asiakkaan tulee valita, millä kanavalla hän viestit haluaa:
  sähköposti, tekstiviesti tai Suomi.fi. Tulostetta ei voi valita.
  Siksi asetus tulisi laittaa päälle ja kimppojen siirtyä käyttämään
  Suomi.fi:tä.

## 4. Käytännön ohjeet pääkäyttäjille

### 4.1 Ota Suomi.fi-sarake näkyviin

1. Avaa **Työkalut → Lisäosat → KSMessaging → Määritä**.
2. Paina **Määritä Suomi.fi-viestintä** (lisää `suomifi`-viestityypin ja
   kopioi valinnat).
3. Paina **Näytä Suomi.fi-sarake**.

### 4.2 Tarkista viestipohjat

Tarkista, että Suomi.fi-valinnat ovat kohdallaan Messaging preferences
-matriiseissa (asiakaslajit ja patronit). Tarkista myös
**Työkalut → Ilmoitukset ja kuitit**, että Suomi.fi-pohjat on täytetty
tarvittaville kielille.

### 4.3 Asiakaskohtaiset asetukset

- Aseta oletusvalinnat asiakaslajeittain (Administration → Patron categories).
- Muistuta asiakkaita, että he voivat valita viestikanavansa
  verkkokirjastossa.
- Varmista, että asiakkaalla on henkilötunnus sotusiilossa, jos hän haluaa
  sähköisiä Suomi.fi-viestejä.

### 4.4 "Asiakkaalle ei lähde viestiä" -tilanne

Jos viestiä ei muodostu:

1. Tarkista asiakkaan viestiasetukset: onko jokin viestityyppi valittuna?
2. Tarkista, onko pohja olemassa valitulle viestityypille ja kielelle.
3. Jos Suomi.fi ei ole käytössä, harkitse sen käyttöönottoa, jotta
   paperikirjeet (mukaan lukien palautuskehotukset) voidaan lähettää
   Suomi.fi:n kautta.
4. Hetuttomille asiakkaille Suomi.fi lähettää paperikirjeen hetuttoman
   kanavan kautta; sähköposti ja tekstiviesti toimivat myös vaihtoehtoina.

## 5. Usein kysyttyä

**K: Miksi noutoilmoitus ei muodostu asiakkaalle?**
V: Asiakkaalla ei ole valittuna yhtään viestityyppiä noutoilmoitukselle,
tai valitulle viestityypille ei ole pohjaa. Tarkista viestiasetukset.

**K: Voiko tulosteen valita asiakas itse?**
V: Ei. Jatkossa asiakas valitsee sähköpostin, tekstiviestin tai Suomi.fi:n.
Tulostetta ei voi valita. Palautuskehotukset ovat poikkeus.

**K: Tarvitaanko Suomi.fi-tiliä asiakkaalta?**
V: Kyllä, sähköiseen toimitukseen. Paperikirje toimitetaan myös ilman
Suomi.fi-tiliä, jos asiakas on valinnut Suomi.fi-viestityypin (hetuton
kanava).

**K: Mitä jos asiakkaalla ei ole henkilötunnusta?**
V: Sähköinen toimitus Suomi.fi-viestilaatikkoon ei onnistu ilman
henkilötunnusta. Paperikirje voidaan kuitenkin lähettää Suomi.fi:n kautta
hetuttomallekin asiakkaalle Suomi.fi:n hetuttoman postin lähetyskanavaa
käyttäen. Sähköposti ja tekstiviesti toimivat myös vaihtoehtoina.
```
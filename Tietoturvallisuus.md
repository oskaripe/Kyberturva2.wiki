# Tietoturvan määritelmä
Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (Confidentality)
2. Eheys (Integrity)
3. Käytettävyys (Availability)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös

4. Pääsynvalvonnasta (Access control)
5. Kiistämättömyydestä (Nonrepudiation)

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta

## Eheys
Tieto ovat paikkaansa pitäviä ja littyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla jÄrjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet
tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä.

# Riskienhallinta
Tietoturvallisuuden ylläpito on osa riskien hallintaa. Siihen kuluu riskien tunnistaminen (etsiminen, assesment), niiden vaikutusten arviointi
(mitä vaikuttaa, jos vahinko tapahtuu, evaluaton) sekä miten riskeihin reagoidaan (counter measures)

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit ja potenttiaaliset riskit

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski
* Tavanomainen riski
* Sietämätön riski

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todennäkösesti realisoituu esim.

* Äärimmäisen harvoin 0 pistettä
* n. viiden vuoden sisällä 1 pistettä
* Vuoden-parin välein 2 pistettä
* Useammin 3 pistettä


![Riskienvaluointitaulukko](https://user-images.githubusercontent.com/97281153/187873344-2ba234af-4370-44bf-887d-2594c8667e5a.png)

Organisaation ylin johto määrittelee riskin rajat eli kuinka yleinen tai vaikutuksiltaansuuri riski voidaan hyväksyä.

## Riskeihin varautuminen

Riskeihin voi (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski, otataan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen
* Pienennetään riskiä, tehdään varatoimenpiteitä, ettei vahinkoa sattuisi -> varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

# RASEKO:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä vasta 3 vuoden välein kilpailutettava operaattori.

![RasekonTietojärjestelmät](https://user-images.githubusercontent.com/97281153/187894930-94b77ab7-fde4-47ea-8939-2a8d6e80d6d1.png)

## Riskikartoitus
Tehtävänäsi on lähteä ryhmäsi kanssa miettimään riskejä:
* "Mikä tapahtuma voisi vaarantaa tietoturvallisuuden."
* "Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?"

Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tpahtumien (incident väliset yhteydet saadaan näkyviin.
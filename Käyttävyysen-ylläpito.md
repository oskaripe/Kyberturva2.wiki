# Käytettävyyden ylläpito

# Varmuuskopiot
Varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää

* Täysvarmistus (full backup): kaikki teidot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä
varmistetuiksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi

Palauttaminen:

**Differentiaalivarmistusstrategiassa** palautetaan ensin täys varmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentiaalivarmistusten
ottamiseen tarvittava aika kasvaaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa 

**Inkrementaalivarmistuksessa** palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä, kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levy alijärjestelmä -> **RAID** (Redundant Array of Inexpensive Disks), esim peilaus (mirroring) tai kahdennus (duplexing)
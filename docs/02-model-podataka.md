
# Model podataka

## Čemu baza služi

Poslovno pitanje: Koji proizvodi su menjali cenu, kada i za koliko, i koliki je promet tih proizvoda pre i posle promene?

Izveštaj treba da odgovori na sledeća pitanja:

- Kod kojih proizvoda je evidentirana promena jedinične cene i kada?
- Kolika je apsolutna i procentualna promena cene?
- Koliki su prodata količina i promet pre i posle promene cene?

## Entiteti

| Entitet | Jedan red je | Ključ | Izvor |
|---|---|---|---|
| Porudžbina | Jedna porudžbina | broj | JSON porudžbine |
| Stavka porudžbine | Jedan proizvod u okviru porudžbine | broj + sifra | JSON porudžbine, niz stavke |
| Proizvod | Jedan proizvod iz kataloga | id, nakon razrešavanja ponovljenih identifikatora | proizvodi.csv |

## Tabele po slojevima

| Sloj | Tabela | Jedan red je | Ključ | Nastaje iz |
|---|---|---|---|---|
| raw | porudzbine | Izvorna porudžbina sa stavkama | broj | JSON porudžbine |
| raw | proizvodi | Izvorni zapis proizvoda | id (nije jedinstven) | proizvodi.csv |
| raw | reklamacije | Verzija reklamacije | id (nije jedinstven) | JSONL reklamacije |
| raw | dostave | Izvorni zapis dostave | delivery_id (nije jedinstven) | CSV dostave |
| refined | porudzbine | Standardizovana porudžbina | broj | raw.porudzbine |
| refined | stavke_porudzbina | Standardizovana stavka porudžbine | broj + proizvod_id | raw.porudzbine |
| refined | proizvodi | Standardizovani proizvod | proizvod_id | raw.proizvodi |
| modeled | prodaja_proizvoda_po_danu | Prodaja proizvoda po danu i jediničnoj ceni | proizvod_id + datum + cena | refined.stavke_porudzbina, refined.porudzbine, refined.proizvodi |
| modeled | promene_cena | Evidentirana promena cene proizvoda | proizvod_id + datum_promene | modeled.prodaja_proizvoda_po_danu |

U sloju `raw` čuvaju se izvorni zapisi i informacije o izvornom fajlu.

U sloju `refined` standardizuju se tipovi podataka, nazivi polja, identifikatori i kategorije. Stavke porudžbina izdvajaju se u zasebnu tabelu.

U sloju `modeled` analiziraju se cene, prodate količine i promet isporučenih porudžbina.

Datum promene cene predstavlja prvi datum kada je nova cena evidentirana u prodaji. Ukoliko se istog dana pojavi više cena za isti proizvod, potrebno je dodatno razjasniti način evidentiranja promene.

<!-- TO DO: Usaglasiti definiciju prometa, period poređenja pre i posle promene cene i tretman promenjenih veličina pakovanja. -->

## Veze

| Tabela | Povezana tabela | Ključ povezivanja | Kardinalnost |
|---|---|---|---|
| refined.porudzbine | refined.stavke_porudzbina | broj | 1:N |
| refined.proizvodi | refined.stavke_porudzbina | proizvod_id | 1:N |

```mermaid
flowchart TD
    A[raw.porudzbine] --> B[refined.porudzbine]
    A --> C[refined.stavke_porudzbina]
    D[raw.proizvodi] --> E[refined.proizvodi]
    B --> F[modeled.prodaja_proizvoda_po_danu]
    C --> F
    E --> F
    F --> G[modeled.promene_cena]
```

Stavke porudžbina povezujemo sa katalogom preko standardizovanog identifikatora proizvoda. Stavke za koje ne postoji odgovarajući proizvod u katalogu zadržavamo u analizi.

Reklamacije i dostave čuvaju se u sloju `raw`, ali se ne koriste za trenutno poslovno pitanje Tima 6.

## Lični podaci

Porudžbine sadrže sledeće lične podatke:

- ime
- tel / telefon
- email
- adresa

Reklamacije mogu sadržati lične podatke u poljima `prijavio` i `tekst`.

Ovi podaci ostaju u izvornim fajlovima i sloju `raw`. Ne prenose se u analitičke tabele slojeva `refined` i `modeled`.

Pristup ličnim podacima u produkcionom okruženju potrebno je ograničiti na ovlašćenu korisničku podršku, u skladu sa zahtevom klijenta.

Kupci bez identifikatora tretiraju se kao gosti. Njihov identitet ne utvrđuje se preko imena, telefona, mejla ili adrese.

## Odluke

### Odluka 1: Porudžbine i stavke čuvamo u odvojenim tabelama

- **Datum i status:** 29.12.2026, predlog za odobrenje tima.
- **Kontekst:** Jedna porudžbina može sadržati više stavki.
- **Odluka:** U sloju refined formiramo zasebnu tabelu porudžbina i zasebnu tabelu stavki.
- **Druga mogućnost:** Čuvanje porudžbina i stavki u jednoj tabeli.
- **Posledice:** Smanjujemo rizik od višestrukog sabiranja ukupnog iznosa porudžbine, ali je za pojedine analize potrebno povezivanje tabela.

### Odluka 2: Zadržavamo stavke čiji proizvodi nedostaju u katalogu

- **Datum i status:** 29.12.2026, predlog za odobrenje tima.
- **Kontekst:** Pojedini proizvodi povučeni su iz prodaje i uklonjeni iz kataloga.
- **Odluka:** Stavke povezujemo sa katalogom pomoću LEFT JOIN.
- **Druga mogućnost:** Korišćenje INNER JOIN.
- **Posledice:** Zadržavamo istorijske podatke o prodaji, ali za pojedine proizvode nemamo podatke iz kataloga.

### Odluka 3: Katalog u sloju refined sadrži jedan red po proizvodu

- **Datum i status:** 29.12.2026, predlog za odobrenje tima.
- **Kontekst:** Pojedini identifikatori proizvoda pojavljuju se više puta zbog promene veličine pakovanja.
- **Odluka:** Razrešavamo ponovljene identifikatore prema informacijama dobijenim od klijenta. U slučajevima kada nije moguće pouzdano uporediti veličine pakovanja, ne biramo proizvoljnu vrednost.
- **Druga mogućnost:** Zadržavanje svih zapisa kataloga u tabeli refined.proizvodi.
- **Posledice:** Sprečavamo višestruko povezivanje iste stavke sa katalogom, ali trenutna veličina pakovanja ne predstavlja nužno istorijsku veličinu.

### Odluka 4: Cene analiziramo na osnovu isporučenih porudžbina

- **Datum i status:** 29.12.2026, predlog za odobrenje tima.
- **Kontekst:** Katalog ne sadrži istoriju cena, a otkazane porudžbine ne predstavljaju ostvarenu prodaju.
- **Odluka:** Cene preuzimamo iz stavki isporučenih porudžbina, a za vremensku analizu koristimo datum kreiranja porudžbine.
- **Druga mogućnost:** Analiza svih porudžbina bez obzira na status.
- **Posledice:** Analiziramo cene evidentirane u prodaji, ali nemamo podatke o cenama u periodima bez prodaje.

### Odluka 5: Ponovno učitavanje ne sme da udvostruči podatke

- **Datum i status:** 29.12.2026, predlog za odobrenje tima.
- **Kontekst:** Isti dnevni fajl može biti učitan više puta.
- **Odluka:** Pri ponovnom učitavanju zamenjujemo podatke odgovarajućeg dana. Katalog tretiramo kao snimak stanja.
- **Druga mogućnost:** Dodavanje svih zapisa pri svakom pokretanju.
- **Posledice:** Sprečavamo dodatno dupliranje podataka, ali moramo evidentirati datum i naziv izvornog fajla.

### Odluka 6: Novčane vrednosti čuvamo kao DECIMAL

- **Datum i status:** 29.12.2026, predlog za odobrenje tima.
- **Kontekst:** Analiza cena i prometa zahteva precizne monetarne obračune.
- **Odluka:** Za jediničnu cenu, popust i ukupan iznos koristimo DECIMAL(18,2), uz odgovarajuću preciznost za izvedene vrednosti.
- **Druga mogućnost:** Korišćenje FLOAT ili DOUBLE tipova.
- **Posledice:** Izbegavamo greške karakteristične za binarni zapis decimalnih brojeva, uz definisanje pravila zaokruživanja.

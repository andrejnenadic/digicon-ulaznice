Digicon Ulaznice
================

Sistem za upravljanje ulaznicama i evidenciju prisustva na **DigiCon 2027** konferenciji.

Definicija problema
-------------------

Potrebno je svakom *delegatu* poslati jedinstven QR kod putem e-maila prilikom kupovine ulaznice. QR kod predstavlja njegovu kompletnu ulaznicu i može biti upotrebljen od strane članova organizacije kako bi se u bazi podataka evidentiralo prisustvo delegata na samom događaju, uključujući vreme dolaska.

> **Delegat** je osoba koja je kupila ulaznicu putem našeg sajta.

Cilj projekta
-------------

Cilj je da sistem omogući jednostavno iskustvo za delegate, ali i efikasan način za članove organizacije da kontrolišu ulazak na događaj i vode evidenciju prisustva.

QR kod služi kao jedinstveni identifikator ulaznice, čime se izbegava potreba za fizičkim ulaznicama i ručnom proverom podataka.

Glavne funkcionalnosti
----------------------

### 1. Izdavanje ulaznica

-	Svakom delegatu se nakon uspešne kupovine izdaje jedinstvena digitalna ulaznica.
-	Svaka ulaznica poseduje jedinstveni QR kod.
-	Ulaznica se automatski šalje delegatu putem e-maila.
-	QR kod predstavlja identitet konkretne ulaznice i koristi se prilikom provere na događaju.

### 2. Validacija ulaznica

-	Članovi organizacije mogu da skeniraju QR kod delegata prilikom dolaska na događaj.
-	Sistem proverava validnost skenirane ulaznice.
-	Nakon uspešne provere, beleži se prisustvo delegata.
-	Sprečava se višestruko korišćenje iste ulaznice.

### 3. Tipovi ulaznica

Sistem podržava dve kategorije ulaznica:

-	**Obična ulaznica (Regular):** Standardna ulaznica koja omogućava delegatu pristup događaju.
-	**VIP ulaznica:** Ulaznica koja delegatu omogućava VIP status i pripadajuće pogodnosti.

Prilikom skeniranja QR koda, pored informacija o validnosti ulaznice, sistem treba jasno da prikaže i njen tip.

Na ovaj način članovi organizacije mogu odmah da prepoznaju da li delegat poseduje običnu ili VIP ulaznicu i da u skladu sa tim postupe prilikom registracije i ulaska na događaj.

Tip ulaznice mora biti jasno vidljiv kako bi se izbegle greške prilikom kontrole pristupa.

### 4. Evidencija prisustva

-	Za svakog delegata vodi se evidencija o prisustvu.
-	Beleži se vreme uspešne registracije dolaska.
-	Organizacija ima pregled delegata koji su se pojavili na događaju.
-	Omogućena je provera ukupnog broja registrovanih i prisutnih delegata.

### 5. Administracija

Organizacija treba da ima mogućnost upravljanja i pregleda relevantnih informacija o ulaznicama i delegatima.

To uključuje:

-	Pregled izdatih ulaznica.
-	Pregled informacija o delegatima.
-	Pregled statusa ulaznica.
-	Pregled evidencije prisustva.
-	Kontrolu i nadzor procesa registracije na događaju.

Tok korišćenja
--------------

Osnovni tok korišćenja sistema sastoji se iz nekoliko koraka:

1.	**Kupovina:** Delegat kupuje ulaznicu putem sajta.
2.	**Izdavanje:** Nakon uspešne kupovine, sistem kreira jedinstvenu digitalnu ulaznicu.
3.	**Dostava:** Delegat dobija ulaznicu sa QR kodom putem e-maila.
4.	**Dolazak:** Delegat dolazi na događaj i pokazuje svoj QR kod članu organizacije.
5.	**Skeniranje:** Član organizacije skenira QR kod i proverava validnost ulaznice.
6.	**Registracija:** Sistem evidentira prisustvo delegata i vreme dolaska.

Osnovni principi
----------------

-	**Jedinstvenost:** Svaka ulaznica mora imati jedinstven identitet.
-	**Pouzdanost:** Sistem mora pouzdano da proverava validnost ulaznica.
-	**Bezbednost:** Neovlašćeno korišćenje i zloupotreba ulaznica treba da budu sprečeni.
-	**Preglednost:** Organizacija treba da ima jasan uvid u izdate ulaznice i evidenciju prisustva.

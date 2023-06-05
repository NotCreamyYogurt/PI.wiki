# 2. Specifikacija dizajna programskog proizvoda FreeEye

## 2.1. Opis slučajeva korištenja
### 2.1.1 Dijagram slučaja korištenja - dodavanje korisnika
![Screenshot_39](https://user-images.githubusercontent.com/126589720/233169443-3b172899-991b-4c43-b8df-aa7496f57251.png)

U ovom dijagramu možemo vidjeti proces koji je potreban za dodavanje novih korisnika u FreeEye. Dakle prvo i osnovno imamo novu stavku i vrstu korisnika pod imenom developer. Naime ovo nije stalni korisnik nego se koristi samo kod incijalizacije sustava. Developer stvara korisničke račune za vrstu korisnika menadžer koji imaju administracijska prava, te oni dodaju djelatnike po potrebi. Kod prijave u sustav korinički podatci se verificiraju preko baze podataka koja sadrži podatke korisničkih imena i šifra. Nakon toga menadžer ima potpun pristup FreeEye sustavu i može krenuti dodavati djelatnike u sustav. Svaka instanca dodavanja djelatnika se sprema na bazu podataka korisniciDB kako bi se vodila evidencija o svima koji imaju pristup. Naravno nakon što menadžer doda djelatnika u sustav, on može krenuti ga koristiti. Postoji i druga varijanta gdje djelatnik može registrirati račun (u slučaju da nije bio dodan od strane menadžera). Registracija se šalje u obliku zahtjeva koji menadžer može odobriti ili odbiti. Valja napomenuti da menadžer ne mora obraditi zahtjev kako bi dodao korisnika u sustav.

### 2.1.2 Dijagram slučaja korištenja - slanje i obrada zahtjeva
![Screenshot_40](https://user-images.githubusercontent.com/126589720/233169705-bed1b931-ad5b-4d5f-86fe-004eebe9b344.png)

Ovaj dijagram slučaja korištenja se odnosi na generalno korištenje FreeEye sustava te ne ulazi u specifične slučajeve. Dakle korisnik se prijavljuje u sustav pri čemu se podatci validiraju iz baze podataka korisniciDB. Nakon validacije ovisno o vrsti računa (djelatnik ili menadžer) svi imaju neke osnovne funkcijonalnosti. Imaju mogućnost pregleda povijesti zahtjeva i pregled trenutačnih slobodnih dana. Imaju mogućnost slati zahtjeve za godišnji odmor, slobodne dane, službeni put, sručno usavršavanje ili pak bolovanje. Prije slanja se uneseni podatci validiraju u slučaju su podatci u zahtjevu nemogući (nemogući datum, iskorištavanje više slobodnih dana no što je dostupno i sl.). Nakon toga se zhatjevi pohranjuju u bazu podataka zahtjeviDB gjde čekaju na odobravanje. Menadžerov posao je obraditi zaprimljene zahtjeve, evaluriati ih i na kraju poslati ih kako bi HR odjel zapisao podatke.


## 2.2 Specifikacija slučaja korištenja - Dodavanje korisnika

### 2.2.1. Detaljna specifikacija - Dodavanje korisnika

| Naziv                                    | Opis                                                                                                                                                                                                                  |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Naziv                                    | Dodavanje djelatnika u FreeEye.                                                                                                                                                                                       |
| Kratki opis                              | Mogućnost dodavanja i registriranja djelatnika u FreeEye kako bi se mogli prijaviti i  koristiti osnovnim funkcijonalnostima sustava.                                                                                 |
| Sudionici                                | Menadžer.                                                                                                                                                                                       |
| Okidači                                  | Menadžer dodaje djelatnika u sustav ili djeatnik registrira račun.                                                                                                                                                    |
| Preduvjet                                | Menadžer mora biti prijavljen u sustav, djelatnik je važeći djelatnik.                                                                                                                                                |
| Stanje sustava nakon uspješnog izvršenja | Svi potrebni podatci su poranjeni u bazu podataka, djelatnik se može prijaviti u sustav i krenuti ga koristiti.                                                                                                       |
| Iznimke                                  | Unos nepostojućeg djelatnika. Unos više istih djelatnika. Nevažeći podatci djelatnika.                                                                                                                                |
| Stanje sustava nakon pojave iznimke      | Izbacvanje poruke greške kod unosa i podatci se ne prosljeđuju i pohranjuju u bazu podataka.                                                                                                                          |
| Standardni proces                        | 1. Menadžer se prijavljuje u sustav <br /> 2. Dodavanje novog djelatnika <br /> 3. Validiranje podataka <br /> 4. Zapisivanje podataka u sustav <br /> 5. Djelatnik pristupa sustavu                                                                  |
| Alternativni procesi                     | 1. Slanje zahtjeva za registraciju računa <br /> 2. Evaluacija zahtjeva <br /> 3. Kreiranje računa na temelju zahtjeva <br /> 4. Pohranjivanje podataka u sustav <br /> 5. Djelatnik pristupa sustavu |

## 2.2.2. Skice ekrana - Dodavanje korisnika
![226208123-48afe7d9-fab9-45b9-83c6-372ef8ca89e6 (1)](https://user-images.githubusercontent.com/126589720/232247617-3e04ea65-b0e3-48fd-8336-bf9c3e4f5f7e.png)

Skica pokazuje prvi ekran koji korisnik vidi kada upali FreeEye, onda ima mogućnost prijave u sustav ili ako nema račun da pošalje zahtjev za kreaciju.
<br />

![226208183-7c5f2ac5-cd8e-417f-a9c6-8dee1a660221 (1)](https://user-images.githubusercontent.com/126589720/232247651-067a6f9f-6e5d-4b08-b021-1cf1d2a6d673.png)

Skica pokazuje ekran za kreiranje zahtjeva računa.
<br />

![Screenshot_41](https://user-images.githubusercontent.com/126589720/232248329-3bd4d584-74ca-4653-9e17-64a0de3ae52d.png)

Skica pokazuje glavni dio sučelja FreeEye-a. Od ovog mjesta korinik može koristiti osnovne funkcijonalnsoti sustava, također valja napomenuti da je ovo skica homepage-a za menadžere, djelatnici nemaaju mogućnost dodavanja novih korisnika i evidentiranje poslanih zahtjeva.
<br />

![Screenshot_42](https://user-images.githubusercontent.com/126589720/232248350-36db4eef-5ac9-43b6-b650-6457b483e07d.png)

Skica pokazuje funkcijonalnost dodavanje novih korisnika u sustav. Samo menadžer ima mogućnost ovakvoga unosa korisnika.
<br />

![226208414-ecb7db29-ba5d-430f-a87a-156b6475b8b5 (12)](https://user-images.githubusercontent.com/126589720/232248337-16bf9be5-a68f-4148-8450-d566bde6895f.png)

Skica pokazuje lsitu zaprimljenih zahtjeva za kreiranje računa sa podatcima koje su korisnici unesli tokom slanja zahtjeva. Daje mogućnost menadžerima da sa jednim klikom odbiju ili prihvate zahtjev.
<br />

### 2.2.3. Dijagram slijeda - Dodavanje korisnika

Iz ovog dijagrama možemo vidjeti osnovne korake i procese koji se izvršavaju kako bi se dodao novi korisnik. Dakle sve kreće sa prijavom menadžera u sustav, uneseni podatci se validiraju pomoću sustava Validator koji pomoći korisniciDB verificira podatke. Nakon validacije korisnik ulazi u FreeEye i bira opciju dodavanja korisnika pri čemu se funkcijonalnost učitava na ekran. Nakon učitavanja korisnik ispunjava formu s potrebnim korisničkim informacijama, te dodaje korisnika u sustav. No prije što se korisnik doda u sustav, pomoću baze podataka korisnikDB se provjerava ima li taj korisnik korisnički račun. U slučaju da ima, informacije za prijavu se pohranjuju u korisniciDB, a u slučaju da korisnik već ima račun forma se poništava. Također postoji i druga varijanta dodavanja korisnika, a to jest preko odobrenja zahtjeva za registraciju. U ovom slučaju menadžer otvara listu zahtjeva i bira hoće li ih odobriti ili ne, u slučaju da ih odobri procedura za pohranu je ista kao i prije, a u slučaju da odbije zahtjev se poništava.
<br />

![Screenshot_45](https://user-images.githubusercontent.com/126589720/233169951-a8826734-77a4-4a4d-8391-54f89aed6be2.png)

### 2.2.4. Dijagram aktivnosti - Dodavanje korisnika

U ovom dijagramu možemo uočiti interakcije između menadžera i sustava, te aktivnosti i akcije koje oni rade kako bi se postigao krajnji rezultat. Svaka staza sadrži aktivnosti i akcije koje su najmenjene ili za menadžera ili za sustav. Dakle prijava i navigaciju kroz sustav obavlja korisnik, te isto ispunjavanje formi i odobravanje zahtjeva. Sustav ima zadaću validirati zapirmljene podatke te ih upisati u sustav ili odbiti u slučaju da korisnik već postoji.
<br />
![Screenshot_5](https://user-images.githubusercontent.com/126589720/232258057-e98f6a1f-30d5-4ab8-a77f-0971ab0947ff.png)

### 2.2.5. Dijagram klasa - Dodvanje korisnik
Iz dijagrama klasa možemo uočiti interakcije i ovisnosti klasa potrebnih za realizaciju ovog projekta. Menadžer ne može  postojati bez Osobe u kojoj su pohranjeni svi osnovni podatci za sve djelatnike (koji imaju i nemaju korisnički račun). Zajedno imaju mogućnost dodavanja korisnika koji se potom upisuje u korisniciDB sa osnovnim informacijama potrebnim za prijavu u sustav. No prije dodavanja podatci moraju proći kroz validaciju.

![Screenshot_41](https://user-images.githubusercontent.com/126589720/233170160-37682b29-c254-4098-8e45-4002c7b560b5.png)

## 2.3 Specifikacija slučaja korištenja - Slanje i obrada zahtjeva

### 2.3.1. Detaljna specifikacija - Slanje i obrada zahtjeva

| Naziv                                    | Opis                                                                                                                                                                                                                                                                                                                       |
|------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Naziv                                    | Slanje i obrada zahtjeva                                                                                                                                                                                                                                                                                                   |
| Kratki opis                              | Omogućuje slanje zahtjeva sa strane korisnika i obrađivanje zahtjeva od strane administratora (menadžera). Postoji više vrsta tipova zahtjeva koji se mogu poslati no svi rade na sličnom principu.                                                                                                                        |
| Sudionici                                | Menadžer, djelatnik.                                                                                                                                                                                                                                                                                                       |
| Okidači                                  | Djelatnik šalje zahtjev za godišnji odmor, slobodne dane i sl., menadžer evidentira zahtjeve.                                                                                                                                                                                                                              |
| Preduvjet                                | Menadžer i djelatnik moraju biti prijavljeni u sustav, zahtjevi moraju biti konkretno ispunjeni.                                                                                                                                                                                                                           |
| Stanje sustava nakon uspješnog izvršenja | Djelatnika se obavještava o stanju zahtjeva, obrađeni zahtjev se šalje u obliku izvještaja HR odjelu.                                                                                                                                                                                                                      |
| Iznimke                                  | Nevažeči podatci pri ispunjavanju forme zahtjeva. <br />                                                                                                                                                                                                                                                                   |
| Stanje sustava nakon pojave iznimke      | Izbacvanje poruke greške kod unosa i podatci se na šalju za obradu.                                                                                                                                                                                                                                                        |
| Standardni proces                        | 1. Menadžer i djelatnik se prijavljuju u sustav. <br /> 2. Preko izbornika bira se opcija podnošenja zahtjeva <br /> 3. Ispunjava se forma zahtjeva <br /> 4. Šalje se forma zahtjeva <br /> 5. Menadžer evidentira zahtjeve <br /> 6. Menadžer šalje izvještaj HR-u <br /> 6. Djelatnik dobiva obavjest o stanju zahtjeva |
| Alternativni procesi                     | Korisnik unosi nemoguće podatke u formu. Menadžer odustaje od slanja izvještaja.                                                                                                                                                                                                                                           |

### 2.3.2. Skice ekrana - Slanje i obrada zahtjeva

![226208123-48afe7d9-fab9-45b9-83c6-372ef8ca89e6 (1)](https://user-images.githubusercontent.com/126589720/232260762-2b075ad2-265d-4372-918c-99485c7acfbe.png)

Skica prikazuje ekran za prijavu u sustav, ovisno o unesenim kornisničkim podatcima može se raditi o korisničkom računu ili administracijskom.
Također postoji mogućnost registracije računa u slučaju da je to potrebno.
<br />

![226208183-7c5f2ac5-cd8e-417f-a9c6-8dee1a660221 (1)](https://user-images.githubusercontent.com/126589720/232260874-1f1fb205-27e1-4637-9fd4-199b05c626fa.png)

Ova skica pokazuje formu za registraciju računa. Potrebno je ispuniti tražene podatke koji će se slati menadžeru na obradu.
<br />

![226208201-cf3ce156-0803-4840-8752-9d0eb029ebb6 (1)](https://user-images.githubusercontent.com/126589720/232260878-7b2a1563-d735-40bd-96d7-3c028b42cca9.png)

Ovo je prikaz korisničkog načina rada (djelatnik) sa osnovim funkcijonalnostima koje on može koristiti.
<br />

![226208278-a344a048-afc0-468e-b451-bf785aea78d7 (1)](https://user-images.githubusercontent.com/126589720/232260911-ed2b4c71-50d8-45bb-ab24-d306ed95817f.png)

Skica pokazuje ekran odabira vrstu zahtjeva.
<br />

![226208304-d5779229-7e83-4c06-8f69-536795a7c0c0 (1)](https://user-images.githubusercontent.com/126589720/232260944-1c904aef-975b-4f70-af19-153ca501300e.png)

Skica pokazuje formu za odabrani zahtjev koju je potrebno ispuniti. Podatci se šalju menadžeru na uvid.
<br />

![226208337-ac3a33bb-76ae-451a-92b3-ad334173ea2d (1)](https://user-images.githubusercontent.com/126589720/232260951-19b9ef68-f256-4b76-88e5-75173896cdd1.png)

Pokazuje skicu prekidanje aktivnog zahtjeva.
<br />

![Screenshot_3](https://user-images.githubusercontent.com/126589720/232260963-5a268575-f0f3-4faa-be69-fae8ba80f830.png)

Pokazuje skicu homepage-a u adiminstracijskom načinu rada.
<br />

![226208414-ecb7db29-ba5d-430f-a87a-156b6475b8b5 (1)](https://user-images.githubusercontent.com/126589720/232260979-7ffbb602-e9c3-42c7-bb24-bbdde0e3423c.png)

Pokazuje skicu ekrana za odobracanje ili odbijanje zahtjeva.
<br />

![226208457-e0d11cc2-dc7d-447f-8966-e9608cd9b0bb (1)](https://user-images.githubusercontent.com/126589720/232260991-d8526b4b-7449-473f-afe1-ed39ae78cea7.png)

Pokazuje skicu ekrana za kreiranje izvještaja
<br />


### 2.3.3. Dijagram slijeda - Slanje i obrada zahtjeva

Dijagram pokazuje detaljne osnovne korake za slanje i obradu zahtjeva. Korisnik se prijavljuje u sustav i bira opciju za slanje zahtjeva, nakon toga bira vrstu zahtjeva i ispunjava formu. Nakon ispune vrši se validacija ispravnosti unesenih podataka. Kada se podatci validiraju sašlje se u bazu podataka na pohranu. Nakon toga, menadžer prolazi korz isti proces prijave. Nakon toga bira opciju za obradu zahtjeva. Sustav u ovom trenuktu učitava opciju i povlači zahtjeve iz baze podataka. Nakon toga menadžer evidentira podatke i kreira zahtjev koji se potom šalje HR odjelu. 
<br />

![sad](https://user-images.githubusercontent.com/126589720/233177079-7a270f49-e8d8-452d-80b9-0d185656bb85.png)

### 2.3.4. Dijagram aktivnosti - Slanje i obrada zahtjeva

Dijagram pokazuje aktivnosti koje djelatnik, menadžer i sutav moraju obaviti kako bi uspješno izvršili slanje, pohranu i evaluaciju zahtjeva.
<br />

![Screenshot_40](https://user-images.githubusercontent.com/126589720/232312531-9a0dc593-620a-47f4-a3ef-7e21cadbcd1b.png)

### 2.3.5. Dijagram klasa - Slanje i obrada zahtjeva

Dijagram pokazuje ovisnosti i interakcije potrebne za obradu i slanje zahtjeva. Bez Osoba djelatnik i menadžer nebi mogli postojati, u Osoba se pohranjuju osnovni podatci svih djelatnika dok u djelatnik i menadžer se pohranjuju osnovi podatci koji su potrebni za firmu i prijavu. Menadžer je potreban za kreiranje izvještaja, a djelatnik za kreiranje zahtjeva. Nakon validacije podatka zahtjevi se pohranjuju u bazu podataka. Kod kreiranja izvještaja zahtjevi se povlače s baze podataka.
<br />

![fgdf](https://user-images.githubusercontent.com/126589720/233177210-17e4a24a-7c1c-432b-a140-5ad33d390366.png)

## 2.4. Kompletan dijagram klasa

![fdgdg](https://user-images.githubusercontent.com/126589720/233177272-0c4025b4-4c3c-4282-ba2c-f7edb720557c.png)

## 2.5. Kompletan model podataka (ERA dijagram)

ERA model pokauje 7 elemenata koji su minimalno potrebni za uspješno izvršavanje najbitnijih funkcionalnosti. Osoba se dijeli na menadžere i djelatnike. Podatci za prijavu se pohranjuju u korisniciDB kako bi se podatci kod prijave lakše validirali. Djelatnik i Menadžer sadrže osnovne i najbitinije podatke koji ih povezuju sa korisniciDB. Korisnici se vežu na zahtjeve kako bi ih mogli kreirati. povijestDB se nadovezuje na zahtjeviDB kako bi mogli pregledati prošlost zahtjeva. I na kraju Menadžer i zahtjevDB su potrebni za kreiranje izvještaja.
<br />

![Screenshot_46](https://user-images.githubusercontent.com/126589720/233175414-9ff7755e-cd26-4240-ae87-1519a8bcacdc.png)


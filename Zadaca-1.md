# 1. Uvod


## 1.1 Svrha

Ovaj software je primarno namijenjen za djelatnike kadrovske službe IT sektora. Poduzeće koje je izdalo ovaj zahtjev je srednje veliko poduzeće od 250 djelatnika. Svi djelatnici bi trebali biti u mogućnosti se koristiti ovim software-om. Također, valja napomenuti da bi ovaj dokument primarno bio za izdavatelja zahtjeva za sustav jer će on najbolje procijeniti hoće li ovaj sustav odgovarati onome što si je i zamislio. 


## 1.2 Opseg

Sustav je dizajniran za evidenciju prisustva i odsustva djelatnika firme, također omogućuje djelatnicima slanje zahtjev za slobodne dane, bolovanja, godišnje odmore, službene puteve i stručno usavršavanje. Sustav se temelji na administracijskoj domeni tj. na nadziranju i evaluaciji podataka koji korisnici šalju na pregled. Točnije rečeno, može li djelatnik iskoristiti onoliko slobodnih dana koliko je zatražio(dodavanje prekovremenih sati slobodnim danima iznosi broj mogućih slobodnih dana, bolovanje i poslovni putevi će kasnije biti obračunati). Software će se momentalno zvati FreeEye, u smislu Free su slobodni dani a Eye pregledavanje i evidencija slobodnih dana. Za sada će biti FreeEye v1.0, premda za sada nemamo konkretan program, uskoro ćemo krenuti s prvom iteracijom software-a. Ovo će biti novi software u smislu da se radi od početka, naravno postoje drugi software tog tipa ali ne mora biti da oni nužno služe našim kupcima. Dakle po zahtjevu naših klijenata krećemo raditi software od samog početka s ciljem ispunjavanja i ostvarivanja nužnih i potrebnih funkcija koje je klijent naveo. Kako što je gore već navedeno, software ima primarnu svrhu za administraciju i evidenciju dolazaka i odsustva djelatnika kadrovske službe. Neke osnovne funkcije koje bi software trebao imati je mogućnosti upisivanja prekovremenih sati koji se pretvaraju u slobodne dane, zahtjev na iskorištavanje slobodnih dana, evidencija poklapanja zatraženih dana i slobodnih dana, mogućnost odobravanja ili odbijanja zahtjeva i slično. Administracijske mogućnosti će primarno imati samo menadžeri i voditelji tima kako ne bi došlo do zlouporabe sustava. Također svi zahtjevi će trenutačno biti ručno pregledani od strane menadžera u slučaju da dođe do pogreške kod slanja zahtjeva, no kasnije u drugom krugu testiranja imamo cilj dodati QoL (Quality of Life) promjene kao što su npr. kod slanja zahtjeva ako korisnik pošalje nevažeće podatke (npr. zatraži 10 slobodnih dana, a ima samo još 5 na raspolaganju) automatski se zahtjev odbija i obavještava korisnika. Također kod slanja zahtjeva će se kasnije moći odabrati točan razlog, bio to godišnji odmor, bilo to bolovanje (bolovanje se mora prihvatiti i ono je jedini zahtjev koji prihvaća Third-party tj. liječnik) ili bio to neki poslovni put. Imamo cilj napraviti sustav koji će zadovoljiti sve potrebe klijenta i uz to napraviti da je sustav inovativan, jednostavan za koristiti i pouzdan.


## 1.3 Definicije, akronimi i skraćenice


|Akronim/Skraćenica|Definicija|
|:-|:-|
|QoL (Quality of Life) | Obično male promjene koje znatno poboljšavaju korisničko iskustvo u smislu informatike. Često se koristi ovaj akronim jer točnim prijevodom opisuje kvalitetu i poboljšanje života, što možemo povezati sa informatikom. Pretežito se govori o smislu funkojonalih djelova programa ili softvera npr. automatsko ispunjavanje podataka kod prijavljivanja, automatko ispavljanje tipfelera i slično.|
|Software | Software ili softver je skup podataka i računarskih instrukcija koje računaru govore kako treba da radi. U računarstvu i softverskom inženjerstvu, računarski softver je sva informacija koju obrađuju računarski sistemi, programi i podaci. Računarski softver uključuje računarske programe, biblioteke i srodne neizvršive podatke, poput digitalnih medija. Računarski hardver i softver usko su povezani, i nije ih moguće koristiti samostalno.|
|Template | U informatici se pretežito odnosi na početno stanje ili prijedlog izgleda dokumenta ili nekog grafičkog sučelja.|
|Standalone | U informatici se veže sa pojmom software ili program u smislu da taj sustav nije ovisan o drugome sustavu. Točnije sustav radi sam bez pomoči drugih.|
|Cloud | U informatici se odnosi na spremište na internet, zapravo nije na internetu nego se nalazi na serverima koji su spojeni na mrežu računala, tj. internet.|
|HR (Human resources)| Odnosi se na odjel za ljudske resurse. A u kontekstu ovog rada je bitno napomenuti da je to jedna od bitnijih karika projekta.|
|iOS|iPhone operacijski sustav napravljen od tvtrke Apple.|
|OS|Operacijski sustav u infromatici se odnosi glavni program računala, tj. program preko kojega korisnici koriste računala, to mogu biti Windows operacijski sustavi, Linux, Apple i slično.|
|HTML5|Programski jezik korišten za izradu web stranica i lokacija.|
|Homepage|U informatici se misli o početnoj stranici nekog programa, točnije glavna stranica nekog programa koja vodi do ostalih funkcijskih dijelov te stranice.|


## 1.4 Reference 


* Sami dokument zahtjeva - https://elf.foi.hr/pluginfile.php/202474/mod_resource/content/7/Zadatak%20-%20Kadrovska.pdf
* Alat pomoću kojeg se radi odgovor na zahtjev - https://github.com
* Struktura dokumenta je napravljena po IEEE 830-1998 dokumentu


## 1.5 Struktura dokumenta


Prvo poglavlje se bavi s obradom problemske domene i cilj je definirati što klijent zahtjeva te po potrebi dodatno pojasniti određene pojmove, ako je to potrebno. Također se bavi samim opsegom problema, točnije objašnjava se kakav je problem, što se očekuje, koje su pretpostavke, za koga je namjenjen, tko je ciljana publika, što je potrebno i slično. 

Drugo poglavlje se bavi detaljnijim pregledom problema klijenta i njegovih zahtjeva. Opisuje se samo rješenje, što će podržavati, a što ne, vrste korisnika, ako je potrebno koja će ograničenja biti (većinom zakonska), kakve se performanes očekuju i slično. Valja napomenuti da ovo poglavlje bavi sa jednom od najbitnijih stvari, a to je deifniranje funkcijskih zahtjeva problema. U grugim riječima, razumjevanje što je klijent htio, točije koje funkcionalnosti traži da ih sustav podržava, i zapisati ih na kratak, jednostavan i razumljiv način.

Treće poglavlje nastoji detaljno objasniti sve funkcijske zahtjeve, od početka do kraja, za što služe, a za što ne, kada se koriste, kako se koriste, kome su potrebni, zažto su potrebni. Također se bavi i objašnjavanjem načina provjere njih, deklariranje prioriteta, što je bitno kod realizacije i naravno podupiranje njih sa izvorima, tj. odakle su nastali.

Četvrto poglavlje ima misiju definirati nefunkcijonalne zahtjeve, točnije objasniti koji zahtjevi za šta služe i što pridonose rješenju.

Peto poglavlje sadrži sve skice primjera sustava i njegovih funkcionalnosti, a također sadrži i wireframe njih.

# 2. Općeniti opis


## 2.1 Perspektiva proizvoda


Problem kod trenutačnog klijenta je što nije naglašeno imaju li oni nekakav sustav koji cijela firma koristi za nadzor djelatnika ili dogovaranje sastanka i slično. Također postoji mogućnost da se koriste drugim aplikacijama poput Microsoft Teams za dogovaranje i komunikaciju. U tome slučaju možemo pretpostaviti da FreeEye treba biti standalone software. No FreeEye nije potpuno neovisan jer jedna od stvari koje je klijent naglasio jest da je potrebno djelatnika obavijestiti o njihovim zahtjevima putem e-mail adrese (bila to adresa od firme ili njihova privatna). Dakle sustav jednim dijelom ovisi i koristi se e-mail servisima, najčešće gmail servisima ako je u pitanju privatna e-mail adresa. Također klijent nije spomenuo da se prije koristio sličnim software-om niti da treba podržavati ili ovisiti o drugim software-ima (osim e-mail funkcionalnostima). Također bitno je naglasiti da je korištenje web servisa neophodno u ovom slučaju, i bitno je voditi računa o tome hoće li software biti lokalno instaliran na računalima (i dalje trebaju biti povezani na servere bili to eksterni ili interni serveri) ili će pak software u cjelini biti i izvoditi se preko web servisa i biti on sam. Opet klijent nije ništa napomenuo u tom aspektu, te bi trebali ići u korist klijentu i radi jednostavnosti napraviti software na Cloud-u da u cijelosti bude web servis, tako klijent neće morati brinuti o instalaciji FreeEye-a lokalno, održavanju servera i ovisnosti o operacijskom sustavu. Dakle u najboljem slučaju, uspijemo li realizirati FreeEye preko coulda, korisnici će ga moći koristiti na bilo kojem uređaju i bilo kojem mjestu, naravno povezanost na internet i pametni telefon ili računalo su obavezni.


## 2.2 Funkcije proizvoda


* Prijava/kreiranje korisničkog računa - prva i osnovna stvar koja bi trebala biti implementirana svugdje neovisno o sustavu. Omogučuje da korisnici budu jedinstveni i da ih se lakše identificira u slučaju problema. Neophodna funkcija.
* Prikaz povijesti i trenutačnu količinu slobodnih dana - prikazje povijest zahtjeva, kada su izdani i kojeg su tipa, nije nužno ali korisniku daje do znanja kako je i kada slao zahtjeve. Također daodaje opciju da korisnik može vidjeti preosali broj sloboni broj dana koje može zatražiti.
* Slanje zahtjeva za godišnji odmor - jedna od glavnih i bitnih funkcija. Omogućuje korisniku da pošalje zahtjev za godišnji odmor.
* Slanje za slobodan dan ili više njih - jedna od glavnih i bitnih funkcija. Omogućuje korisniku da pošalje zahtjev za slobodne dane.
* Prijava/Obavještaj o službenom putu - jedna od glavnih i bitnih funkcija. Omogućuje korisniku da pošalje zahtjev za službeni put.
* Prijava/Obavještaj o stručnom usavršavanju - jedna od glavnih i bitnih funkcija. Omogućuje korisniku da pošalje zahtjev za stručno usavršavanje.
* Prijava/Obavještaj o bolovanju - jedna od glavnih i bitnih funkcija. Omogućuje korisniku da pošalje zahtjev za bolovanje.
* Evidencija zaprimljenih zahtjeva - omogućuje menadžeru da evidentira zaprimljene zahtjeve od korisnika sustava. Neophoda funkcija.
* Izrada izvještaja evidentiranih zahtjeva - omogučuje izradu izvještaja na temelju evidentiranih zahtjeva. Izvještaj se kreira tek nakon evidencije svih zahtjeva.
* Prosljeđivanje Izvještaja HR-u - omogućuje automatsko prosljeđivanje kreiranih izvještaja od strane menadžera na temelju evidentiranih zahjeva HR odjelu. Izvještaj se može poslati tek nakon šta je kreiran.
* Upozorenje i automatska evidencija neispravnih zahtjeva -  u slučaju da korisnik unese pogrešne informacije kod kreiranja zahtjva poput nemogućeg datuma, zahtjev se automatski odbija.
* Zahtjev/Obavještaj o ranijem završetku - omogućuje korisniku da prekine trenutačni zahtjev radi ranijeg završetka bolovanja ili slično.
* Obavještavanje djelatnika o rezultatu zahtjeva - ukoliko zahtjev bude odbijen ili prihvačen, korisnik preko e-maila dobiva obavještaj na njegov poslani zahtejv.


## 2.3 Karakteristike korisnika


FreeEye je namijenjen za korištenje svim djelatnicima firme. Dakle svi djelatnici će moći slati zahtjeve i obavijesti, no  menadžeri će imati administracijski pristup FreeEye-u. Kod kreiranja računa za sustav djelatnici se mogu prijaviti kao djelatnik ili menadžer. Menadžer vodi evidenciju o zahtjevima poslanim od djelatnika te samim time ima više prava i kontrole nad FreeEye-om. Naravno pri kreiranju korisničkih računa bitno je da korisnik unosi svoje osobne podatke i koristi e-mail firme ili privatni (ovisno o tome kako se međusobno dogovore) kako bi se korisnici mogli razlikovati i identificirati. Naravno pošto je FreeEye software bitno je da korisnici imaju neka osnovna znanja o tehnologiji i računalima, no nastojimo napraviti FreeEye što jednostavnijim i intuitivnijim kako bi korisnik imao bolje iskustvo. Dakle postoje dva tipa korisnika, djelatnik ima pravo na prijvau u sustav sa svojim osobnim podatcima pri čemu ima mogućnost korištenja sustava u korisničnom načinu. Korisnički način ima ograničene radnje nad programom, a to predstavljaju samo osnovne stvari, prijava u sustav kao što je prije već napomenuto, pregled preostalih slobodnih dana isto tako i pregled povijesti kako i kada je djelatnik iskoristio svoje slobodne dane ili pak bolovanje, službeni put, stručno usavršavanje i godišnji odmor. Isto tako ima mogućnost kreiranja zahtjeva za njih ako je to korisniku po želji. Tokom kreiranja korisnik treba ispuniti osnovne podatke i poslati zahtjev, tokom kreiranja u slučaju da korisnik odluči da ne želi poslati zahtjev on ga može i pobrisati. U slučaju da je korisnik poslao zahtjev, a ranije je završio s bolovanjem ili slično, korisnik ima mogućnost prekidanja trenutačnog zahtjeva ako mu je to po volji. Durgi tip korisnika je menadžer. Kada se menadžer prijavi u sustav on je u administracijskom načinu rada, tj. ima iste mogućnosti kao i korisnički način rada, ali ima jedna bitna razlika, a to je da menadžer ima pravo na evidenciju poslanih zahtjeva. Dakle menadžer ima dodatnu opciju na homepagu nasprom djelatnika koja mu omogućuje da vidi i evidentira sve zaprimljene zahtjeve od djelatnika. Bitno je napomenuti da ako menadžer pošalje zahtjev za slobodne dane, on ne može sam sebi evidentirati nego to mora drugi menadžer. Dakle menadžer vrši evidneciju poslanih zahtjeva od djelatnika i izvještaj šalje HR odjelu. Izvještaj ne mora odmah poslati ako to želi.

## 2.4 Ograničenja


Sigurnost podataka je jedan od primarnih ciljeva FreeEye, iako se radilo o donekle jednostavnom sustavu za evidenciju sigurnost je bitna jer može doći do krađe podataka i identiteta, također hakiranje može dovesti i do falsificiranja zahtjeva. Radi sigurnosti korisnika FreeEye mora biti u skladu s GDPR-om, također predloženo je korištenje barem windows 10 operacijskog sustava, premda je cilj da FreeEye bude neovisan o njemu, kako bi došlo do zaštite osobnih podataka na računalu kao i također brisanje kolačića i pohranjenih šifri u pregledniku kako bi se izbrisali svi tragovi FreeEye. Također isto vrijedi i za pametne mobitele, preporučuje se korištenje najnovije verzije androida i iOS-a. Glede da je cilj FreeEye biti web servis verzija operacijskog sustava ne igra neku veliku ulogu, najbitnija stvar je da OS podržava preglednike koji podržavaju HTML5. No u slučaju da FreeEye bude aplikacija, a ne web servis, neće zahtijevati neke visoke performanse od računala korisnika. Radi jednostavnosti FreeEye će moći podržavati gotovo svako računalo, no ipak se i dalje preporučuje korištenje Windows 10 sustava.


## 2.5 Pretpostavke i ovisnosti


FreeEye je napravljen isključivo za vođenje evidencije djelatnika i time možemo reći da je neovisan o zakonskim promjenama (osim ako dođe do promjene GDPR). Može naravno biti slučaj gdje će FreeEye biti potrebno promijeniti, a to je ako se promjeni način vođenja evidencije i administracije, no to ne bi predstavljalo značajni problem. Također može doći do prestanka same evidencija u firmi, ali to nije realan slučaj. Sve u svemu za FreeEye se očekuje da će se koristi duže vremena jer vjerojatno neće doći do potrebe mijenjanja funkcionalnih zahtjeva.


## 2.6 Ostalo


Pošto FreeEye je predviđen za korištenje u skladu sa serverom firme ili clouda, može doći do prekida rada servera ili clouda, što može onemogućiti slanje i evidenciju zahtjeva. No ovakvi problemi se razriješe u roku od maksimalno 24 sata. 


# 3. Funkcionalni zahtjevi


| Identifikator | FZ-1 |
| :- | :- |
| Zahtjev | Ovaj funkcionalnost omogućuje da u sustavu korisnici mogu raditi korisničke račune i da se mogu prijaviti u njih. |
| Obrazloženje | Ova funkcionalnost je od veoma velike važnosti. Bez ovog dijela FreeEye ne bi imao smisla postojati. Naravno riječ je o jednoj jednostavnoj stavi s veoma bitnom ulogom, a to je mogućnost stvaranja korisničkih računa i prijava u njih. Velika važnost ove funkcionalnosti proizlazi iz toga što omogućuje menadžerima da mogu prepoznati djelatnike koji šalju zahtjeve. Bez jedinstvenih korisničkih računa menadžer bi vidio samo redni broj zahtjeva, vrijeme kada je zahtjev kreiran i kakav je zahtjev u pitanju, ne bi bilo nikakvog identifikatora ili poveznice na osobu koja je poslala sami zahtjev. Dakle ovaj zahtjev je prvi i veoma bitan korak u izradi FreeEye software-a i bez njega cijeli sustav ne može raditi kako je zamišljeno. |
| Način provjere | Ova funkcionalnost se može provjeriti samim pokretanjem FreeEye-a. Odmah pri pokretanju bi se trebao pojaviti prozor za prijavu ili registraciju u sustav. Kada se korisnik prijavi u sustav treba ga odvesti na homepage FreeEye. Ako se pak korisnik registrira u sustav treba ga odvesti na prozor za registraciju gdje će on unesti svoje osobne podatke i prijaviti se u sustav. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_42](https://user-images.githubusercontent.com/126589720/226208123-48afe7d9-fab9-45b9-83c6-372ef8ca89e6.png)
![Screenshot_43](https://user-images.githubusercontent.com/126589720/226208183-7c5f2ac5-cd8e-417f-a9c6-8dee1a660221.png)


| Identifikator | FZ-2 |
| :- | :- |
| Zahtjev | Ova funkcionalnost omogućuje korisniku da vidi povijest slobodnih dana i trenutačne slobodne dane. |
| Obrazloženje | Ova funkcionalnost ne igra veliku ulogu te samim time zapravo i uopće nije potrebna. Može se smatrati da je ova funkcionalnost čisto QoL funkcionalnost, naime klijent nije specificirao da je ovaj dio potreban, no mi smatramo iako nije potrebno da ipak uključimo ovo u sustav jer ipak u jednu ruku pomaže korisniku. Daje mu do znanja kako je iskorištavao slobodne dane i koliko ih još ima. Omogućuje korisniku da bolje organizira svoje vrijeme i isplanira buduće planove bolje. Smatramo da će ovu funkcionalnost korisnici cijeniti i da će im se veoma dopasti. Naravno za sada je ovo veoma primitivna funkcionalnost, no naravno planiramo proširiti ovu funkcionalnost u budućnosti kako bi korisnik imao još više koristi od nje. |
| Način provjere | Na homepage-u bi trebala biti vidljiva povijest iskorištavanja slobodnih dana i količina slobodnih. Ili u drugoj verziji bi trebala biti opcija ili gumb na homepagu koji će odvesti na drugi prozor na kojem će se vidjeti povijest i trenutačni slobodni dani. |
| Prioritet [1-5]| 5 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_44](https://user-images.githubusercontent.com/126589720/226208201-cf3ce156-0803-4840-8752-9d0eb029ebb6.png)
![Screenshot_45](https://user-images.githubusercontent.com/126589720/226208221-a0c6c6df-3601-48c3-9690-0a333d7a4ce5.png)


| Identifikator | FZ-3 |
| :- | :- |
| Zahtjev | Omogućuje korisniku odabir načina slanja zahtjeva po tipu godišnjeg odmora. |
| Obrazloženje | Sustav bez ove funkcionalnosti bi radio, ali ne kako je zamišljeno i kako je klijent htio jer je ovo jedna od glavnih i najbitnijih funkcionalnosti koje je klijent zatražio od nas. Bez ove funkcionalnosti korisnici bi bili zakinuti mogućnosti slanja zahtjeva za godišnji odmor, što im ova funkcionalnost omogućuje. Dakle, ova funkcionalnost omogućuje korisnicima da u sustavu tokom izdaje zahtjeva mogu poslati zahtjev za godišnji odmor. Bitna stvar koju valja napomenuti je da svaki oblik zahtjeva se drugačije obrađuje i to smo imali na umu tijekom izrade sustava i smatramo će menadžerima biti od koristi. Naravno ovo omogućuje da u slučaju ako bude došlo do potpune automatizacije odobravanja/odbijanja zahtjeva da se oni obrađuju točnije i po potrebnim kriterijima. |
| Način provjere | Tijekom Izdaje zahtjeva treba biti 5 opcija, jedna za svaki zahtjev, i klikom na zahtjev za godišnji odmor, onda bi trebao iskočiti drugi prozor na kojem se ispunjavaju detalji zahtjeva. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_46](https://user-images.githubusercontent.com/126589720/226208278-a344a048-afc0-468e-b451-bf785aea78d7.png)
![Screenshot_47](https://user-images.githubusercontent.com/126589720/226208304-d5779229-7e83-4c06-8f69-536795a7c0c0.png)

| Identifikator | FZ-4 |
| :- | :- |
| Zahtjev | Omogućuje korisniku odabir načina slanja zahtjeva po tipu slobodan dan ili dani. |
| Obrazloženje | Mogućnost slanja zahtjeva kao slobodne dane je od iznimno velike važnosti i bez nje FreeEye ne bi bio potpun. Kao što je klijent naveo ovo je jedna od najbitnijih i glavnih zahtjeva koje zamišljeni za ovaj sustav i bez njih FreeEye ne bi bio potpun. Omogućuje korisnicima kod izrade zahtjeva da odaberu način za slobodne dane kao razlog odsustva. Naravno pošto su to slobodni dani, u račun se mora uzimati koliko prekovremenih sati djelatnik ima i koliko slobodnih dana ima na raspolaganju. Zato je ova funkcionalnost odvojena od ostalih, jer, kao i druge, ona ima drugačiji način kako se obrađuje. Odvajanje načina zahtjeva na više podzahtjeva je dobro ako klijent želi u budućnosti potpuno automatizirati obradu zahtjeva. |
| Način provjere | Tijekom Izdaje zahtjeva treba biti 5 opcija, jedna za svaki zahtjev, i klikom na zahtjev za slobodne dane, onda bi trebao iskočiti drugi prozor na kojem se ispunjavaju detalji zahtjeva. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_46](https://user-images.githubusercontent.com/126589720/226208278-a344a048-afc0-468e-b451-bf785aea78d7.png)
![Screenshot_47](https://user-images.githubusercontent.com/126589720/226208304-d5779229-7e83-4c06-8f69-536795a7c0c0.png)

| Identifikator | FZ-5 |
| :- | :- |
| Zahtjev | Omogućuje korisniku odabir načina slanja zahtjeva po tipu službeni put. |
| Obrazloženje | Omogućuje da u sustavu kod izrade zahtjeva korisnik može odabrati tip zahtjeva kao službeni put. Time kao jedan od glavnih kriterija koje je klijent zadao kao obavezne funkcionalnosti bez nje sustav neće raditi kao zamišljeno. Donosi mogućnosti i opciju specijaliziranja zahtjeva, to korisniku pomaže u smislu da kod kreiranja zahtjeva on može birati kakav tip zahtjeva želi poslati. razlog tome je što svaki tip zahtjeva se drugačije obrađuje, a to vrijedi isto za ovu funkcionalnost. Zahtjev službeni put se evidentira drugačije nego što se evidentiraju ostali, isto tako pošto je riječ o službenom putu, njega mogu zadati djelatnicima nadređene osobe, pa s time se on automatski mora prihvatiti. Također radi odvajanja zahtjeva na svoje pojedine komponente omogućuje lakšu potpunu automatizaciju obrade zahtjeva ako klijent želi. |
| Način provjere | Tijekom Izdaje zahtjeva treba biti 5 opcija, jedna za svaki zahtjev, i klikom na zahtjev za službeni put, onda bi trebao iskočiti drugi prozor na kojem se ispunjavaju detalji zahtjeva. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_46](https://user-images.githubusercontent.com/126589720/226208278-a344a048-afc0-468e-b451-bf785aea78d7.png)
![Screenshot_47](https://user-images.githubusercontent.com/126589720/226208304-d5779229-7e83-4c06-8f69-536795a7c0c0.png)

| Identifikator | FZ-6 |
| :- | :- |
| Zahtjev | Omogućuje korisniku odabir načina slanja zahtjeva po tipu stručno usavršavanje. |
| Obrazloženje | Funkcionalnost ima svrhu klijentu dati odabir mogućnost izdaje zahtjeva po tipu stručno usavršavanje, premda bi ti zahtjevi trebali biti automatski odobreni jer većinom nadležne osobe zadaju djelatnicima. Isto kao i za ostale funkcionalnosti ovakvog tipa odabira vrijedi i za funkcionalnost stručno usavršavanje. Dakle to je jedna od glavnih zahtjeva što je klijent deklarirao kao potrebu za sustav i time FreeEye namjenjuje ispuniti ga. Bez funkcionalnosti stručno usavršavanje sustav ne bi bio potpun i nedostajale bi mu neke od glavnih komponenata. Cijela funkcionalnost ovog zahtjeva se bazira na tome da korisnik može odabrati drugačiji tip zahtjeva radi toga što se svaki zahtjev na drugačiji način obrađuje u sustavu, a time što je svaki tip načina izdaje zahtjeva, isto kao i ovaj, u zasebnom okružju kriterija kako se odobrava, ovo je dobra stvar jer omogućuje da se lakše potpuno automatizira odobravanje i odbijanje zahtjeva. |
| Način provjere | Tijekom Izdaje zahtjeva treba biti 5 opcija, jedna za svaki zahtjev, i klikom na zahtjev za stručno usavršavanje, onda bi trebao iskočiti drugi prozor na kojem se ispunjavaju detalji zahtjeva. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_46](https://user-images.githubusercontent.com/126589720/226208278-a344a048-afc0-468e-b451-bf785aea78d7.png)
![Screenshot_47](https://user-images.githubusercontent.com/126589720/226208304-d5779229-7e83-4c06-8f69-536795a7c0c0.png)

| Identifikator | FZ-7 |
| :- | :- |
| Zahtjev | Omogućuje korisniku odabir načina slanja zahtjeva po tipu bolovanje. |
| Obrazloženje | Ova funkcionalnost spad u kategoriju tip načina zahtjeva kao i prošli zahtjevi. Bez ove funkcionalnosti kompletnost sustav ne bi bila ispunjenja i falile bi primarne komponente koje je klijent zadao kao obavezne zahtjeve. Time na umu ovaj zahtjev je od iznimno velike važnosti i obavezno ga je ispuniti. FreeEye s ovom funkcionalnosti korisniku daje odabir od više stavki među kojima je jedna "bolovanje". Korisnik može odabrati stavku bolovanje preko koje će ispuniti osnovne podatke i poslati zahtjev. Premda ova vrsta zahtjeva se u većini slučajeva ne odobrava, jer za nju je zaslužan third party tj. liječnik djelatnika. S time ovi zahtjevi se pretežito samo zapisuju i šalju HR odjelu. U potpunoj automatizaciji nema ništa značajno što može pomoći, tako da ovaj dio i zapravo nema neke velike koristi od automatizacije. |
| Način provjere | Tijekom Izdaje zahtjeva treba biti 5 opcija, jedna za svaki zahtjev, i klikom na zahtjev za bolovanje, onda bi trebao iskočiti drugi prozor na kojem se ispunjavaju detalji zahtjeva. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_46](https://user-images.githubusercontent.com/126589720/226208278-a344a048-afc0-468e-b451-bf785aea78d7.png)
![Screenshot_47](https://user-images.githubusercontent.com/126589720/226208304-d5779229-7e83-4c06-8f69-536795a7c0c0.png)

| Identifikator | FZ-8 |
| :- | :- |
| Zahtjev | Funkcionalnost dodaje mogućnost evidentiranja zahtjeva (isključivo za menadžere) |
| Obrazloženje | Ova funkcionalnost omogućuje menadžerima mogućnost evidencije i provjere ispravnosti zahtjeva poslanih od djelatnika. Menadžeri će poprimiti zahtjeve koji će biti ispisani u Excel tablice i sadržavat će osnovne informacije kao što su redni broj zahtjeva, ime izdavatelja zahtjeva, datum kreiranja, tip zahtjeva, vrijeme trajanja zahtjeva i sl. Ova funkcionalnost je neophodna jer se ona mora nadovezati na drugu funkcionalnost. Zajedno obje služe višoj svrsi, a to je kreiranje izvještaja koji se kasnije prosljeđuje HR odjelu. Isto tako klijent je napomenuo da je ova funkcionalnost veoma bitna i da je ona sama srž software-a. Ako bude došlo do potpune automatizacije ovaj zahtjev je ključna komponenta, jer on diktira hoće li se zahtjev prihvatiti ili odbiti. |
| Način provjere | Ako djelatnik pošalje zahtjev bilo kojeg tipa, menadžer bi trebao imati opciju na homescreen-u pregleda zaprimljenih zahtjeva. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_51](https://user-images.githubusercontent.com/126589720/226208414-ecb7db29-ba5d-430f-a87a-156b6475b8b5.png)

| Identifikator | FZ-9 |
| :- | :- |
| Zahtjev | Omogućuje kreiranje izvještaja na temelju funkcijskog zahtjeva FZ-8 |
| Obrazloženje | Ovaj funkcionalni zahtjev omogućuje menadžerima kreiranje izvještaja na temelju evidencija zahtjeva djelatnika. Funkcionalnost se nadovezuje na prošlu FZ-8, pa tako možemo reći da je jedna neophodna o drugoj. Zajedno izvršavaju veću operaciju koja dokumentira prisutnosti i odsutnosti djelatnika. U slučaju automatizacije ovdje nema nekih prevelikih unaprjeđenja, te nije toliko potrebno, no kao sama funkcionalnost i dalje igra veliku ulogu o ovome projektu. |
| Način provjere | Nakon evidentiranja podataka pod FZ-8 pritiskom gumba na prozoru za evidenciju se kreira izvještaj s prethodno ispunjenim podatcima, ali uz to se dodaje još jedan podatak, a to jest ime menadžera koji je vršio evidenciju. |
| Prioritet [1-5]| 1 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_50](https://user-images.githubusercontent.com/126589720/226208457-e0d11cc2-dc7d-447f-8966-e9608cd9b0bb.png)

| Identifikator | FZ-10 |
| :- | :- |
| Zahtjev | Omogućuje FreeEye korisnicima automatsko prosljeđivanje izvještaja kreiranih uz pomoć FZ-8 i FZ-9 HR odjelu |
| Obrazloženje | Funkcionalnost FZ-10 omogućuje djelatnicima, točnije menadžerima, da kod kreiranja izvještaja, kada oni to smatraju, da se automatski proslijedi HR odjelu na zapis i dodatnu evidenciju. Premda je klijent deklarirao ovaj zahtjev kao jedan od nužnih, on zapravo nije toliko kompliciran, te nije visoko na listi prioriteta. Ako dođe do potpune automatizacije bolje je da ovaj dio ostane za sad manualno kontroliran, jer može doći do pogrešnog unosa informacija, pa bi ovaj korak služio kao zadnji failsafe. Također valja napomenuti kada dođe do slanja izvještaja, on se šalje E-mail adresom HR odjelu, te ga oni tako pregledavaju i evidentiraju. |
| Način provjere | Prilikom kreiranja izvještaja, menadžer bi trebao imati mogućnost slanja izvještaja HR odjelu. HR odjel će zaprimiti izvještaj preko E-mail adrese. |
| Prioritet [1-5]| 3 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_50](https://user-images.githubusercontent.com/126589720/226208457-e0d11cc2-dc7d-447f-8966-e9608cd9b0bb.png)

| Identifikator | FZ-11 |
| :- | :- |
| Zahtjev | Ovaj zahtjev je QoL zahtjev i omogućuje automatsko odbijanje pogrešnih zahtjeva. |
| Obrazloženje | Tijekom unosa zahtjeva u slučaju da klijent unese pogrešne ili nevažeće podatke, ovisno o količini grešaka, zahtjev se automatski odbija ili se korisnika upozorava da podatci nisu točni ili dobro napisani. To može biti u smislu da je datum odsustva nemoguć, da djelatnik traži više slobodnih dana no što ima na raspolaganju, prijavljuje stručno usavršavanje na koje nije zapisan i slično. Ova funkcionalnost nije potrebna za rad sustava, ali bez nje će menadžeri imati više zahtjeva za evidentirati. |
| Način provjere | Na prozoru za ispunjavanje zahtjeva ako djelatnik unese pogrešne informacija dobiva upozorenje o njima. |
| Prioritet [1-5]| 5 |
| Izvor/Porijeklo| Dokument zahtjeva koji je zadan pod referencama. |

| Identifikator | FZ-12 |
| :- | :- |
| Zahtjev | Omogućuje djelatnicima da obavijeste i naknadno skrate vrijeme odsustva u slučaju da je to potrebno. |
| Obrazloženje | Ovo je također još jedna QoL funkcionalnost FreeEye koja omogućuje djelatnicima veću kontrolu nad iskorištavanjem slobodnih dana, bolovanja, godišnjih odmora i slično. Dakle daje djelatniku mogućnost naknadne obavijesti menadžerima, pa i onda HR odjelu, da se on vraća ranije no što je to predviđeno te si time vraća neiskorištene slobodne dane. Valja napomenuti da klijent nije napomenuo da treba unijeti ovu funkcionalnost, no mi smatramo da će ovo iznimno pomoći djelatnicima ako bodu koristili ovu funkcionalnost. |
| Način provjere | Na homepage-u FreeEye treba biti opcija za prekidanje zahtjeva. Ako se zahtjev prekida, menadžer dobiva obavijest o tome, te potrebne podatke šalje HR odjelu. |
| Prioritet [1-5] | 4 |
| Izvor/Porijeklo | Dokument zahtjeva koji je zadan pod referencama. |

![Screenshot_48](https://user-images.githubusercontent.com/126589720/226208337-ac3a33bb-76ae-451a-92b3-ad334173ea2d.png)

| Identifikator | FZ-13 |
| :- | :- |
| Zahtjev | U slučaju da zahtjev bude odobren ili odbije od strane menadžera, djelatnik dobiva obaviješten preko E-maila o rezultatu |
| Obrazloženje | Ovo je jedna od bitnijih funkcionalnosti koje je klijent deklarirao, dakle ako djelatnik pošalje zahtjev, on mora znati i odgovor na njega, a odgovor će dobiti putem maila kada menadžer evidentira potrebne podatke. Također uz obavještaj preko E-maila status zahtjeva će djelatnik moći vidjeti na homescreen-u. Glavni dio zahtjeva je bio da se djelatnik obavijesti preko E-mail adrese no smatramo da još dodatna vidljivost na FreeEye aplikaciji je još jedno QoL poboljšanje. Ova funkcionalnost se izvodi nakon što menadžer potvrdi sve evidentirane podatke i pokrene izradu izvještaja. |
| Način provjere | Kada se zahtjev odobri od strane menadžera, djelatnik na mail dobiva obavijest o rezultatima. Uz E-mail obavijest može još vidjeti status zahtjeva na homepage prozoru FreeEye klijenta. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | Dokument zahtjeva koji je zadan pod referencama. |


## 3.1 Dinamika Realizacija zahtjeva


U inicijalnoj verziji FreeEye-a će biti implementirani samo osnovni zahtjevi sa visokim prioriterom.

**FZ-1** - Omogućuje prijavu i registraciju u FreeEye klijent

**FZ-3** - Omogućuje korisniku poslati zahtjev u obliku godišnjeg odmora

**FZ-4** - Omogućuje korisniku poslati zahtjev u obliku slobodnih dana

**FZ-5** - Omogućuje korisniku poslati zahtjev u obliku službenog puta

**FZ-6** - Omogućuje korisniku poslati zahtjev u obliku stručno usavršavanje

**FZ-7** - Omogućuje korisniku poslati zahtjev u obliku bolovanje

**FZ-8** - Omogućuje menadžerima kontrolu nad zahtjevima i odobravanje i odbijanje zahtjeva

**FZ-9** - Omogućuje menadžerima kreiranje izvještaja na temelju FZ-8

**FZ-10** - Omogućuje automatko prosljeđivanje izvještaja iz FZ-9 HR odjelu

**FZ-13** - Šalje djelatnicima obavijest o stanju zahtjeva, također može se provjeriti na homescreen-u FreeEye klijenta

U budućim iteracijama FreeEye-a budemo dodali ostale manje bitne funkcijonalne zahtjeve i ostale QoL promjene.

**FZ-2** - Omogućuje djelatnicima pregled povijesti iskorištavanja slobodnih dana i preostali broj slobodnih dana

**FZ-11** - Omogućuje automatsko odbijanje zahtjeva koji sadrže pogrešne informacije

**FZ-12** - Omogućuje djelatnicima da ranije prekinu odobreni zahtjev i sačuvaju preostale slobodne dane


# Nefunkcionalni zahtjevi


## 4.1 Izgled softvera


**NFZ-1** - FreeEye se koristi isključivo preko grafičkog sučelja

**NFZ-2** - Stil izgleda grafičkog sučelja će poprimiti korporativni i formalni izgled

**NFZ-3** - Količina stvari u grafičkom sučelju će biti minimalna kako bi se izbjeglo zbunjivanje


## 4.2 Upotrebljivost softvera


**NFZ-4** - FreeEye cilja smanjiti unos pogrešnih podataka uz pomoć raznih mehanizama

**NFZ-5** - Omogućuje lakše snalaženje korz sučelje preko navigacije


## 4.3 Performanse softvera


**NFZ-6** - Pristpu FreeEye je moguć 24/7 svim djelatnicima firme

**NFZ-7** - Broj korisnika koji mogu pristupiti sustavu odjednom iznosi 100 korisnika

**NFZ-8** - Mogućnost pokretanja FreeEye nije ovisna o operacijskom sustavu i njegovim specifikacijama


## 4.4 Izvođenje softvera i okruženje 


**NFZ-9** - FreeEye će biti primarno instaliran na could serveru

**NFZ-10** - U slučaju instalacije na osobno računalo, preporučuje se instalacija najovije verzije Windows-a 10

## 4.5 Ostalo


Svi nefunkcijonalni zahtjevi su deklarirani


# 5. Skice zaslona


## 5.1 Skica početnog zaslona za prijavu
![Screenshot_42](https://user-images.githubusercontent.com/126589720/226208123-48afe7d9-fab9-45b9-83c6-372ef8ca89e6.png)

## 5.2 Skica zaslona za registraciju računa
![Screenshot_43](https://user-images.githubusercontent.com/126589720/226208183-7c5f2ac5-cd8e-417f-a9c6-8dee1a660221.png)

## 5.3 Skica homepaga-a za korisnike
![Screenshot_44](https://user-images.githubusercontent.com/126589720/226208201-cf3ce156-0803-4840-8752-9d0eb029ebb6.png)

## 5.4 Skica homepaga-a za menadžere
![Screenshot_45](https://user-images.githubusercontent.com/126589720/226208221-a0c6c6df-3601-48c3-9690-0a333d7a4ce5.png)

## 5.5 Skica zaslona za odabit tipa zahtjeva
![Screenshot_46](https://user-images.githubusercontent.com/126589720/226208278-a344a048-afc0-468e-b451-bf785aea78d7.png)

## 5.6 Skica zaslona nakon odabira tipa zahtjeva
![Screenshot_47](https://user-images.githubusercontent.com/126589720/226208304-d5779229-7e83-4c06-8f69-536795a7c0c0.png)

## 5.7 Skica zaslona kod prekida aktivnog zahtjeva
![Screenshot_48](https://user-images.githubusercontent.com/126589720/226208337-ac3a33bb-76ae-451a-92b3-ad334173ea2d.png)

## 5.8 Skica zaslona kod evidentiranja zahtjeva
![Screenshot_51](https://user-images.githubusercontent.com/126589720/226208414-ecb7db29-ba5d-430f-a87a-156b6475b8b5.png)

## 5.9 Skic a zaslona kod izrade izvještaja
![Screenshot_50](https://user-images.githubusercontent.com/126589720/226208457-e0d11cc2-dc7d-447f-8966-e9608cd9b0bb.png)

## 5.10 Skica WireFrame sustava
![Screenshot_38](https://user-images.githubusercontent.com/126589720/226766181-4faafbdc-d54d-4cae-a972-7c9a97e819f0.png)

 
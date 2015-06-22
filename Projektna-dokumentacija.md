#SVEUČILIŠTE U ZAGREBU  
#FAKULTET ORGANIZACIJE I INFORMATIKE  
#V A R A Ž D I N  

***


####Tim KKT:
Marko Koprivnjak, 40393/12-R  
Andrea Kljaić, 41399/12-R  
Mateo Tišljar, 41452/12-R  


***


##Rent-a-car

###PROJEKT IZ KOLEGIJA PROGRAMSKO INŽENJERSTVO


####Nositelj kolegija:
Prof. dr. sc. Vjeran Strahonja
####Asistenti:
Dr.sc. Zlatko Stapić  
Ivan Švogor, mag. inf.  
Boris Tomaš, mag. inf.  
Marko Mijač, mag. inf.  


***


Varaždin, travanj 2015.  

***

##Sadržaj

1. Uvod	 
2. Projektni plan  
---2.1. Projektni tim 
---2.2. Izrada plana u MS Project-u 
---2.3. Proračun i budžet tima 
---2.4. Ponuda naručitelju 
3. Specifikacija sustava  
---3.1. Opis problema
---3.2. Opis rješenja
---3.3. Funkcionalnosti
---3.4. Korištene tehnologije
4. Dizajn sustava
---4.1. Dijagram slučajeva korištenja
---4.2. Dijagrami aktivnosti
------4.2.1. Logiranje u sustav
------4.2.2. Iznajmljivanje vozila
------4.2.3. Rezervacija vozila
------4.2.4. Kreiranje računa
------4.2.5. Evidencija izvještaja
---4.3. Dijagram klasa
---4.4. ERA model
 
##1. Uvod

U ovom dokumentu sadržana je projektna i tehnička dokumentacija projekta. Naziv tima je KKT. Naziv repozitorija i naručitelja aplikacije je AC Prikratki iz Varaždina.
Projektna dokumentacija sastoji se od projektnog plana u kojem je definiran:  
• projektni tim  
• zaduženja svakog člana tima  
• vrijeme potrebno da bi se ta zaduženja provela  
• proračun i budžet projekta  
• ponuda naručitelju   
 

Tehnička dokumentacija sastoji se od specifikacije zahtjeva te opisa dizajna sustava. Opis dizajna sustava obuhvaća:  
• dijagram slučajeva korištenja  
• dijagrame aktivnosti  
• dijagram klasa  
• ERA model baze podataka.


***
##2. Projektni plan

Za izradu aplikacije odabrali smo spiralni model zbog načina na koji namjeravamo izraditi svoj projekt. Kod našeg projekta prvo želimo izraditi svu potrebnu projektnu i tehničku dokumentaciju. Nakon izrade dokumentacije izradit ćemo potrebne dijagrame (dijagram korištenja, dijagrami aktivnosti, dijagram klasa) i ERA model na temelju kojih ćemo započeti razvijati svoju aplikaciju. Kada izradimo prototip aplikacije potrebno ju je testirati te nakon toga ispraviti eventualne nedostatke. Kroz svaki od ovih koraka prolazit ćemo iterativno sve dok potrebe naručitelja aplikacije nisu zadovoljene. Ovaj model prikazan je na slici 2.1.
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442651/15dd3e5a-f11a-11e4-8873-c2629efd7859.PNG" width="1000px"> 
</p>

###2.1. Projektni tim

U tablici 2.1.1 može se vidjeti popis članova tima koji sudjeluju u izradi ovog projekta te opis zadataka svakog člana tima. Tim se sastoji od 3 člana.
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442647/15dc21b4-f11a-11e4-86fd-f10e94aeb264.PNG" width="700px" height="700"> 
</p>


###2.2. Izrada plana u MS Project-u

Izrada plana u MS Project-u odnosi se na sve aktivnosti i resurse koji su korišteni da bi se neka aktivnosti izvršila. Ovdje se može vidjeti vremenski prikaz za svakog člana tima za koji dio projekta je bio zadužen , koliko je taj dio projekta trajao, odnosno koliko određeni član tima na tom zadatku radio. Slika 2.2.1. prikazuje popis svih aktivnosti potrebnih da bi se ovaj projekt izvršio. Ukupno trajanje ovih aktivnosti je 53,25 dana. Za svaku aktivnost osim trajanja prikazani su i resursi potrebni da bi se određena aktivnost izvršila.
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442646/15c53c4c-f11a-11e4-813e-3006f05f9516.PNG" width="1000px"> 
</p>

Da bi grafički vidjeli prikaz projekta služi nam gantogram. Pomoću njega možemo vidjeti koji su se zadatci izvršavali, od kad do kad su se izvodili i koji su resursi bili potrebni za njegovo izvođenje. Trajanje pojednih zadataka predstavlja duljina horizontalnih linija pri čemu linija na početku gantograma predstavlja vrijeme trajanja cjelokupnog projekta.
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442650/15dcf3d2-f11a-11e4-8b0d-b01df8aede4b.PNG" width="1000px"> 
</p>

Na slici 2.2.3. mogu se vidjeti zaduženja svakog člana tima.
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442652/15dd53a4-f11a-11e4-9b9c-51b81fe10b91.PNG" width="1000px"> 
</p>
###2.3 Proračun i budžet tima

Nakon određivanja svih aktivnosti i vremenskih rokova u kojem se te aktivnosti moraju izvršiti i definiranja zadataka za svakog člana tima potrebno je izračunati koliki je proračun za projekt. Microsoft Project alat nam omogućava izračunavanje približne vrijednosti našeg projekta na temelju utrošenih resursa, odnosno prema broju radnih sati te cijeni troška po radnom satu. Na temelju toga dobili smo podatak da je približna vrijednost našeg projekta 60.070,00 kn bez PDV-a. Kada dodamo PDV ukupna vrijednost projekta iznosi 75.087,50 kn.
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442662/5dca0996-f11a-11e4-9d3e-5120a17e5529.jpg" width="1000px"> 
</p>
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442648/15dc55bc-f11a-11e4-95d0-7bb2467df22d.PNG" width="1000px"> 
</p> 
 
 
###2.4. Ponuda naručitelju
<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442645/15aea856-f11a-11e4-969b-01e0340e97d1.PNG" width="1000px"> 
</p>

##3. Specifikacija sustava
###3.1. Opis problema

Mnoge rent-a-car tvrtke danas imaju svoje vlastite informacijske sustave, no oni ne rješavaju određene probleme. Primjerice, da bi tvrtka bolje poslovala potrebne su različite analize i izvještaji koji bi mogli ukazati na moguće nedostatke u poslovanju ili trenutnu situaciju u poslovanju. Većina ovakvih tvrtki ima u svojim informacijskim sustavima samo neke osnovne funkcionalnosti kao što su pregled vozila, rad sa vozilima, izdavanje računa, pregled zaposlenika. Glavni problem koji se javlja je da vlasnici nemogu često dobiti sve one analize koje žele na jednostavan način.  

###3.2. Opis rješenja

Ovim projektom želimo omogućiti vlasnicima rent-a-car poduzeća lakšu analizu poslovanja poduzeća, ali isto tako olakšati rad i zaposlenicima poduzeća. Vlasnik kao i zaposlenici bi u svakom trenutku mogli znati u kakvom su im stanju vozila, koja su dostupna i kada su dostupna, koja vozila su zauzeta ili rezevirana. Osim toga, neke od funkcionalnosti koje bismo uveli su analiza korištenja određenog vozila, analiza poslovanja u određenim vremenskim intervalima. Ova aplikacija će korisnicima omogućiti lakši, brži i efikasniji rad. Vlasnik bi sve potrebne informacije mogao dobiti na način da izgenerira izvještaje koji su mu potrebni te bi na temelju njih mogao dalje donositi odluke koje su bitne za njegovo daljnje poslovanje.

###3.3. Funkcionalnosti

Funkcionalnosti koje će naša aplikacija imati:  
• Prijava u sustav – postoje dvije vrste korisnika, vlasnici i zaposlenici  
• Unos, pregled, ažuriranje i brisanje podataka o zaposlenicima, smjeni, vozilima  
• Kreiranje i izdavanje računa  
• Rezerviranje vozila  
• Generiranje raznih izvještaja (o stanju vozila, o ukupnom prometu, o zaposlenicima, o vozilima)  
• Upravljanje ovlastima korisnika  
• Upozorenja o stanju vozila (potreban tehnički pregled, pregled kod automehaničara, potrebni popravci)  

###3.4. Korištene tehnologije

Tehnologije koje ćemo koristiti kod izrade našeg projekta:  
• SQLite  
• MS Visual Studio 2013  
• MySqlWorkBench  
• MS Project  
• MS Office  
• Git klijent i Github.com koricničko ime  
• Visual Paradigm  

##4. Opis dizajna sustava  

U nastavku tehničke dokumentacije projekta nalaze se dijagrami potrebni za daljnji razvoj sustava, a to su dijagram slučajeva korištenja, dijagrami aktivnosti te dijagram klasa.

###4.1. Dijagram slučajeva korištenja

U nastavku možemo vidjeti dijagram slučajeva korištenja (use case) koji se sastoji od:
*  Prijava u sustav (login)
*  Pregled kupaca
*  Uređivanje kupaca
*  Pregled automobila
*  Uređivanje automobila
*  Posudba (rezervacija)
*  Izrada računa
*  Odabir načina plaćanja
*  Generiranje izvještaja
 
Svaki zaposlenik da bi mogao koristiti aplikaciju mora se prvo prijaviti u sustav te ako je pronađen u bazi kao zaposlenik, omogućavaju mu se dodatne mogućnosti. Zaposlenik je u mogućnosti pregledavati automobile koje poduzeće posjeduje te dodati, izbrisati ili urediti postojeće u bazi. Isto tako, u mogućnosti je pregledati klijente te i za njih odabrati želi li dodati novog, izbrisati ili urediti postojećeg. Zatim može odobriti rezervaciju, odnosno, posudbu te na temelju njih izraditi račun za kojeg može odabrati način plaćanja (rate, kreditna kartica ili gotovina). Na kraju svega, može izraditi izvještaj pomoću na temelju ostalih funkcionalnosti.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7446342/8ecd9416-f1d5-11e4-90c3-bdd1762b85c0.PNG" width="1000px"> 
</p>

###4.2. Dijagrami aktivnosti
	
Na temelju dijagrama slučajeva korištenja napravili smo dijagrame aktivnosti koji prikazuju rad sustava.

####4.2.1. Logiranje u sustav

Nakon što se aplikacija pokrene prikazuje se forma za prijavu. U formi korisnik unosi podatke koji su potrebni za prijavu i koji se nakon toga šalju aplikaciji. Nakon toga potrebno je provjeriti da li se uneseni podaci nalaze u bazi podataka. Ukoliko ti korisnički podaci postoje u bazi korisniku se prikazuje odgovarajuća glavna forma aplikacije, ovisno o tome da li je korisnik zaposlenik ili vlasnik. Ako korisnički podaci ne postoje u bazi tada se ispisuje poruka o grešci.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442655/15f56dc2-f11a-11e4-92dc-095cbac1bb54.PNG" width="1500px"> 
</p>


####4.2.2. Iznajmljivanje vozila

Ako korisnik odabere opciju za iznajmljivanje vozila inicijalizira se forma za iznajmljivanje vozila. Ta forma se nakon toga prikazuje korisniku te on iz padajućeg izbornika odabire model automobila kojeg neka osoba želi iznajmiti, unosi podatke o toj osobi te vrijeme do kad do kad bi ta osoba iznajmila automobil. Tako ispunjena forme prenosi se aplikaciji koja nakon toga dohvaća podatke iz baze podataka te provjerava da li je taj automobil slobodan u terminu u kojem ga neka osoba želi iznajmiti. Ukoliko je automobil dostupan tada se u bazi zabilježi da je automobil iznajmljen te se vraća poruka o uspješnom iznajmljivanju vozila, dok se u suprotnom vraća poruka o grešci te se vrača korisniku forma za iznajmljivanje na ponovno popunjavanje. Ako korisnik želi odustati od ispunjavanja forme ili je automobil uspješno iznajmljen tada se korisniku prikazuje glavna forma i nakon toga se dealocira forma za iznajmljivanje vozila.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442649/15dca378-f11a-11e4-8331-2a244aaf9376.PNG" width="1500px"> 
</p>

####4.2.3. Rezervacija vozila

Rezervacija vozila u velikoj je mjeri slična i iznajmljivanju vozila. Ukoliko neka osoba želi rezervirati vozilo zaposlenik prvo mora odabrati opciju za rezervaciju vozila nakon čega se inicijalizira i prikazuje forma za rezervaciju. Nakon što zaposlenik unese podatke o osobi koja želi rezervirati vozilo, datumu rezervacije te odabere model automobila kojeg osoba želi rezervirati forma se šalje aplikaciji koja nakon toga u bazi podataka provjerava da li je navedeno vozilo dostupno u tom intervalu. Ukoliko nije ispisuje se pogreška o neuspjeloj rezervaciji, dok se u suprotnom prvo izvrši rezervacija te se obavijesti korisnika da je rezervacija uspjela. Poslije toga se korisnik vraća na glavnu formu te se dealocira forma za rezervaciju vozila.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442699/d0f1735e-f11b-11e4-98d9-9414bbf5bdf0.PNG" width="1500px"> 
</p>

####4.2.4. Kreiranje računa

Nakon što se otvori forma za kreiranje računa korisnik prvo unosi podatke o osobi koja je iznajmila automobil, zatim se unosi podatak o modelu automobila kojeg je ta osoba iznajmila te datum od kada te do kada je automobil bio iznajmljen. Tako popunjena forma prosljeđuje se aplikaciji koja nakon toga vrši upit na bazom podataka te množi cijenu iznajmljivanja određenog modela automobila sa vremenom u kojem je automobil bio iznajmljen. Nakon toga se prikazuje račun.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442654/15f4f2f2-f11a-11e4-936c-20c7f40f06f0.PNG" width="1500px"> 
</p>

#####4.2.5. Evidencija izvještaja

Nakon što korisnik odabere opciju za kreiranje izvještaja inicijalizira se i nakon toga prikazuje forma za evidenciju izvještaja. Korisnik tada sa padajućeg izbornika odabire jednu od mogućih opcija te se nakon toga forma prosljeđuje aplikaciji. Aplikacija tada izvršava upit nad bazom podataka te generira odgovarajući izvještaj i prikazuje ga korisniku. Nakon toga prikazuje se glavna forme i dealocira se forma za evidenciju izvještaja.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7442653/15f3da5c-f11a-11e4-857c-d04fd018cc1d.PNG" width="1500px"> 
</p>

###4.3. Dijagram klasa

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11485621/7446720/169665b0-f1e2-11e4-9cb0-6c629a543649.jpg" > 
</p>

Dijagram klasa će se mijenjati tokom izrada aplikacije, pa on nije kompletan. Pokazuje koje klase ćemo koristiti i koje metode unutar klasa za kreaciju iznajmljivanja automobila. Dijagram klasa se sastoji od 7 klasa i unutar kojih je upisan svaki od atributa i metoda koji su činitelji te klase. Glavna klasa koja povezuje sve ostale klase, je klasa Racun. 

###4.4. ERA model

Na slijedećoj slici možemo vidjeti ERA model naše Rent-a-Car aplikacije. Možemo vidjeti njenih 7 entiteta, veze među njima te njihove atribute.
Pohranjivat ćemo informacije o klijentima te automobilima, koje ćemo zatim rasporediti u 3 tipa, sportske, terence i osobne. Klijenti rezerviraju, odnosno, posuđuju automobile gdje unosimo vrijeme od kada do kada je rezervirano, odnosno, posuđeno. Sve to evindentira zaposlenik koji u koji kreira račun i stavke računa (u slučaju da je klijent posudio više od jednog automobila), da bismo nakraju na temelju svega toga mogli lakše voditi evidenciju i statistiku uspješnosti aplikacije.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/11446401/7446341/8ec95554-f1d5-11e4-91ad-87fcddae5b27.jpg" width="1000px"> 
</p>
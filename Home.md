# Analiza i specifikacija zahtjeva - softver za upravljanje radnim nalozima
 Kolegij: Programsko inženjerstvo

 Akademska godina: 2

 Autor: Adrian Stančić

 Datum: 19.3.2026.


## 1. Uvod

   ### 1.1 Svrha
          Svrha ovog dokumenta je analizirati i definirati zahtjeve za softver za upravljanje radnim nalozima. Dokument je namijenjen informatičarima koji prema zahtjevima trebaju izraditi softver za upravljanje radnim nalozima.

  ### 1.2 Opseg
          Softversko rješenje će se upotrebljavati u firmi za servisiranje veš mašina. Naziv softvera bit će URNA. Softver URNA omogućit će da se nakon unesenih podataka automatski izradi radni nalog. Također bit će omogućena prijava u sustav za voditelja. Voditelj će moći u softveru upravljati korisnicima i podacima vezanim uz radne naloge. Softver URNA ĆE serviseru omogućiti da može vidjeti svoje radne naloge i filtrirati ih. U softveru će svakom radnom nalogu biti dodijeljen status.

  ### 1.3 Definicije, akronimi, skraćenice
          URNA - naziv za softver za upravljanje radnim nalozima
            Radni nalog - dokument koji opisuje servis
            Serviser - zaposlenik koji obavlja servis veš mašina
            Voditelj - osoba koja upravlja zaposlenicima i sustavom
            Fakturiranje - proces izdavanja računa.

  ### 1.4 Reference
           Radni nalog firme.
  ### 1.5 Struktura dokumenta
          U dokumentu se nalazi opći opis problema i sustava, te funkcionalne i nefunkcionalne zahtjeve. 
## 2. Općeniti opis

   ### 2.1 Perspektiva proizvoda
           Softver URNA je samostalno novo softversko rješenje koje zamjenjuje ručni proces upravljanja radnim nalozima. Softver je koristi bazu podataka firme.

   ### 2.2 Funkcije proizvoda
           Softver URNA sadržavati će sljedeće funkcije: 
               - Prijava u sustav za voditelja i servisera
               - Upravljanje korisnicima
               - Upravljanje dijelovima i vozilima
               -  Filtriranje naloga 
               -  Fakturiranje
               -  Pregled statistike
   ### 2.3 Karakteristike korisnika
           Korisnici softverskog rješenja biti će voditelji i serviseri. Serviseri imaju osnovnu tehničku pismenost, koriste sustav svakodnevno, te imaju manju razinu obrazovanja od voditelja. Voditelj je napredniji korisnik, svakodnevno koristi sustav, upravlja sustav, ima napredniju tehničku pismenost i ima veću razinu obrazovanja od voditelja. 
   ### 2.4 Ograničenja
          Ograničenja za korisnike biti će implementirane na način da svaki korisnik, serviser ili voditelj, ima svoje podatke za prijavu. Prvi voditelj bit će kreiran od strane softvera, te će on moći dalje dodavati nove korisnike. Softver URNA zaštiti će podatke korisnika i biti usklađen za GDPR -om. S obzirom na problemsku domenu i softversko rješenje, nisu predviđena nikakva dodatna ograničenja. Softver nema problema sa korištenjem baze podataka firme, nije direktno povezan s nekim drugim sustavom, te se ne radi o kritičnoj domeni. 
  ### 2.5 Pretpostavke i ovisnosti
         Softversko rješenje je rađeno prema zahtjevima tako da zamjeni i ubrza fizički proces. Unaprijed su definirane sve informacije i zahtjevi, te se ne predviđa izvanredna promjena zahtjeva i tehnologije tijekom izrade softvera. 
  ### 2.6 Ostalo
         Svi aspekti problemske domene su opisani. 

## Funkcionalni zahtjevi

   ### Zahtjev 1
       Identifikator: FZ1
       Zahtjev: Sustav će omogućiti prijavu korisnika u sustav
       Obrazloženje: Da bi korisnici ušli u sustav bit će im potrebni podaci za prijavu. Svaki korisnik će imati svoje podatke za prijavu koje će unositi prilikom ulaska u sustav. Tako će se spriječiti vidljivost podataka od neovlaštenih osoba.
       Način provjere: U slučaju kada korisnik unese točne podatke za prijavu, rezultat je uspješna prijava. U slučaju kada korisnik unese netočne podatke za prijavu, rezultat je neuspješna prijava. 
       Prioritet(1-6):1
       Izvor: Firma za servisiranje veš mašina

   ### Zahtjev 2
       Identifikator: FZ2
       Zahtjev: Sustav će omogućiti da se radni nalog automatski generira nakon unesenih podataka 
       Obrazloženje: U sustavu će korisnik prvo ispuniti sve potrebne podatke koji idu u radni nalog, te će sustav automatski napraviti radni nalog prema unesenim podacima.
       Način provjere: U slučaju da korisnik unese sve podatke potrebne za radni nalog, rezultat će biti uspješno kreiran radni nalog. U slučaju da korisnik ne unese neke podatke koji su potrebni za radni nalog, rezultat će biti neuspješno kreiran radni nalog.
       Prioritet(1-6):1
       Izvor: Firma za servisiranje veš mašina
       Skica:
<img width="1152" height="778" alt="veš maišneee" src="https://github.com/user-attachments/assets/b258b6ba-fb39-4688-9833-86fd0877c1e9" />
<img width="1152" height="752" alt="mašinaaa" src="https://github.com/user-attachments/assets/6e113252-2e6f-4602-abab-14035d0bdaa2" />




### Zahtjev 3
       Identifikator: FZ3
       Zahtjev: Sustav će omogućiti serviseru prikaz svih radnih naloga koji su mu dodijeljeni od strane voditelja
       Obrazloženje: Nakon što voditelj napravi radne naloge, dodjeljuje ih serviserima. Serviser nakon ulaska u softver može vidjeti sve radne naloge koji su mu dodijeljeni.
       Način provjere: Kada serviser uđe u softver, može vidjeti samo radne naloge koji su njemu dodijeljeni. Ukoliko vidi naloge koji su dodijeljeni drugim serviserima, rezultat je greška u softveru.
       Prioritet(1-6):2
       Izvor: Firma za servisiranje veš mašina

### Zahtjev 4
       Identifikator: FZ4 
       Zahtjev: Sustav će omogućiti voditelju upravljanje korisnicima
       Obrazloženje: Nakon izgradnje softvera biti će kreiran jedan korisnički račun voditelja. Tom korisniku će biti omogućeno upravljanje ostalim korisnicima, odnosno dodavanje i brisanje korisnika.
       Način provjere: U slučaju dodavanja novog korisnika, voditelj mora ispuniti neke podatke za tog korisnika. Ukoliko su svi potrebni podaci ispunjeni rezultat je uspješno dodan korisnik. Ukoliko nisu svi potrebni podaci ispunjeni, rezultat je neuspješno dodan korisnik
       Prioritet(1-6):2
       Izvor: Firma za servisiranje veš mašina

### Zahtjev 5
       Identifikator: FZ5
       Zahtjev: Sustav će omogućiti prikaz statistike vezane uz radne naloge
       Obrazloženje: Sustav će omogućiti da se vide neki statistički podaci vezanu uz radne naloge kao što su broj izdanih radnih naloga, statusi naloga, broj servisera i slično.
       Način provjere: U slučaju da korisnik želi vidjeti statističke podatke i tijekom provjere prikazuju mu se netočni podaci, rezultat je greška statističkog prikaza. U slučaju da mu se tijekom provjere prikazuju točni podaci, rezultati je uspješni statistički prikaz.
       Prioritet(1-6):6
       Izvor: Firma za servisiranje veš mašina

### Zahtjev 6
       Identifikator: FZ6
       Zahtjev: Sustav će omogućiti fakturiranje radnih naloga
       Obrazloženje: Korisnik u sustavu može vidjeti sve radne naloge spremne za fakturiranje, te može pokrenuti fakturiranje i ispuniti podatke potrebne za taj proces.
       Način provjere: U slučaju da korisnik unese sve potrebne podatke uspješno se pokreće fakturiranje. U slučaju da korisnik ne unese neke potrebne podatke, rezultati je neuspješno fakturiranje. 
       Prioritet(1-6):3
       Izvor: Firma za servisiranje veš mašina

### Zahtjev 7
       Identifikator: FZ7
       Zahtjev: Sustav će omogućiti prikaz izvještaja i popis radnih naloga.
       Obrazloženje: Sustav mora omogućiti popis radnih naloga, te prikaz izvještaja za radne naloge koji su prema statusu završeni. 
       Način provjere: Ukoliko korisnik može vidjeti prikaz izvještaja za radni nalog koji nije prema statusu završeni, rezultat je neuspješan prikaz izvještaja. U slučaju da korisnik prikaz izvještaja može vidjeti samo za radne naloge koji su po statusu završeni, rezultat je uspješan prikaz izvještaja
       Prioritet(1-6):5
       Izvor: Firma za servisiranje veš mašina
       Skica:
<img width="953" height="740" alt="image" src="https://github.com/user-attachments/assets/0c34aa0e-3777-4dad-9e4a-684540c13de2" />

### Zahtjev 8
       Identifikator: FZ8
       Zahtjev: Sustav će omogućiti upravljanje kataloškim podacima
       Obrazloženje: Sustav će omogućiti voditelju upravljanje kataloškim podacima kao što su dijelovi veš mašine i službena vozila. Voditelj će te podatke moći dodavati, mijenjati i brisati.
       Način provjere: U slučaju da voditelj tijekom mijenjanja nekih podataka ne spremi promjene, podaci se neće promijeniti. U slučaju da nakon mijenjanja voditelj spremi podatke, rezultat će biti uspješna promjena podataka.
       Prioritet(1-6):5
       Izvor: Firma za servisiranje veš mašina

   ### 3.1 Dinamika realizacije zahtijeva
           Svi navedeni zahtjevi će biti realizirani u prvoj verziji softvera. Ukoliko korisnik da neke nove zahtjeve, ti zahtjevi biti će ugrađeni u novoj verziji softvera URNA. Također se u novoj verziji može unaprijediti prikaz izvještaja ili statistički prikaz podataka.


## 4. Nefunkcionalni zahtjevi

   ### 4.1 Izgled softvera
           S obzirom da je softver namijenjen u poslovne svrhe, te da ga ljudi s različitim tehnološkim znanjem moraju razumjeti i savladati, izgled softvera biti će formalan, jednostavan za korištenje i praktičan. Bez nepotrebnih boja i animacija.

   ### 4.2 Upotrebljivost softvera
           Softver URNA je namijenjen ljudima s različitim tehnološkim znanje stoga treba biti jednostavan za korištenje, te mora zahtijevati minimalnu obuku za korištenje samog softverskog rješenja. Korisnik voditelj ima više mogućnosti, no ima i više tehnološkog znanja, te bi softver bio lako korišten od strane takvih korisnika uz također minimalnu obuku. 

   ### 4.3 Performanse softvera
           Softver mora ima dovoljan kapacitet pohrane za velik broj radnih naloga, također mora brzo učitavati podatke kako bi korisnici mogli brže vidjeti podatke, te dalje upravljati softverom. Sustav će biti dostupan za korištenje na raznim računalima. 

   ### 4.4 Izvođenje softvera i okruženje
           Softver će preuzimati podatke iz baze podataka firme. Osim toga nema nekih posebnih zahtjeva koji uključuju okruženje u kojim se softver koristi.

   ### 4.5 Sigurnost i privatnost
           Korisnici će imati svoje podatke za prijavu, te će se tako zaštiti podaci od neovlaštenih osoba. Također će softver biti usklađen sa GDPR-om što dodatno naglašava sigurnost i privatnost podataka korisnika i firme. 

   ### 4.6 Ostalo
           Svi zahtjevi su navedeni i opisani.

## Skica
<img width="953" height="740" alt="image" src="https://github.com/user-attachments/assets/2b97b742-4128-4adb-8354-0a1203a3f5ea" />
<img width="937" height="746" alt="image" src="https://github.com/user-attachments/assets/11371bfb-eb22-40b5-b34b-8d96f4607898" />
<img width="939" height="746" alt="image" src="https://github.com/user-attachments/assets/ab125be8-d91c-416a-94e4-529080de88be" />
<img width="1152" height="778" alt="veš maišneee" src="https://github.com/user-attachments/assets/9e994e15-16c1-4f24-b852-37db2247093e" />
<img width="1152" height="752" alt="mašinaaa" src="https://github.com/user-attachments/assets/f35ab654-d8d5-4ea3-83d0-3c704fe541b8" />


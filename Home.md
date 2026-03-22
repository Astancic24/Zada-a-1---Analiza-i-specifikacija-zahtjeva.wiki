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
       Obrazloženje: Sustav će imati već kreiran jedan korisnički račun voditelja. Taj voditelj će moći dalje dodavati korisnike. Svaki korisnik će imati podatke za prijavu. 
       Način provjere: U slučaju kada korisnik unese točne podatke za prijavu, rezultat je uspješna prijava. U slučaju kada korisnik unese netočne podatke za prijavu, rezultat je neuspješna prijava. 
       Prioritet(1-6):1
       Izvor: Firma za servisiranje veš mašina

   ### Zahtjev 2
       Identifikator: FZ2
       Zahtjev: 
       Obrazloženje:
       Način provjere: 
       Prioritet(1-6):
       Izvor: 
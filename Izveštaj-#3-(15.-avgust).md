Klijent:
- za ovaj izveštaj dorađen formular za registraciju, potvrdu, prijavu
  - sprečeno manično kliktanje dugmadi pre obrade prethodnog zahteva
  - rešeno to što kutijice prethodno nisu bile dobro centrirane
  - podaci se sada šalju na server kroz odgovarajuće HTTP zahteve
  - greške su obrađene pomoću presretača (interfejs HttpInterceptor)
  - sva obaveštenja prikazuju se preko modala, i to tačno jednog
  - klikom na katance je moguće promeniti vidljivost lozinke/koda
  - stilizovano čekanje na odgovor pomoću rotirajuće ikonice
- sav vanilla JS kod i HTML u glavnoj komponenti u potpunosti angularizovan
- svaka nepoznata ruta sada je preusmerena na početnu stranicu
- dodatno refaktorisan kog početne stranice, u zavisnosti od statusa prijave
  - podela na dve komponente: formular pre prijave, drugi prozor nakon nje
  - zasad se prikazuje zaglavlje sa logotipom, poljem za pretragu i podešavanja
- za naredni izveštaj je u planu produbljivanje komunikacije sa serverom

Server:
- za ovaj izveštaj detaljno rešeni registracija, potvrda, prijava
  - prijava generiše JWT žeton za autentifikaciju i šalje ga kroz kolačić
  - bez kolačića nije moguće pristupiti zaštićenim putanjama (401 Unauthorized)
  - testni RSA ključevi su pohranjeni na repozitorijumu
  - registracija generiše authcode i šalje ga korisniku na mejl
  - kredencijali testnog mejla (ProtonMail) nisu pohranjeni
  - lozinke i potvrdni kodovi se skladište heširani, ako neko provali u bazu
- rešene i aktivnosti na rutama namenjenim prijavljenim korisnicima
  - dohvatanje svakog ili nekog konkretnog korisnika
  - ažuriranje podataka na svom nalogu ili njegovo brisanje
  - praćenje korisnika (neredundantno čuvanje spiska praćenih)
  - postavljanje, dohvatanje i brisanje objava i komentara
  - fje srednjeg sloja shema brinu se o kaskadnim zavisnostima
  - na primer, uz objavu se briše svaki komentar na njoj
  - isto se uz korisnika briše svaka njegova objava i komentar
  - specijalno, obrisani korisnik nestaje iz liste praćenja ostalih
- sada su svi serverski skriptovi eksplicitno strogi ('use strict')
- GET na korenu putanju vraća API kroz zanimljivi HTML umesto dosadni JSON
  - EJS šablon se popunjava podacima na osnovu mape API-ja
- popravljeno prethodno nepravilno rukovanje greškama (falio je jedan argument)
- zasad se aktivnost osvežava svakom akcijom, ali to možda kasnije bude izmenjeno
- za naredni izveštaj je u planu dodati nešto ako treba, ali moguće i da je ovo sve

Baza:
- za ovaj izveštaj prvo dorađeni skriptovi za uvoz/izvoz
- dodata kolekcija prijava na čekanju (korisnici pre potvrde)
- dodata kolekcija aktivnih korisnika sa vremenom poslednje aktivnosti
  - ovime je, pored implicitne nakon 30min, omogućena i eksplicitna odjava
- korisnik proširen imenom za prikaz, opisom, avatarom i spiskom praćenja
- nad svakom kolekcijom napravljeni odgovarajući indeksi
  - jedinstveni (unique) nad poljima poput alasa
  - uređujući (sortirajući) nad poljima poput datuma
  - složeni (kompozitni) nad objavom i datumom komentara
  - vremenski (time-to-live, TTL) nad datumom registracije
- baza replicirana, čime je raspodeljena na tri čvora
  - postoji redundantnost, te veći odziv i dostupnost podataka
  - rad sa glavnom (primarnom) kopijom, dok su ostale rezervne
  - distribuirane transakcije se poništavaju u slučaju greške
- okidači nad shemama (kaskadne zavisnosti) već su objašnjeni kod servera
- za naredni izveštaj je u planu izmena shema po potrebi

Snimci ekrana:

![report3](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report3_1.png)
![report3](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report3_2.png)
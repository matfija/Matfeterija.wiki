Napomena:
- ovde je faktički gotov projekat, sve je kompletirano i u potpunosti funkcionalno
- po dogovoru sa asistentkinjom, možda Teodora kasnije nešto doradi ili kako već
- zasad je ona inicijalizovala projekat, što se može videti iz komitova

Klijent:
- za ovaj izveštaj urađen je ogroman posao na klijentu
- refaktorisan kod, podeljen na sitno gradirane komponente
- modal izdvojen u zasebnu komponentu
  - status aktivnosti [(prikaziModal)] dvostruko povezan sa roditeljskim komponentama
- izdvojeni i promena vidljivosti, dohvatanje grešaka i rutiranje kao servisi usluga
- napravljeni servisi podataka za komunikaciju sa serverom i čuvanje odgovora
- zaglavlje popunjeno menijem za pretragu korisnika i odjavu
  - pretraga je u realnom vremenu i zasnovana na regularnim izrazima
  - izvedena klasa koja opisuje pravilno escapeovane regexe
- telo početne strane popunjeno raznim zanimljivostima
  - spisak aktivnih korisnika (Active iz baze)
  - formular za slanje objave i izlistane same objave
  - opcije za filtriranje objava (nekoliko pajpova)
  - filtriranje po temama odrađeno uz pomoćnu biblioteku
  - svi relevantni podaci ažuriraju se automatski jednom po minuti
  - ažuriraju se i pri svakoj akciji, npr. dodavanju objave
  - ovime se prevazilazi činjenica da je HTTP protokol bez stanja
  - da nije predmet posvećen vebu, koristili bismo TCP sokete
- napravljena stranica sa podešavanjima korisnika
  - ruta zaštićena autorizacionim servisom preko canActivate
  - promena lozinke, avatara, imena za prikaz, opisa, brisanje naloga
- napravljena profilna stranica za gledanje drugih korisnika
  - mogućnost čitanja njihovih podataka, objava i praćenja
  - opcije za filtriranje nameštene tako da se prikazuju baš objave tog korisnika
  - ovom prilikom smišljena kreativna automatska odjava pretplate, kao naš async
  - kroz ovu stranicu je moguće videti i svoje objave i statistike
- napravljena stranica za gledanje neke konkretne objave
  - ovde ju je moguće komentarisati i videti druge komentare
  - komentari se izlistavaju i isto se mogu filtrirati (pajpovi su generički)
  - i objave i komentare je moguće lajkovati i povući lajk
- ujednačeno formatiranje HTML-a i pojednostavljeno rutiranje

Server:
- za ovaj izveštaj je server dorađen prema primećenim potrebama
- povećana gornja granica zahteva na 10 MB sa prethodnih 100 kB
- odustajanje od sigurnih (secure) kolačića jer nemamo HTTPS
- omogućeno skladištenje avatara kao datoteke na serveru
  - za ove potrebe napravljena cela nova ruta i dodata u API
  - string u bazi je samo link na koji treba poslati GET zahtev
  - naziv slike je slučajno generisan, kako keširanje pregledača ne bi pravilo problem
- korisnici se dohvataju po imenu na Alasu umesto identifikatoru
  - ovo olakšava posao, razumljivije je, a ne ugrožava jedinstvenost
- reference (strani ključevi) sada se populišu kada se šalje odgovor
  - usput se uz objavu šalju i svi komentari na njoj, radi izlistavanja
- omogućeno lajkovanje i dislajkovanje objava kroz PATCH zahteve
- smanjena mogućnost zloupotrebe potencijalno ukradenih kolačića
  - prihvataju se samo oni najviše minut stariji od poslednje aktivnosti

Baza:
- za ovaj izveštaj prvo izvezena baza za demonstraciju
- dorađeno rukovanje kaskadnim zavisnostima preko okidača
  - uz korisnika se sada briše i njegov avatar
- uz praćene se sada čuvaju i pratioci svakog korisnika
  - redundantnost zarad lakšeg dohvatanja
  - prednost kod nerelacionih i distribuiranih baza (MongoDB je primer oba)
- shema objave i komentara proširena spiskom lajkova
- shema objave proširena spiskom tema i brojem komentara
- shema korisnika sada ne vraća podrazumevano lozinke korisnika, iako su heširane
  - lozinku specijalno zahteva server metodom select onda kad je to potrebno

Snimci ekrana:

![report4](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report4_1.png)
![report4](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report4_2.png)
![report4](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report4_3.png)
![report4](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report4_4.png)
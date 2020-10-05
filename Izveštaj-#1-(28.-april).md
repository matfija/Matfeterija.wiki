Napomena:
- ovo je početna verzija projekta, pa nije bilo posebnih planova za kasnije

Klijent:
- prikazuje polje za unos imena, polje za unos poruke i dugme za slanje
- prikazuje sve poruke koje su trenutno u bazi
  - koristi fetch API za komunikaciju sa serverom
  - dinamički pravi HTML elemente i lepi ih na dokument
- nakon što korisnik pošalje novu poruku, ona se odmah prikazuje ispod
  - prikaz je hronološki, najskorija se prikazuje prva
  - i ovde se koristi fetch API za slanje i dohvatanje podataka
- sav dosadašnji kod je vanilla JavaScript, bez ikakvih zavisnosti

Server:
- čuva nove poruke u bazu i šalje klijentu one koje postoje u bazi za prikaz
- koristi Node, kao i modul Express za komforniju obradu zahteva
- rešava probleme sa CORS-om pomoću dodatne biblioteke

Baza:
- čuva objekte oblika {ime: String, poruka: String, vreme_slanja: Date}
- koristi Monk za skladištenje nestrukturiranih podataka u Mongo bazu

Snimak ekrana:

![report1](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report1.png)
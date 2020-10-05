Klijent:
- za ovaj izveštaj osmišljen formular za registraciju, potvrdu, prijavu
  - dizajn u duhu novog (ovogodišnjeg) vizuelnog indentiteta fakulteta
  - CSS3 (flip card), Bootstrap 4 (modal) i druge (fade in) animacije
  - opsežna validacija unosa na nivou Angulara (reaktivni formular)
- prethodna verzija klijenta zasad uklopljena u novu kao soba za goste
- sav nov kod je TypeScript/Angular, uklopljen sa ranijim vanilla JS
- za naredni izveštaj je u planu rad na ostalim komponentama

Server:
- za ovaj izveštaj prvo osmišljen REST (onako) API
  - rad sa korisnicima, objavama i komentarima
  - zasad svaki zahtev vraća 200 OK, ali vraća i tip
- postavljanje servera, rutiranje, obrada grešaka i ostali šabloni
- prethodna verzija zasad uklopljena na nezavisnoj ruti
- za naredni izveštaj je u planu tačno odgovaranje na zahteve

Baza:
- za ovaj izveštaj modelovane kolekcije Mongoose shemama
  - kolekcije korisnika, njihovih objava i komentara na objavama
- pripremljeni shell skriptovi za uvoz/izvoz podataka
- prethodna verzija zasad uklopljena u novu kao nezavisna kolekcija
- za naredni izveštaj je u planu dorada shema po potrebi

Snimak ekrana:

![report2](https://raw.githubusercontent.com/matfija/Matfeterija/master/screenshots/report2.gif)
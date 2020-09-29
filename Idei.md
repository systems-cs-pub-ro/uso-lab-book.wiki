# Idei

Aici colectăm idei pentru această carte.

## Scenarii utile

### Creare GIF animat

Dacă vreți să creați un GIF din mai multe PNG-uri (cred că merge și cu alt format de poze) puteți folosi [`convert`](https://www.imagemagick.org/script/download.php). E și pe Ubuntu și pe MacOS.

Eu inițial făceam cu [Giphy](http://giphy.com), dar nu păstrează dimensiunea inițială a pozelor, GIF-ul devenea prea mic și opțiunea scale (din rst) îl făcea foarte neclar.

Exemplu de folosire
```
convert -delay 100 -loop 10 *.png output.gif
```
Mie mi se pare decent acest delay de 100 (hai până la un 120), dar evident depinde de caz.

### Creare film din imagine

Util pentru un banner într-un video.

### Făcut background transparent pentru o imagine

Adică să nu fie alb, ci să fie transparent.
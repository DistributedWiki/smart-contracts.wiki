Wikipedia - IPFS + blockchain

Aktorzy:
* Zwykły użytkownik (wygoda - strona internetowa, małe obicążenie klienta)
* Użytkownik aktywny - full node (edytor, głosujący) 
* IPFS

Use case:
* Zwykły użytkownik:
  * wyszukanie interesującego artykułu
  * pobranie/podgląd treści artykułu
  * wyświetlenie historii edycji(co, kiedy i przez kogo)
* Użytkownik aktywny:
  * to samo co zwykły
  * tworzenie nowych artykułów
  * edycja istniejących artykułów
  * głosowanie/recenzja (głosowanie nad fragmentami ?)nowych artykułów
* IPFS:
  * zwracanie danych
  * tworzenie danych

Funkcje systemu:
* autoryzacja po adresie
* dywidenda za udział w rozwoju artykułu (edycja/utworzenie, głosowanie)
* przechowywanie najnowszej/prawidłowej wersji artykułów
* Strona główna przechowywana na ipfs (https://github.com/ipfs/js-ipfs ???) - który jest entry pointem do całego systemu - api do prozoumiewania sie z blockchainem i ipfs 

TODO - mechanizm głosowania:
* propozycja musi być forkiem najlepszego
* premia za czas jako najlepszy
* okres na głosowanie
* propozyja pojawiająca się podczas głosowania przechodzi do nowego cyklu
* głosy = waluta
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
* dywidenda za udział w rozwoju artykułu (edycja/utworzenie, głosowanie) - tylko dla full node'ów
* przechowywanie najnowszej/prawidłowej wersji artykułów
* Strona główna przechowywana na ipfs (https://github.com/ipfs/js-ipfs ???) - który jest entry pointem do całego systemu - api do prozoumiewania sie z blockchainem i ipfs 



Mechanizm głosowania:
* 1
  * propozycja musi być forkiem najlepszego
  * premia za czas jako najlepszy
  * okres na głosowanie
  * propozyja pojawiająca się podczas głosowania przechodzi do nowego cyklu
  * głosy = waluta
  * korzystny dla obu stron system ekonomiczny - todo (opłacalność tworzenia i głosowania)
* 2
  * proof of stake - stawianie tokenów/waluty na artykuł - wygrywa artykuł z największym kapitałem

Dane przechowywane w smart konktrakcie:
* Smart kontrakt artykułu:
  * Najlepsza/wiodąca wersja
  * Propozycje zmian
  * Historia zmian artykułu (kto, kiedy, co)
  * Procent zmian dokonanych przez kolejnych edytorów
* Top level smart kontrakt:
  * Key-Value storage - Tytuł : adres smart kontraktu
  * Strona główna - entry point do IPFS (adres IPFS)

Tokeny:
* Potrzebne aby stworzyć artykuł 
* Nagroda za zaakceptowany artykuł (jednorazowa vs dożywotnia (dopóki artykuł jest najlepszy) dywidenda - zachęca do utrzymania sieci)
* 
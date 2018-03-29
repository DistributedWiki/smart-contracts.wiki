* Analiza technologii blockchain
  * Opis co to jest blockchain
  * Algorytmy konsensusu(Proof-of-Work, Proof-of-Stake,...)
  * Nowoczesne konsensusy(Algorand)
  * Prywatne vs publiczne blockchainy
  * Rewolucja smart contractów

* Przegląd istniejących rozwiązań opartych o blockchain (np. kryptowaluty, platformy smart contractów)
  * Przegląd kryptowalut pod względem popularności, konsensusu
  * Przykłady prywatnych i publicznych
  * Drogi stworzenia własnego blockchaina, frameworki

* Implementacja systemu opartego o wybraną koncepcję
  * Stworzenie sieci opartej na kubernetes/docker
  * Wykorzystanie Ethereum i solidity do stworzenia sieci - dla dostawców i odbiorców jakichś produktów, np. wykrycie przez czujnik u odbiorcy przybycia towaru powoduje wysłanie pieniedzy do dostawcy
  * Aplikacja kliencka ??? monitorowanie stanu ???

* Przeprowadzenie symulacji działania systemu
  * Pokaz prawidłowego działania(wykorzystanie systemu)
  * Przeprowadzenie różnych scenariuszy ataku (udanych - np. 51% i nie)


## Trading system project
* opcja awaryjna
* Symulacja procesu produkcyjnego(jawne)
* Trigger u każdej z placówek przy przyjściu części
* U każdej z firm smart contract na przyjscie towaru i wyslanie kasy
#### Node functions
* ???

## Kuriery i klienci
* Kurier pełni role escrow'a w przesłaniu przesyłki i kasy
* informacja o cenie jest w kontrakcie

## Futurystyczne paczkomaty


## DNS
* Rozproszony DNS + zarządzanie domenami, rejestracja domen/nazw za opłatą
* Opłata za rejestrację domeny -> płatność za storage, czytanie z blockchaina darmowe
* Sprzedawanie możliwości korzystania z poddomen przez właścicieli domen
* Możliwość rejestracji stron w domenie tylko przez właściciela domeny
* Plusy wobec tradycyjnego rozwiązania: odporne na ataki (DNS cache poisoning, DDos)
* https://ens.domains/
* Problemy:
** Pełna historia (po zmianie ip strony, stare ip dalej widoczne w blockchaine) - Problem?
** Koszt rejestracji każdej strony w domenie (opłata za storage)

## Global Mesh (Internet Sharing on Blockchain)
* Wprowadzenie globalnego taniego internetu na świecie
* System dzielenia się internetem podzielony na nody i użytkowników
* Użytkownicy płacą GM(hipotetyczna nazwa coina) właścicielowi node'a za dostęp do internetu
* Właściciel noda ustala w kontrakcie cenę za czasowe użytkowanie internetu(o określonej jakości)
* Jakość noda jest jawna i zapisana w kontrakcie, jakość określa dedykowane urządzenie IoT
* Ekonomia tokenów GM jako środek płatniczy za internet
* Tokeny są wykopane przy bloku genesis, nigdy nie powstaną nowe tokeny
* Informacje geolokalizacyjne na temat nodów są przechowywane na blockchainie
* Informacje o jakości, stabilności(?) i cenie internetu dzielonego przez node są przechowywane na blockchainie
* Strona ze statusem globalnej sieci z fancy modelem ziemi(!) :D
* W razie utracenia połączenia z internetem(przez dedykowany, zaufany router) w czasie określonym w kontrakcie 
  częściowa opłata jest zwracana do użytkownika, a on zostaje wypisany z kontraktu
* Możliwe problemy:
** Fałszowanie jakości łącza w urządzeniu IoT(system raportowania oszustw i banowanie adresów takich nodów?)
** Arbitralne ceny udostępnianego internetu(potrzebna regulacja cen? czy zaufanie zasadom popytu i podaży?)
** Potrzeba inwestycji w dedykowany sprzęt IoT(w kontrakcie przechowywane będą hashe MAC adresów kart sieciowych,
   kontrakt w dowolnej chwili edytować może właściciel noda, więc dedykowany router może służyć jako zwykłe urządzenie
   WiFi dla domowników)
   
   
## Wiki on ERC-20 + IPFS
* prawa dostepu
* konsensus wersji wiodącej artykułu(głosowanie na najlepszy fork)
* historia edycji(te forki)
* portfel = uzytkownik
* ekonomia(nagroda za stworzenie + dywidenda za wkład)
* proof-of-stake(stawianie kasy na artykul, zwyciezcy otrzymuja zwrot+rowny podzial z kasy tych co glosowali na inny artykul)
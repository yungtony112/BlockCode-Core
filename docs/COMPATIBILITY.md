# Zgodność wersji

## Minecraft i Skript

Skrypt jest przeznaczony dla **Minecraft 1.21.4 i nowszych**. Minimalny Skript to **2.10** - to pierwsza
wersja, która zna 1.21.4. Składnia każdej linii została sprawdzona pod Skript **2.10** i **2.17**, czyli
na obu krańcach tego zakresu.

 Twój serwer | Skript | MongoSK | Adapter |

 1.21.4 – 1.21.x | 2.10 – 2.17 | 2.x (ostatni: 2.4.1) | `mongosk-2x` 
 26.1 i nowszy | 2.15 – 2.17 | 3.x (Java 25) | `mongosk-3x` 

MongoSK 3.x nie uruchomi się na 1.21.x, a MongoSK 2.4.1 jest ostatnim wydaniem dla tych wersji –
dlatego na 1.21.4 wybierasz adapter `mongosk-2x`.

## Zgodność z wersjami MongoSK

Składnia MongoSK jest wspólna dla wszystkich wersji 2.0.0 – 3.x **poza jedną rzeczą: odczytem dokumentów**.

| Operacja | MongoSK 2.0.0 – 2.5.0 | MongoSK 3.0.0+ |

 Klient / baza / kolekcja | `a new mongo client with connection string`, `mongo database named`, `mongo collection named` | to samo 
 Zapytanie, filtr, sortowanie, limit | `a new mongo query`, `a new mongo filter where field ... is ...`, `mongo descending sort by field`, `mongo limit of` | to samo 
 Dokument i pola | `a new mongo document`, `mongo value ... of`, `mongo list ... of` | to samo
 Zapis | `insert / update / remove mongo document ... collection ...` | to samo 
 **Odczyt** | `first mongo document of query`, `all mongo documents of query` (blokuje wątek serwera) | `execute mongo query ... and store the result(s) in ...` (nie blokuje) 
 Błędy | brak | `last mongo error` 

Dlatego repozytorium ma dwa adaptery generowane z jednego szablonu – różnią się wyłącznie liniami odczytu
(i sprawdzaniem `last mongo error` w wersji 3.x):

- `scripts/database/mongosk-2x/` – MongoSK **2.0.0 – 2.5.0**
- `scripts/database/mongosk-3x/` – MongoSK **3.0.0 i nowszy**

## Dlaczego funkcje bazy nic nie zwracają

W MongoSK 3.x zapytanie zawiesza skrypt (jak `wait`), a wywołujący nie czeka na funkcję.
Funkcja z `return` po zapytaniu nie wczyta się w ogóle. Dlatego wszystkie funkcje adaptera
zapisują wyniki w pamięci (`{-bc::...}`) lub same wysyłają komunikaty do gracza.

## Jak to sprawdzono

Składnię każdej linii adaptera porównano z kodem źródłowym MongoSK w wersjach
2.0.0, 2.1.0, 2.2.0, 2.3.0, 2.4.1, 2.5.0 i 3.0.0 oraz ze wzorcami Skripta 2.10.0 i 2.17.2.
Skrypt **nie był uruchamiany na prawdziwym serwerze** - przy pierwszym starcie sprawdź konsolę.

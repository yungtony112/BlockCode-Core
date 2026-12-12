# Instrukcja instalacji

## 1. Pluginy

1. Serwer musi być w wersji **1.21.4 lub nowszej**.
2. Zainstaluj **Skript 2.10+** i **MongoSK** dobrany do wersji serwera (patrz [COMPATIBILITY](COMPATIBILITY.md)):
   - 1.21.4 – 1.21.x → MongoSK 2.x (ostatnie wydanie: 2.4.1)
   - 26.1+ → MongoSK 3.x (wymaga Javy 25)
3. Uruchom serwer raz, aby pluginy utworzyły swoje foldery.

## 2. Baza danych

Przygotuj MongoDB według [MONGO.md](MONGO.md) i skopiuj adres URI.

## 3. Pliki skryptu

Do `plugins/Skript/scripts/` wgraj:

1. `scripts/BlockCode-Core.sk`
2. **jeden** adapter pasujący do Twojego MongoSK:
   - MongoSK 2.0.0 – 2.5.0 → `scripts/database/mongosk-2x/BlockCode-Database.sk`
   - MongoSK 3.0.0+ → `scripts/database/mongosk-3x/BlockCode-Database.sk`

Nie wgrywaj obu adapterów jednocześnie.

## 4. Konfiguracja

W adapterze, w sekcji `options:`, wypełnij pola połączenia:

```
options:
    mongo-host: 127.0.0.1
    mongo-port: 27017
    mongo-user: blockcode          # "none" gdy baza nie wymaga logowania
    mongo-password: moje:haslo@123 # znaki specjalne wpisujesz surowe
    mongo-auth-source: admin
    mongo-srv: false               # "true" dla MongoDB Atlas (mongodb+srv)
    mongo-database: blockcode
    mongo-uri: auto                # albo gotowy adres zamiast pól powyżej
```

Pełna lista ustawień (teksty powitania, czasy, limity, RTP) jest w [CONFIG.md](CONFIG.md).

Skrypt sam koduje w loginie i haśle znaki `@ : / ? # [ ]`, więc hasło z `@` nie rozwali adresu.
**Jedyny wyjątek: znak `%` wpisz podwójnie (`%%`)** – pojedynczy `%` Skript traktuje jako początek
wyrażenia i skrypt się nie wczyta. Pozostałe ustawienia (waluta, limity, czasy, RTP) są w sekcji
`options:` na górze `BlockCode-Core.sk`.

## 5. Uruchomienie

```
/sk reload BlockCode-Core
/sk reload BlockCode-Database
/bca status
```

W konsoli powinien pojawić się komunikat o gotowości adaptera, a `/bca status` pokaże połączenie z bazą.
Gracz dostaje powitanie zgodne z opcjami `welcome-*`, a dane wczytują się w tle. Jeśli baza jest chwilowo
niedostępna, skrypt ponawia próbę co 30 sekund, a komenda wymagająca danych odpowie „dane się jeszcze wczytują”.

## 6. Gdy coś nie wstaje

 Objaw w konsoli | Przyczyna |

 `can't understand this condition/effect` przy liniach `mongo ...` | zły adapter do wersji MongoSK 
 błąd parsowania w linii z `%` | pojedynczy `%` w haśle – wpisz `%%` 
 `function bcDb... does not exist` | brak pliku adaptera w `scripts/` 
 brak połączenia w `/bca status` | zły host, hasło lub IP spoza listy w Atlasie 

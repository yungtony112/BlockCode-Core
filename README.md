# BlockCode-Core `v2.0-SNAPSHOT`

![Version](https://img.shields.io/badge/version-2.0—SNAPSHOT-1E90FF?style=flat-square)
![Minecraft](https://img.shields.io/badge/Minecraft-1.21.4+-2E8B57?style=flat-square)
![Skript](https://img.shields.io/badge/Skript-2.10+-007ACC?style=flat-square)
![MongoSK](https://img.shields.io/badge/MongoSK-2.x%20%2F%203.x-47A248?style=flat-square)
![Database](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

Kompletny silnik serwerowy w Skript zintegrowany z bazą **MongoDB** przez plugin **MongoSK**.
Wersja 2.0-SNAPSHOT działa na **Minecraft 1.21.4 i nowszym** oraz z **każdą wersją MongoSK od 2.0.0 w górę** (2.x i 3.x).
Każdy element - teksty, kolory, czasy, limity, dane bazy - ustawiasz w sekcjach `options:`,
bez grzebania w kodzie: [docs/CONFIG.md](docs/CONFIG.md).

## Moduły

- **Custom Economy** - portfel, przelewy (także dla graczy offline), top 10
- **Multi-Homes** - domy zapisywane w MongoDB, limity wg rang
- **Combat Log** - blokada komend i wylogowania w walce, pasek akcji, kara za combat-log
- **Random Teleport (RTP)** - wyszukiwanie bezpiecznego lądu z cooldownem
- **TPA Engine** - prośby o teleportację z czasem wygasania
- **Chat Management** - rangi, formatowanie, anty-spam, pingowanie graczy
- **Player Stats** - zabójstwa, śmierci, K/D, serie, czas gry, bloki
- **Warps & Spawn** - punkty teleportacji zapisywane w bazie
- **Welcome** - powitalny tytuł, komunikaty wejścia i wyjścia, TAB, ogłoszenie nowego gracza i teleport na spawn
- **Admin Tools** - `/bca` z inspekcją stanu bazy

## Architektura

Cały stan gracza leży w pamięci RAM (`{-bc::...}` – zmienne tymczasowe, **nie** zapisywane do `variables.csv`).
Do MongoDB rozmawia wyłącznie **jeden plik adaptera**, dlatego rdzeń jest identyczny dla każdej wersji MongoSK.

```
[ Gracz dołącza ]   ---> adapter: odczyt dokumentu z MongoDB do RAM + powitanie
[ Gra na serwerze ] ---> błyskawiczny odczyt/zapis w RAM
[ Zmiana domu/salda ] -> natychmiastowy zapis do MongoDB
[ Auto-save 5 min ] ---> zrzut zmiennych do MongoDB
[ Wyjście gracza ]  ---> zapis i usunięcie śmieci z pamięci
```

## Struktura repozytorium

```
scripts/
  BlockCode-Core.sk                       <- rdzeń (zawsze)
  database/
    mongosk-2x/BlockCode-Database.sk      <- adapter dla MongoSK 2.0.0 – 2.5.0
    mongosk-3x/BlockCode-Database.sk      <- adapter dla MongoSK 3.0.0 i nowszych
docs/
```

> **Do `plugins/Skript/scripts/` kopiujesz rdzeń i DOKŁADNIE JEDEN adapter.**
> Oba adaptery mają te same nazwy funkcji – wczytane razem będą się gryźć.

## Dokumentacja

- [Instrukcja instalacji](docs/INSTALLATION-GUIDE.md)
- [Konfiguracja – wszystkie opcje](docs/CONFIG.md)
- [Zgodność wersji MongoSK](docs/COMPATIBILITY.md)
- [Pełna lista komend](docs/COMMANDS.md)
- [Uprawnienia](docs/PERMISSIONS.md)
- [Struktura funkcji i bazy danych](docs/FUNCTIONS.md)
- [Konfiguracja MongoDB](docs/MONGO.md)

## Wymagania

- Paper (lub zgodny fork) **1.21.4 lub nowszy**
- [Skript](https://github.com/SkriptLang/Skript) **2.10+** – pierwsza wersja wspierająca 1.21.4
- [MongoSK](https://github.com/Romitou/MongoSK) 2.0.0+ – na 1.21.x używasz MongoSK 2.x, MongoSK 3.x wymaga MC 26.1+ i Javy 25
- Instancja MongoDB (lokalna lub Atlas)

Szczegółowa tabela zgodności: [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

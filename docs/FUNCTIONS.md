# Struktura funkcji i bazy danych

## Zmienne w RAM (`{-bc::...}`)

Zmienne z prefiksem `{-` są tymczasowe – Skript nie zapisuje ich do `variables.csv`.
Źródłem prawdy jest MongoDB, RAM to pamięć podręczna.

 Zmienna | Znaczenie |

 `{-bc::loaded::<uuid>}` | dane gracza wczytane z bazy 
 `{-bc::bal\|kills\|deaths\|streak\|mobkills\|broken\|placed\|playtime\|joins\|combatlogs::<uuid>}` | statystyki i saldo 
 `{-bc::home::<uuid>::<nazwa>}` | lokalizacja domu 
 `{-bc::warp::<nazwa>}`, `{-bc::spawn}` | warpy i spawn 
 `{-bc::combat::<uuid>}` | pozostałe sekundy walki 
 `{-bc::tp::<uuid>}` | oczekująca teleportacja 

## Funkcje rdzenia (bez bazy)

`bcError`, `bcOk`, `bcInfo`, `bcLocToStr`, `bcStrToLoc`, `bcFindPlayer`, `bcFormatTime`, `bcNotReady`,
`bcMaxHomes`, `bcMsg`, `bcSpawnLoc`, `bcStartTeleport`, `bcCancelTp`, `bcRamClear`, `bcSetAfk`, `bcShowProfile`, `bcShowTop`,
`bcShowStats`, `bcTryLoad`.

## Funkcje adaptera (jedyne, które dotykają MongoDB)

Żadna nic nie zwraca – wyniki trafiają do RAM lub od razu do gracza.

 Funkcja | Zadanie |

 `bcDbLoadPlayer(p, isJoin, startBal)` | wczytuje lub tworzy dokument gracza; `isJoin` zwiększa licznik wejść 
 `bcDbSavePlayer(uuid, name, free)` | zapisuje gracza; `free=true` czyści RAM po zapisie
 `bcDbOfflineBalance(sender, uuid, name, mode, amount)` | `pay/give/take/set` dla gracza offline
 `bcDbShowProfile(viewer, uuid, name)` | profil gracza offline
 `bcDbShowTop(viewer)` | ranking z bazy (sortowanie + limit 10)
 `bcDbShowStats(viewer)` | statystyki bazy 
 `bcDbLoadServer()` | wczytuje warpy i spawn 
 `bcDbSaveWarp / bcDbDeleteWarp / bcDbSaveSpawn` | zapisy warpów i spawnu 
 `bcDbUri / bcDbEncode` | buduje adres połączenia i koduje znaki specjalne w loginie i haśle 

## Kolekcje MongoDB

**players**: `uuid`, `name`, `balance`, `kills`, `deaths`, `streak`, `mobkills`, `broken`, `placed`, `playtime`,
`joins`, `combatlogs`, `chatcolor`, `homes` (lista tekstów `nazwa;;x;;y;;z;;świat;;yaw;;pitch`).

**warps**: `name`, `location`, `creator`. **server**: `key` (`spawn`), `value`.

## Moduł powitalny

Za powitanie odpowiadają zdarzenia `on join`, `on first join` i `on quit` w rdzeniu. Każdy element
(komunikaty, tytuł, dźwięk, TAB, ogłoszenie o nowym graczu, teleport na spawn) ma własny przełącznik
w sekcji `options:` — opis w [CONFIG.md](CONFIG.md). Teksty obsługują znacznik `<player>`, który
funkcja `bcMsg` zamienia na nick i koloruje kody `&`.

Wczytanie danych z bazy jest niezależne od tego modułu: przy `welcome-module: false` gracz nadal ma
swoje saldo, domy i statystyki, tylko nic nie widzi na ekranie.

## Ograniczenia

MongoSK nie ma operatora `$inc`, więc zmiana salda offline to odczyt + zapis. Przy jednoczesnej zmianie
tego samego dokumentu przez dwa skrypty jedna aktualizacja może się nadpisać.

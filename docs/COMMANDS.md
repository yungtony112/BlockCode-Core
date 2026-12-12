# Lista komend - BlockCode-Core

## Nawigacja i teleportacja

 Komenda | Opis 

 `/home [nazwa]` | Teleportacja do domu (domyślnie `home`) 
 `/sethome [nazwa]` | Zapis lokalizacji pod daną nazwą (a-z, 0-9, `_`, `-`, do 16 znaków) 
 `/delhome <nazwa>` | Usunięcie domu 
 `/homes` | Lista Twoich domów 
 `/tpa <gracz>` | Prośba o teleportację do gracza 
 `/tpaccept` | Akceptacja prośby 
 `/tpdeny` | Odrzucenie próśb 
 `/warp [nazwa]` | Teleportacja do warpu (bez argumentu – lista) 
 `/warps` | Lista warpów 
 `/setwarp <nazwa>` | Utworzenie warpu 
 `/delwarp <nazwa>` | Usunięcie warpu 
 `/spawn` | Teleportacja na spawn; gdy nikt nie ustawił spawnu, skrypt używa spawnu świata 
 `/setspawn` | Ustawienie spawnu 
 `/rtp` | Losowa, bezpieczna teleportacja (szukanie rozłożone na kilka ticków) 
 `/back` | Powrót na miejsce ostatniej śmierci 

Każda teleportacja ma odliczanie i jest przerywana przy ruchu, obrażeniach lub walce.
Czas odliczania ustawisz opcją `teleport-delay`, a resztę zachowań w [CONFIG.md](CONFIG.md).

## Gospodarka

 Komenda | Opis 

 `/money` | Stan konta 
 `/money pay <gracz> <kwota>` | Przelew (działa też dla graczy offline) 
 `/money top` | Ranking 10 najbogatszych 
 `/money set\|give\|take <gracz> <kwota>` | Administracja saldem 

## Komunikacja

 Komenda | Opis 

 `/msg <gracz> <wiadomość>` | Prywatna wiadomość 
 `/reply <wiadomość>` | Odpowiedź na ostatni szept 
 `/profile [gracz]` | Statystyki (także graczy offline) 
 `/afk` | Ręczny status AFK 
 `/chatcolor <kod>` | Kolor wiadomości, jeden znak `0-9` lub `a-f` 

## Narzędzia

 Komenda | Opis 

 `/menu` | Graficzne menu (GUI) 
 `/rename <nazwa>` | Zmiana nazwy przedmiotu za 50 monet 
 `/ec` | Enderchest 
 `/skull [gracz]` | Głowa gracza 
 `/heal [gracz]` | Leczenie 
 `/feed [gracz]` | Nasycenie 
 `/gm <0-3>` | Tryb gry 
 `/help` | Lista komend 

## Panel administracyjny `/bca`

 Komenda | Opis |

 `/bca status` | Połączenie z bazą, liczba wczytanych graczy i warpów 
 `/bca save` | Natychmiastowy zapis wszystkich graczy online
 `/bca reload` | Ponowne wczytanie warpów i spawnu z bazy 
 `/bca dbstats` | Liczba graczy i suma waluty w bazie 
 `/bca purge` | Czyszczenie walk, teleportacji i próśb TPA 

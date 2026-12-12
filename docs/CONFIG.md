# Konfiguracja — wszystkie ustawienia

Ustawienia siedzą w sekcjach `options:` na górze plików skryptu. Po każdej zmianie przeładuj skrypt:
`/sk reload BlockCode-Core` (albo `/sk reload BlockCode-Database` dla ustawień bazy).

Zasady wspólne:

- Przełączniki działają tak: wpisane `true` włącza, **cokolwiek innego** (np. `false`) wyłącza.
- Kolory wpisujesz kodami z `&`, np. `&b`, `&l`.
- Znacznik `<player>` w tekstach zamienia się na nick gracza.
- Nie używaj znaku `#` w tekstach — Skript traktuje go jako początek komentarza.
- Znak `%` wpisuj podwójnie (`%%`).
- Czasy tytułu podajesz w **tickach** (20 ticków = 1 sekunda), resztę czasów w sekundach.

---

## `scripts/BlockCode-Core.sk`

### Wygląd i waluta

| Opcja | Domyślnie | Znaczenie |
|---|---|---|
| `prefix` | `&8[&bBlockCode&8]&r` | prefiks przed komunikatami skryptu |
| `primary` / `secondary` / `success` / `error` / `info` | kody kolorów | paleta kolorów komunikatów |
| `currency` | `Coinow` | nazwa waluty w komunikatach |
| `starting-balance` | `1000` | saldo nowego gracza (tylko przy pierwszym wpisie do bazy) |
| `rename-cost` | `50` | koszt `/rename` |

### Moduł powitalny (wejście i wyjście gracza)

| Opcja | Domyślnie | Znaczenie |
|---|---|---|
| `welcome-module` | `true` | główny wyłącznik całego modułu — `false` wyłącza wszystko poniżej |
| `welcome-join-message` | `true` | komunikat o wejściu na czacie |
| `welcome-join-text` | `&8[...] &a+ &3<player> &7dolaczyl do gry!` | treść tego komunikatu |
| `welcome-quit-message` | `true` | komunikat o wyjściu |
| `welcome-quit-text` | `&8[...] &c- &3<player> &7opuscil gre.` | treść komunikatu o wyjściu |
| `welcome-title` | `true` | powitalny tytuł na środku ekranu |
| `welcome-title-text` | `&b&lBlockCode` | duży napis |
| `welcome-subtitle-text` | `&7Witaj, &3<player>` | mniejszy napis pod spodem |
| `welcome-title-delay` | `10` | opóźnienie przed tytułem w tickach (żeby zdążył się wczytać świat) |
| `welcome-title-fadein` | `10` | pojawianie się tytułu (ticki) |
| `welcome-title-stay` | `60` | jak długo tytuł wisi (ticki) |
| `welcome-title-fadeout` | `20` | znikanie tytułu (ticki) |
| `welcome-sound` | `true` | dźwięk przy powitaniu |
| `welcome-sound-name` | `entity.player.levelup` | nazwa dźwięku z Minecrafta |
| `welcome-tablist` | `true` | nagłówek i stopka listy graczy (TAB) |
| `welcome-tablist-header` | `&b&lBlockCode` | górna linia TAB |
| `welcome-tablist-footer` | `&7Milej gry!` | dolna linia TAB |
| `welcome-first-join` | `true` | ogłoszenie o nowym graczu na czacie |
| `welcome-first-join-text` | `... Witamy nowego gracza <player> ...` | treść ogłoszenia |
| `welcome-first-join-spawn` | `true` | teleport nowego gracza na spawn |
| `welcome-join-counter` | `true` | pokazywanie licznika wejść w `/profile` |

Dane gracza wczytują się z bazy **zawsze**, także przy `welcome-module: false` — moduł odpowiada wyłącznie
za to, co gracz widzi.

### Spawn, domy i teleportacje

| Opcja | Domyślnie | Znaczenie |
|---|---|---|
| `spawn-fallback-world` | `true` | gdy spawn nie jest ustawiony przez `/setspawn`, `/spawn` używa spawnu świata |
| `teleport-delay` | `3` | odliczanie przed teleportacją (sekundy) |
| `max-homes-default` | `3` | limit domów bez uprawnień |
| `max-homes-vip` | `7` | limit z `blockcode.homes.vip` |
| `max-homes-admin` | `15` | limit z `blockcode.homes.admin` |
| `tpa-timeout` | `60` | ważność prośby `/tpa` (sekundy) |

### RTP

| Opcja | Domyślnie | Znaczenie |
|---|---|---|
| `rtp-min-range` | `500` | minimalna odległość od punktu 0,0 |
| `rtp-max-range` | `5000` | maksymalna odległość |
| `rtp-cooldown` | `60` | odstęp między użyciami (sekundy) |
| `rtp-tries` | `10` | ile miejsc skrypt sprawdza, zanim się podda |
| `rtp-tick-delay` | `2` | przerwa między próbami (ticki) — większa wartość to mniej lagów, dłuższe szukanie |

### Walka i AFK

| Opcja | Domyślnie | Znaczenie |
|---|---|---|
| `combat-time` | `15` | ile sekund trwa stan walki |
| `combat-log-penalty` | `100` | kara za wylogowanie w walce |
| `afk-time` | `300` | bezruch, po którym gracz dostaje status AFK (sekundy) |

---

## `scripts/database/<adapter>/BlockCode-Database.sk`

| Opcja | Domyślnie | Znaczenie |
|---|---|---|
| `mongo-host` | `127.0.0.1` | adres bazy (dla Atlasu sam adres klastra, bez `mongodb+srv://`) |
| `mongo-port` | `27017` | port (pomijany, gdy `mongo-srv: true`) |
| `mongo-user` | `none` | użytkownik bazy; `none` gdy baza nie wymaga logowania |
| `mongo-password` | `none` | hasło użytkownika bazy, wpisywane surowo |
| `mongo-auth-source` | `admin` | baza, w której istnieje ten użytkownik |
| `mongo-srv` | `false` | `true` dla MongoDB Atlas (adres `mongodb+srv://`) |
| `mongo-database` | `blockcode` | nazwa bazy dla danych serwera |
| `mongo-uri` | `auto` | gotowy adres połączenia; `auto` oznacza „zbuduj z pól powyżej” |

Znaki `@ : / ? # [ ]` w loginie i haśle skrypt koduje sam. Jedyny wyjątek to `%`, które wpisujesz jako `%%`.

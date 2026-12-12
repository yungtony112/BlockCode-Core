# Podręcznik konfiguracji MongoDB

## 1. Wybór środowiska

### Chmura: MongoDB Atlas
1. Załóż darmowy klaster M0 w [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
2. W **Database Access** utwórz użytkownika bazy (np. `blockcode_user`).
3. W **Network Access** dodaj **adres IP swojego serwera Minecraft** (nie używaj `0.0.0.0/0` – to otwiera bazę dla całego internetu).
4. **Database → Connect → Drivers** – skopiuj URI: `mongodb+srv://blockcode_user:HASLO@twoj-klaster.mongodb.net/`

   W adapterze ustaw wtedy `mongo-srv: true`, `mongo-host: twoj-klaster.mongodb.net`,
   a login i hasło wpisz w `mongo-user` i `mongo-password` (bez kodowania – skrypt zrobi to sam).

### Lokalnie: Docker
```bash
docker run -d \
  --name blockcode-mongo \
  -p 127.0.0.1:27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=blockcode \
  -e MONGO_INITDB_ROOT_PASSWORD=ZMIEN_TO_HASLO \
  -v mongo_data:/data/db \
  --restart always \
  mongo:7
```

`127.0.0.1:` przed portem sprawia, że baza nie jest dostępna z zewnątrz, a zmienne `MONGO_INITDB_*` włączają logowanie.
W adapterze: `mongo-host: 127.0.0.1`, `mongo-port: 27017`, `mongo-user: blockcode`,
`mongo-password: ZMIEN_TO_HASLO`, `mongo-auth-source: admin`.

## 2. Kolekcje i indeksy

Adapter używa kolekcji `players`, `warps` i `server`. Zalecane indeksy (unikalne – chronią też przed duplikatami):

```javascript
use blockcode;
db.players.createIndex({ "uuid": 1 }, { unique: true });
db.warps.createIndex({ "name": 1 }, { unique: true });
db.server.createIndex({ "key": 1 }, { unique: true });
```

## 3. Diagnostyka

`/bca status` pokazuje, czy klient MongoSK jest ustawiony i ile graczy jest wczytanych. Gdy nie ma połączenia sprawdź:

- znak `%` w haśle – musi być wpisany podwójnie (`%%`); pozostałe znaki specjalne skrypt koduje sam,
- zaporę sieciową (port 27017) i listę IP w Atlasie,
- czy w `scripts/` jest **jeden** adapter dopasowany do wersji MongoSK.

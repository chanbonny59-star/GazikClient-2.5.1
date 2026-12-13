GAZIKCLIENT COSMETICS BACKEND — STARTER 1.0.0

Co zawiera:
- rejestrację i logowanie kont GazikClient,
- katalog kosmetyków,
- zapisywanie wyposażonych kosmetyków (czapka, peleryna, pet, buty),
- publiczny endpoint profilu gracza po połączonym nicku Minecraft,
- zapis danych w pliku data/db.json.

URUCHOMIENIE LOKALNE
1. Zainstaluj Node.js 20 lub nowszy.
2. Rozpakuj ZIP.
3. W folderze projektu otwórz terminal.
4. Uruchom: npm start
5. API będzie dostępne pod http://localhost:8787/health

WAŻNE — TO JESZCZE NIE JEST PUBLICZNY SERWER
Aby wszyscy gracze mogli widzieć kosmetyki, backend musi być wdrożony na publicznym serwerze/VPS z HTTPS, a mod Fabric GazikClient musi łączyć się z tym adresem.
Przed wystawieniem do internetu ustaw długi losowy sekret:
  Windows PowerShell:
  $env:GAZIK_SECRET="TU_WSTAW_DLUGI_LOSOWY_SEKRET"
  npm start

ENDPOINTY
GET  /health
POST /v1/register       { "username":"Gracz123", "password":"minimum10znakow" }
POST /v1/login          { "username":"Gracz123", "password":"minimum10znakow" }
GET  /v1/cosmetics
GET  /v1/me             Authorization: Bearer TOKEN
PUT  /v1/me/equipped    Authorization: Bearer TOKEN
                         { "equipped": { "hat":"hat_classic", "cape":"cape_red" } }
PUT  /v1/me/link-minecraft { "minecraftUsername":"NickMinecraft" }
GET  /v1/player/NickMinecraft

TEST
Po uruchomieniu otwórz:
http://localhost:8787/health
Powinno zwrócić {"ok":true,...}

OGRANICZENIA I KOLEJNE ETAPY
- To backend startowy, nie gotowy system produkcyjny.
- Dane są lokalnie w JSON; przed publicznym wdrożeniem warto użyć PostgreSQL,
  ograniczyć CORS, dodać rate limiting, kopie zapasowe i HTTPS.
- Sam backend nie dodaje modeli 3D ani renderowania kosmetyków w Minecraft.
  Potrzebny jest mod Fabric po stronie każdego gracza, który pobiera dane
  /v1/player/<nick> i renderuje wybrane kosmetyki.
- Konta backendu są odrębne od kont Microsoft/Minecraft. Nie przesyłaj tu
  haseł Microsoft ani tokenów Microsoft.
- Gracze bez moda GazikClient nie zobaczą kosmetyków.

DODATKOWO: Po rejestracji zaloguj się i połącz nick Minecraft przez PUT /v1/me/link-minecraft.

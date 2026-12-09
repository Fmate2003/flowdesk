# Flowdesk 3.0

Feladatkezelő webalkalmazás Docker Swarm környezetben.

![Flowdesk 3.0 – a működő alkalmazás](docs/bemutato/flowdesk-3-helyi.png)

A Flowdesk három különböző szolgáltatásból áll, amelyek a felhasználói felületet, az üzleti logikát és az adattárolást külön kezelik. A rendszer egy Ubuntu WSL 2 környezetben futó, egycsomópontos Docker Swarmon működik.

| Szolgáltatások | Alapértelmezett alkalmazáskonténerek | Automatizált tesztek |
| :---: | :---: | :---: |
| 3 | 5 | 24/24 sikeres |

**Helyi elérés:** `http://127.0.0.1:8080` · [Projektdokumentáció (PDF)](docs/Flowdesk_Projekt_Dokumentacio.pdf) · [Részletes telepítés](docs/TELEPITES.md)

## 1. Az alkalmazás célja és működése

A Flowdesk segítségével a napi teendők egy helyen kezelhetők. A feladatokhoz leírás, kategória, prioritás és határidő adható; a lista kereshető, szűrhető és rendezhető. A feladatok létrehozhatók, visszaolvashatók, módosíthatók és törölhetők. Ezt a négy alapvető adatműveletet nevezzük CRUD-nak (Create, Read, Update, Delete).

Az alkalmazás nem a böngészőben tárolja a feladatokat: minden mentés a PostgreSQL-adatbázisba kerül. Oldalfrissítéskor a frontend ismét az API-tól kéri le a feladatlistát.

## 2. Architektúra: három együttműködő szolgáltatás

```mermaid
flowchart TD
    U[Böngésző vagy mobiltelefon] -->|HTTP 8080| F[Nginx frontend · 1 replika]
    U -->|HTTPS| T[Cloudflare Tunnel]
    T -->|HTTP 8080| F
    subgraph S[Docker Swarm · egy manager node]
        F -->|webnet · backend:5000| B[Flask API · 3 replika]
        B -->|dbnet · database:5432| D[PostgreSQL 16 · 1 replika]
        D --> V[(todoapp_postgres_data)]
    end
```

| Swarm-szolgáltatás | Technológia | Feladata | Replikák |
|---|---|---|---:|
| `todoapp_frontend` | Nginx, HTML, CSS, JavaScript | Webes felület kiszolgálása, API-kérések továbbítása | 1 |
| `todoapp_backend` | Python, Flask, Gunicorn | Üzleti logika, bemeneti adatok ellenőrzése, adatbázis-műveletek | 3 |
| `todoapp_database` | PostgreSQL 16 | Tartós adattárolás | 1 |

Egy új feladat mentésekor a JavaScript HTTP POST kérést küld az `/api/tasks` végpontra. Az Nginx továbbítja a kérést a Flask backendhez. A backend SQL-művelettel elmenti a rekordot a PostgreSQL-ben, majd a válasz alapján a frontend frissíti a feladatlistát. Az API (alkalmazásprogramozási interfész) tehát a frontend és a backend közötti kommunikáció szabályait adja meg.

A forráskódban: [frontend/app.js](frontend/app.js), [frontend/nginx.conf](frontend/nginx.conf), [backend/app.py](backend/app.py), [backend/db.py](backend/db.py), [backend/init_db.py](backend/init_db.py). A szolgáltatások infrastruktúráját a [stack.yml](stack.yml) írja le.

```bash
sudo docker service ls
```

A parancs a Swarm szolgáltatásait, a hozzájuk tartozó image-eket, a futó és kívánt replikaszámot, valamint a publikált portokat listázza. A december 8-i registry-alapú telepítés után mindhárom szolgáltatás elérte a kívánt állapotot: backend 3/3, frontend és adatbázis 1/1.

![Három különböző Swarm-szolgáltatás a GHCR-image-ekkel](docs/bemutato/ghcr-szolgaltatasok.png)

Három különböző service van, de az alapállapotban öt alkalmazáskonténer fut: 1 + 3 + 1. A három backendpéldány ugyanazt a szolgáltatást valósítja meg.

## 3. Docker, Dockerfile, image és registry

Dockert akkor érdemes használni, ha az alkalmazást a függőségeivel együtt, elkülönített és megismételhető környezetben szeretnénk futtatni. A konténerek a futtatókörnyezet Linux-kernelét használják; a virtuális gépek ezzel szemben saját vendég operációs rendszert és kernelt futtatnak. A Flowdesk esetében a Docker Linux-környezete az Ubuntu WSL 2.

| Fogalom | Jelentése a projektben |
|---|---|
| Docker Engine | A konténerek és image-ek kezelését végző futtatórendszer. |
| Dockerfile | Szöveges utasítások az alkalmazás-image elkészítéséhez. |
| Image | Rétegekből álló, futtatható sablon, amely tartalmazza a kódot és a szükséges függőségeket. |
| Konténer | Az image futtatási példánya, saját elkülönített folyamataival és írható rétegével. |
| Registry | A Docker image-ek távoli tárolója; itt a GitHub Container Registry (GHCR). |

```mermaid
flowchart LR
    A[Dockerfile + forráskód] -->|build| B[Image]
    B -->|push| C[GHCR]
    C -->|pull| D[Docker Engine]
    D -->|Swarm task| E[Konténer]
```

Két saját Dockerfile készült. A [frontend/Dockerfile](frontend/Dockerfile) teljes tartalma:

```dockerfile
FROM nginx:stable-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html styles.css app.js /usr/share/nginx/html/
EXPOSE 80
```

A `FROM` választja ki az alapimage-et, a `COPY` beilleszti a konfigurációt és a weboldal fájljait. Az `EXPOSE` jelzi a konténerben használt portot, önmagában nem publikálja a hosztgépen. A [backend/Dockerfile](backend/Dockerfile) Python 3.12 alapimage-ből indul, telepíti a függőségeket, bemásolja a Python-kódot, nem root felhasználóra vált, majd az adatbázisséma inicializálása után Gunicorn alkalmazásszervert indít az 5000-es porton.

A GitHub Actions automatikusan felépíti és publikálja mindkét saját image-et a [publish-images.yml](.github/workflows/publish-images.yml) konfiguráció alapján. A forráskód-repozitórium a szerkeszthető fájlokat, a registry az elkészített image-eket tárolja.

| Image | Verzió |
|---|---|
| `ghcr.io/fmate2003/flowdesk-frontend` | `3.0` |
| `ghcr.io/fmate2003/flowdesk-backend` | `2.0` |
| `postgres` | `16-alpine` |

```bash
sudo docker image ls --format '{{.Repository}}:{{.Tag}}' | grep ghcr.io
```

A december 8-i képernyőképen mindkét GHCR-image a helyi Docker-tárolóban látható. A két csomag külön bejelentkezés nélkül is letölthető volt; a backend esetében egy hálózati időtúllépést követő ismétléssel sikerült a letöltés.

![Letöltött GHCR-image-ek](docs/bemutato/ghcr-image-ek.png)

![Sikeres GitHub Actions image-építés és publikálás, 2026. december 8.](docs/bemutato/github-actions.png)

[GitHub Actions futások](https://github.com/Fmate2003/flowdesk/actions) · [Publikált konténercsomagok](https://github.com/Fmate2003?tab=packages)

A stack konkrét verziócímkéket használ a `latest` helyett. A címke változtatható; teljesen változatlan image-tartalom az egyedi digest rögzítésével biztosítható.

## 4. Docker Swarm, service, replika és YAML

A Docker Swarm a Docker beépített konténerorkesztrációs rendszere. Az orkesztráció a konténerek ütemezését, a kívánt példányszám fenntartását, a hálózati kommunikációt és a hibás taskok pótlását jelenti.

| Fogalom | Jelentése |
|---|---|
| Node | A Swarmhoz csatlakoztatott fizikai vagy virtuális gép. |
| Manager | A Swarm állapotát kezeli, dönt a taskok elhelyezéséről. |
| Worker | A rá ütemezett taskokat futtatja. A manager is futtathat taskokat. |
| Service | A kívánt működés leírása: image, replikaszám, hálózat, erőforrások és újraindítási szabályok. |
| Task | A Swarm által ütemezett végrehajtási egység, amely egy konténert indít. |
| Replika | Egy replikált service kívánt példánya. |
| Stack | Együtt telepített, összetartozó szolgáltatások és erőforrások csoportja. |

Egy önálló konténer a `docker run` paranccsal indítható. Egy Swarm-service esetén a manager a megadott kívánt állapotot tartja fenn. Ha egy task kiesik, a Swarm új taskot ütemezhet a helyére. A konténer közben a tényleges futtatási egység marad. Egy konténerben technikailag több folyamat, akár több alkalmazáskomponens is futhat, de a Swarm-service nem a konténerben található: az a Swarm által kezelt objektum. A külön szolgáltatások önállóan skálázhatók és frissíthetők.

A YAML ember által olvasható, strukturált adatleíró formátum. A behúzás jelzi a beállítások hierarchiáját. A `stack.yml` deklaratív konfiguráció: azt írja le, milyen állapotban legyen a rendszer, a megvalósításról a Swarm gondoskodik.

Részlet a [stack.yml](stack.yml) backend-beállításaiból:

```yaml
deploy:
  replicas: 3
  restart_policy:
    condition: any
    delay: 5s
```

A `deploy` a Swarm futtatási beállításait tartalmazza. A `replicas: 3` három kívánt példányt jelent. A `restart_policy` szabályozza a kilépés utáni újraindítást; a `condition: any` bármely kilépési állapotot figyelembe vesz, a `delay: 5s` a pótlás előtti késleltetés.

```bash
sudo docker node ls
sudo docker stack services todoapp
sudo docker ps --filter label=com.docker.stack.namespace=todoapp
```

A `node ls` a Swarm csomópontjait, a `stack services` a stack szolgáltatásait, a `docker ps` a ténylegesen futó helyi konténereket mutatja. A Flowdesk egy manager csomóponton fut; ez konténerszintű, de nem gépszintű hibatűrés.

## 5. Hálózat, tartós adattárolás és biztonság

A Swarm overlay hálózata a szolgáltatások közötti kommunikációt akár több node között is biztosítja. A Flowdesk két ilyen hálózatot használ:

| Hálózat | Résztvevők | Kommunikáció |
|---|---|---|
| `todoapp_webnet` | frontend, backend | Nginx → Flask API (`backend:5000`) |
| `todoapp_dbnet` | backend, database | Flask → PostgreSQL (`database:5432`) |

A Docker belső DNS-e (névfeloldása) alapján a szolgáltatások névvel érik el egymást. A frontend nem ismeri a PostgreSQL-t közvetlenül, mert nincs a `dbnet` hálózaton. Az Nginx reverse proxyként továbbítja az API-kéréseket:

```nginx
location /api/ {
    proxy_pass http://backend:5000;
    # további proxybeállítások a teljes konfigurációban
}
```

A stackben csak a frontend portja publikált: a hoszt `8080`-as portjáról a konténer `80`-as portjára irányul a forgalom. A Swarm ingress routing mesh kezeli a publikált porthoz érkező kapcsolatokat. A backend és az adatbázis portja nincs közvetlenül publikálva.

```bash
sudo docker network ls
```

![A két overlay alkalmazáshálózat, 2026. november 17.](docs/bemutato/03-overlay-halozatok.png)

A Docker Volume a konténer írható rétegétől független adattároló. A `todoapp_postgres_data` kötet a PostgreSQL `/var/lib/postgresql/data` könyvtárához csatlakozik. Konténercsere esetén ugyanazon a node-on az új konténer ismét ezt a kötetet használhatja.

```bash
sudo docker volume ls
sudo docker service inspect todoapp_database --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}'
sudo docker secret ls
```

![A PostgreSQL kötet csatolása, 2026. november 17.](docs/bemutato/05-volume-csatolas.png)

Az adatbázis és a backend a `todo_db_password` Docker Secretből, a `/run/secrets/todo_db_password` fájlon keresztül kapja meg a jelszót. A Secret neve szerepel a YAML-ban, a jelszó értéke nem. A kötet tartós adattárolást jelent, de nem helyettesíti a biztonsági mentést.

## 6. Swarm-telepítés és reprodukálhatóság

A Docker Compose egy többkonténeres alkalmazás konfigurálására és futtatására használható. A Docker Swarm emellett klaszterszintű szolgáltatáskezelést és a kívánt állapot fenntartását biztosítja. A projekt ténylegesen `docker stack deploy` paranccsal települ, nem `docker compose up` használatával.

**Előfeltételek:** működő Docker Engine, Git, OpenSSL, elérhető GHCR-image-ek; a nyilvános demóhoz Cloudflared, a tesztekhez Python és a fejlesztői függőségek. A parancsok a repozitórium gyökeréből, egy Swarm-manager node-on futnak.

<details>
<summary>Build és deploy parancsok (új környezet)</summary>

```bash
git clone https://github.com/Fmate2003/flowdesk.git
cd flowdesk
sudo docker swarm init
openssl rand -base64 32 | sudo docker secret create todo_db_password -
# Helyi image-építés, ha a forrásból készül az image:
sudo docker build -t flowdesk-backend:2.0 ./backend
sudo docker build -t flowdesk-frontend:3.0 ./frontend
# A tényleges stack a publikált GHCR-image-eket használja:
sudo docker pull ghcr.io/fmate2003/flowdesk-backend:2.0
sudo docker pull ghcr.io/fmate2003/flowdesk-frontend:3.0
sudo docker stack deploy -c stack.yml todoapp
sudo docker stack services todoapp
```

A Swarm inicializálása és a Secret létrehozása csak új környezetben szükséges. Meglévő adatbáziskötet esetén az eredeti adatbázis-jelszóhoz tartozó Secretet kell megőrizni. A lokális build nem szükséges a GHCR-alapú telepítéshez; az image-ek publikálását a GitHub Actions végzi.

[Részletes telepítési és üzemeltetési leírás](docs/TELEPITES.md)

</details>

A `-c stack.yml` adja meg a konfigurációt, a `todoapp` pedig a stack nevét. A `docker stack deploy` a YAML-ban szereplő image-eket használja, nem építi meg a Dockerfile-okat. A december 8-i telepítésnél a stack registry-image-ekre váltott; az API és az adatbázis kapcsolata sikeresen működött.

```bash
curl -sS --max-time 10 http://127.0.0.1:8080/api/health
```

![Sikeres API- és adatbázis-ellenőrzés a registry-alapú telepítés után](docs/bemutato/api-health.png)

## 7. Skálázás és automatikus helyreállítás

A backend állapotmentes: a tartós feladatadatokat a közös PostgreSQL-adatbázis tárolja, így a backend több példánya ugyanazt az adatállományt érheti el. A horizontális skálázás további példányokat indít, a vertikális skálázás egy példánynak ad több erőforrást.

```bash
sudo docker service scale todoapp_backend=5
sudo docker service ps todoapp_backend
```

A `scale` háromról ötre állítja a kívánt példányszámot. A `service ps` a szolgáltatáshoz tartozó aktuális és korábbi taskokat mutatja. A november 17-i tesztben öt futó backendtask jött létre ugyanazon a node-on.

![A backend öt példányra skálázása](docs/bemutato/06-backend-skalazas.png)

![Öt külön Running állapotú backendtask](docs/bemutato/07-backend-peldanyok.png)

```bash
sudo docker service scale todoapp_backend=3
sudo docker service ls
```

A Swarm az eredeti három példányra csökkentette a backendet. A frontend és a PostgreSQL példányszáma változatlan maradt.

<details>
<summary>Visszaskálázás képernyőképe</summary>

![Visszaskálázás 3/3 állapotba](docs/bemutato/08-visszaskalazas.png)

</details>

### Automatikus helyreállítás

A healthcheck a konténer működőképességét rendszeresen vizsgálja, a restart policy a kiesés utáni helyreállást szabályozza. A backend healthcheckje a saját `/api/health` végpontját hívja meg, amely az adatbázis-kapcsolatot is ellenőrzi.

```bash
sudo docker ps --filter label=com.docker.swarm.service.name=todoapp_backend
```

A futó backendkonténerek listájából választott aktuális azonosítóval szimulálható egy váratlan konténerkiesés. A következő parancs szándékosan megszakít egy tesztkörnyezetben futó backendkonténert (a helyőrző az aktuális azonosítóval helyettesítendő):

```bash
sudo docker kill KONTAINER_AZONOSITO
sudo docker service ps todoapp_backend
sudo docker service ls
```

![A Swarm automatikusan pótolta a kiesett backendtaskot, 2026. november 17.](docs/bemutato/11-automatikus-helyreallitas.png)

A régi task `Failed` állapotba került, a helyén egy új `Running` task jelent meg, és a backend ismét 3/3 állapotú lett. A teljes számítógép kiesése ellen ez az egycsomópontos kialakítás nem nyújt védelmet. A 3→5→3 és a konténerkiesési teszt képei a korábbi, helyi image-eket használó verzióból származnak; a backend skálázási és helyreállítási konfigurációja a GHCR-telepítésben is megmaradt.

## 8. Funkcionális teszt, perzisztencia és automatizált ellenőrzés

A funkcionális teszt során a webes felületen létrehozott feladatok oldalfrissítés után is megjelentek. A korábban elmentett „Tanulás” és „Tartós adattárolás teszt – Docker Swarm” rekord a december 8-i registry-alapú telepítés után is látható volt.

![A korábban mentett feladatok visszaolvasása az API-n keresztül, 2026. november 17.](docs/bemutato/13-adatok-visszaolvasasa.png)

A kifejezetten adatbázis-konténercserét vizsgáló perzisztenciateszt során egy meglévő tesztfeladat mellett a PostgreSQL-task újralétrehozható, a Volume törlése nélkül:

```bash
sudo docker service update --force todoapp_database
sudo docker service ps todoapp_database
curl -sS --max-time 10 http://127.0.0.1:8080/api/tasks
```

A `--force` új taskot hoz létre változatlan konfigurációval. Az adatbázis rövid ideig nem érhető el, majd az új konténer ugyanazon a node-on csatlakozik a korábbi kötethez. A siker feltétele, hogy az új task fusson és az előzőleg mentett rekordok változatlanul visszaolvashatók legyenek. A rendelkezésre álló képek a kötetcsatolást és az adatok visszaolvasását dokumentálják; az adatbázis-task előtti és utáni azonosítóinak külön képernyőképes összevetése nincs ezek között.

Az automatizált tesztek két szinten vizsgálják a rendszert:

```bash
python3 -m pytest -q
python3 scripts/smoke_test.py
```

A `pytest` a [backend API tesztjeit](tests/test_api.py) és a [Swarm-konfigurációt](tests/test_structure.py) ellenőrzi. Az API-egységtesztek szimulált adatbázis-hozzáférést használnak. A [smoke test](scripts/smoke_test.py) ezzel szemben a ténylegesen futó alkalmazáson, Nginxen és Flaskon keresztül, valódi PostgreSQL-kapcsolattal ellenőrzi a létrehozást, visszaolvasást, készre állítást és törlést. A teszt a saját próbarekordját törli.

**2026. december 8.: 24/24 pytest-teszt sikeres (0,29 másodperc), az élő API-gyorsteszt szintén sikeres.**

![A 24 sikeres automatizált teszt és a teljes élő API-gyorsteszt](docs/bemutato/automatizalt-tesztek.png)

## 9. Nyilvános internetes elérés

A Cloudflare Quick Tunnel kimenő kapcsolatot hoz létre a helyi alkalmazás és a Cloudflare hálózata között. A nyilvános HTTPS-kéréseket a helyi `127.0.0.1:8080` címre továbbítja. A Cloudflare nem futtatja a Flowdesk konténereit: azok továbbra is az Ubuntu WSL-en működnek.

```bash
cloudflared tunnel --url http://127.0.0.1:8080
```

A 2026. december 8-i nyilvános böngészős teszt címe: `https://church-sense-marc-sole.trycloudflare.com`.

![A Flowdesk 3.0 nyilvános HTTPS-címen, a korábban mentett feladatokkal, 2026. december 8.](docs/bemutato/flowdesk-3-https.png)

A Quick Tunnel URL-je ideiglenes, nem állandó domain. Újraindításkor új cím keletkezhet, és a nyilvános elérés csak a helyi gép, a Docker Swarm és a tunnel működése közben lehetséges. Az itt szereplő cím egy dokumentált korábbi elérés, nem garantáltan aktív URL. Az aktuális elérés a futó tunnel által kiírt címen ellenőrizhető.

## 10. Forráskód, dokumentáció és ismert korlátok

A projekt nyilvános GitHub-repozitóriumban érhető el. A forráskód, a két Dockerfile, a stackkonfiguráció, a tesztek és a publikáló GitHub Actions workflow együtt dokumentálják a rendszer felépítését.

- [Projektleírás és tesztösszefoglaló (PDF)](docs/Flowdesk_Projekt_Dokumentacio.pdf)
- [Korábbi működési ellenőrzések (PDF)](docs/Flowdesk_Vedesi_Attekintes.pdf)
- [Ellenőrzési parancsok és képernyőképek](docs/VEDES_TESZTEK.md)
- [Részletes telepítési és üzemeltetési dokumentáció](docs/TELEPITES.md)

A rendszer egyetlen Swarm-node-on fut, az adatbáziskötet helyi, és nincs felhasználói bejelentkezés. A nyilvános címet ismerő felhasználók a közös feladatlistát érhetik el és módosíthatják, ezért a demó tesztadatokkal működik. A tartós kötet nem többgépes adatbázis-replikáció vagy biztonsági mentés, a Quick Tunnel pedig nem állandó felhős tárhely.

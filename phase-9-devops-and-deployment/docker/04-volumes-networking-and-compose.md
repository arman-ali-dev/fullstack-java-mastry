# Docker (Part 4): Volumes, Networking aur Compose

## 1. Docker Volumes

### 1.1 Problem

Part 2 me tumne ye khud dekha tha:

```
docker run -d --name mysql-db -e MYSQL_ROOT_PASSWORD=root123 ... mysql:8
(table banayi, data daala)

docker rm -f mysql-db        ← container hataya
docker run ... mysql:8       ← naya container banaya

SELECT * FROM test;          ← table gayab! data gaya.
```

Aisa kyu hota hai? Part 1 me dekha tha: container image ke upar ek **patli temporary layer** me data likhta hai. **Container hata toh wo layer bhi hat gayi.**

Database ka data aisa nahi hona chahiye. Data tab bhi bachna chahiye jab container hata do, naya bana do, ya image update karo.

### Kiraye ke flat ka example

Tum kiraye ke flat me rehte ho. Flat khaali karte waqt flat me jo kuch tha wo sab chala jaata hai. Agar tum apna keemti saamaan **flat ke bahar, apne godown me** rakho, toh flat badalne par bhi saamaan safe rehta hai. Naye flat me jaake godown se wapas le aao.

Waise hi: data ko container ke **bahar, ek alag jagah** rakho, aur container me bas us jagah ka rasta jod do.

**Is "alag jagah" ka asli naam hai: Volume.**

> **Volume** Docker ki **alag storage jagah** hai jo container ke bahar hoti hai. Container delete ho, volume (aur uska data) **bacha rehta hai.** Volume ko container ke andar kisi folder se jod (mount) dete hain.

(Godown ka example sirf samjhane ke liye tha. Aage hum "Volume" bolenge.)

```
Bina Volume:                          Volume ke saath:

┌─────────────────┐                   ┌─────────────────┐       ┌──────────────┐
│ Container       │                   │ Container       │       │   Volume     │
│  /var/lib/mysql │                   │  /var/lib/mysql │◄─────►│ (data yahan) │
│  (data andar)   │                   └─────────────────┘       └──────────────┘
└─────────────────┘                   Container hata, volume safe
Container hata = data gaya
```

### 1.2 Volume ke teen tareeke

| Tareeka          | Kya hai                                                      | Kab use                                         |
| ---------------- | ------------------------------------------------------------ | ----------------------------------------------- |
| **Named Volume** | Docker khud sambhalta hai, tum ek **naam** dete ho           | **Database ka data** (sabse common, sabse safe) |
| **Bind Mount**   | Tumhari **machine ka koi folder** seedha container se jod do | **Development me** (code, config files dikhana) |
| **tmpfs**        | Sirf **memory (RAM)** me, disk par nahi                      | Temporary secret data (naam jaan lo)            |

---

### 1.3 Named Volume

**Volume banao:**

```
docker volume create mysql_data
```

**Container me jodo (`-v naam:container_ka_folder`):**

```
docker run -d --name mysql-db -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=company_db -p 3306:3306 -v mysql_data:/var/lib/mysql mysql:8
```

| Hissa                          | Matlab                                                              |
| ------------------------------ | ------------------------------------------------------------------- |
| `-v mysql_data:/var/lib/mysql` | Volume `mysql_data` ko container ke `/var/lib/mysql` folder se jodo |
| `/var/lib/mysql`               | MySQL apna saara data isi folder me rakhta hai                      |

**Volume pehle se na bana ho toh bhi chalega.** `-v mysql_data:...` likhne par Docker khud bana deta hai.

**Syntax yaad rakhne ka tareeka:** `-v  kahan se : kahan tak`. Port mapping (`-p bahar:andar`) ki tarah yahan bhi **pehla hissa bahar ka, doosra container ke andar ka.**

### Demo: data ab bachega

```
Step 1:  MySQL ko volume ke saath chalao (upar wali command), 20-30 second wait karo.

Step 2:  Table banao:
         docker exec -it mysql-db mysql -uroot -proot123
         USE company_db;
         CREATE TABLE test (id INT, name VARCHAR(20));
         INSERT INTO test VALUES (1, 'Aman');
         exit

Step 3:  Container hata do:
         docker rm -f mysql-db

Step 4:  Wahi command dobara chalao (wahi volume ke saath), wait karo.

Step 5:  docker exec -it mysql-db mysql -uroot -proot123
         USE company_db;
         SELECT * FROM test;       ←  Aman ka data MAUJOOD hai!
```

Pehle jo data container ke saath gaya tha, ab **volume me safe** hai. Naya container usi volume se judte hi purana data dekh leta hai.

**Ek zaruri baat:** Naye container ko jab pehle se data wala volume mila, toh MySQL ne `MYSQL_ROOT_PASSWORD` jaise variables dobara nahi lagaye. Ye variables sirf **pehli baar khaali volume par setup** ke waqt kaam karte hain. Isliye purane volume ka password hi chalega.

### Volume ke commands

| Command                      | Kaam                                                |
| ---------------------------- | --------------------------------------------------- |
| `docker volume create naam`  | Volume banana                                       |
| `docker volume ls`           | Saare volumes ki list                               |
| `docker volume inspect naam` | Detail (kahan store hai, wagairah)                  |
| `docker volume rm naam`      | Volume hataana (data bhi jaata hai)                 |
| `docker volume prune`        | Jo volume kisi container se nahi jude, unhe hataana |

**Dhyan:**

- `docker rm` container ko hataata hai, **volume ko nahi.**
- Volume tab tak nahi hat sakta jab tak koi container (chalta ya band) use use kar raha ho.
- `docker volume rm` ya `prune` ke baad **data wapas nahi aata.**

### Agar `-v` nahi bhi likhte, toh?

MySQL ki official image me ek `VOLUME` instruction hoti hai. Isliye tum `-v` na bhi likho, Docker **apne aap ek bina naam wala (anonymous) volume** bana deta hai (naam lambi random string hota hai). Data us volume me jaata hai, par container hatane ke baad us volume ko dhundhna mushkil hota hai (`docker volume ls` me lambi lambi names dikhti hain). Isliye **hamesha naam wala volume** do.

### 1.4 Bind Mount

**Bind mount** me tumhari machine ka koi **asli folder** seedha container ke andar dikhta hai. Dono jagah changes turant dikhte hain.

**Syntax:** `-v  machine_ka_folder : container_ka_folder`

### Demo: apni HTML file nginx se dikhao

Ek folder `site` banao aur usme `index.html`:

```html
<h1>Mera pehla bind mount</h1>
```

Ab `site` folder ke bahar wale folder me ye command chalao.

**Windows PowerShell:**

```
docker run -d --name web -p 8080:80 -v ${PWD}/site:/usr/share/nginx/html nginx
```

**Mac / Linux / Git Bash:**

```
docker run -d --name web -p 8080:80 -v $(pwd)/site:/usr/share/nginx/html nginx
```

Browser me `http://localhost:8080` kholo, tumhari HTML dikhegi.

**Ab `index.html` badlo** (kuch aur likh do), aur browser refresh karo. **Container dobara chalaye bina** naya content dikhega. Kyunki container tumhari machine ka wahi folder dekh raha hai.

**Sirf padhne ke liye (read-only) jodna:**

```
-v ${PWD}/site:/usr/share/nginx/html:ro
```

`:ro` ka matlab container is folder me kuch likh nahi sakta, sirf padh sakta hai.

### Named Volume vs Bind Mount

|                          | Named Volume                                | Bind Mount                                                   |
| ------------------------ | ------------------------------------------- | ------------------------------------------------------------ |
| **Kahan store hota hai** | Docker ki jagah (tumhe path pata nahi hota) | **Tumhari machine ka asli folder**                           |
| **Kaun sambhalta hai**   | **Docker**                                  | Tum khud                                                     |
| **Kab use**              | **Database ka data**, production            | **Development** (code, config file dikhana)                  |
| **Sabse safe**           | Haan                                        | Nahi (kisi ne folder badal diya toh container ko asar)       |
| **Syntax**               | `-v mysql_data:/var/lib/mysql`              | `-v ./site:/usr/share/nginx/html` (path `/` ya `.` se shuru) |
| **Kaise pehchaanein**    | Pehla hissa **sirf ek naam** hota hai       | Pehla hissa **ek path** hota hai                             |

### Volumes ke aur common use

| Use                                  | Kya jodte ho                             |
| ------------------------------------ | ---------------------------------------- |
| Database data                        | `mysql_data:/var/lib/mysql`              |
| App ke uploaded files                | `uploads:/app/uploads`                   |
| App ke logs bahar nikaalna           | `./logs:/app/logs`                       |
| Config file badalna bina image badle | `./application.yml:/app/application.yml` |

### Volumes ki common dikkatein

| Problem                                         | Wajah / Fix                                                                                            |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Data phir bhi chala gaya                        | `-v` lagaya hi nahi, ya galat folder se jodha. MySQL ke liye `/var/lib/mysql` hona chahiye             |
| `volume is in use` (hataate waqt)               | Koi container (band bhi) us volume ko use kar raha hai. Pehle container hatao                          |
| Naye container me purana password chal raha hai | Volume me purana data hai, `MYSQL_ROOT_PASSWORD` dobara nahi lagta. Naye password ke liye volume hatao |
| Bind mount me `permission denied`               | Folder ki permission. Linux/Mac par aksar                                                              |
| Windows par path galat                          | `${PWD}` ya poora path `C:/Users/...` use karo, aur Docker Desktop ko us drive ka access chahiye       |
| Bind mount se khaali folder dikha               | Machine ka folder khaali hai, ya path galat                                                            |

---

## 2. Docker Networking

### 2.1 Problem

Ab tumhare paas do containers hain:

```
Container 1:  Spring Boot app  (order-service)
Container 2:  MySQL            (mysql-db)
```

App ko database se baat karni hai. Tumne `application.properties` me likha tha:

```
spring.datasource.url=jdbc:mysql://localhost:3306/company_db
```

Ye tumhari machine par app chalate waqt kaam karta tha. **Container me chalate hi error:**

```
Communications link failure ... Connection refused
```

### Aisa kyu hota hai

Part 2 me bola tha: container ka **apna alag network** hota hai. Isliye container ke andar:

```
localhost  =  wahi container khud
```

App container ke andar `localhost:3306` ka matlab hai "main khud, port 3306". Wahan MySQL nahi hai (MySQL doosre container me hai). Isliye connection refuse ho jaata hai.

```
┌────────────────────┐      ┌────────────────────┐
│ order-service      │      │ mysql-db           │
│ localhost = khud   │  ✗   │ port 3306          │
│ (yahan MySQL nahi) │      │                    │
└────────────────────┘      └────────────────────┘
```

### Building ke flats ka example

Ek building me alag alag flats hain. Flat 1 me tum "mere ghar" bologe toh matlab **flat 1 hi**. Flat 2 me rehne wale se baat karni hai toh **intercom par uska naam** lagana padega, aur sabhi flats ek hi building ke intercom system se jude hone chahiye.

Waise hi containers ko **ek hi network** par rakho, aur ek doosre ko **naam** se bulao.

**Is network ka asli naam hai: Docker Network.**

> **Docker Network** ek virtual network hai. Ek hi network par jude containers **aapas me baat kar sakte hain**, aur ek doosre ko **container ke naam se** dhundh sakte hain.

(Flats ka example sirf samjhane ke liye tha. Aage hum "Docker Network" bolenge.)

### 2.2 Network ke types

| Type       | Matlab                                                   | Kab                               |
| ---------- | -------------------------------------------------------- | --------------------------------- |
| **bridge** | Containers ka ek **private network** (sabse common)      | Zyada tar kaam                    |
| **host**   | Container tumhari machine ka network **seedha** use kare | Khaas cases (naam jaan lo)        |
| **none**   | Koi network nahi                                         | Poori tarah alag-thalag container |

Hum **bridge** par kaam karenge.

### Do tarah ke bridge: ye fark bahut zaruri hai

|                                                       | Default `bridge` (Docker ka diya hua) | **User-defined bridge** (tum banate ho) |
| ----------------------------------------------------- | ------------------------------------- | --------------------------------------- |
| **Container ek doosre ko naam se dhundh sakte hain?** | **Nahi** (sirf IP se)                 | **Haan** (container ka naam hi address) |
| **Kab use**                                           | Seedhe `docker run` (bina network ke) | **Hamesha ye use karo**                 |

Isliye hum **apna network banate hain.**

### 2.3 Networking ke commands

| Command                                 | Kaam                                    |
| --------------------------------------- | --------------------------------------- |
| `docker network ls`                     | Saare networks                          |
| `docker network create app-net`         | Naya network banana                     |
| `docker network inspect app-net`        | Network ki detail (kaun kaun jude hain) |
| `docker run --network app-net ...`      | Container ko us network par chalana     |
| `docker network connect app-net web`    | Chalte container ko network se jodna    |
| `docker network disconnect app-net web` | Network se hataana                      |
| `docker network rm app-net`             | Network hataana                         |

### 2.4 Demo: naam se baat karwana

**Step 1: Network banao**

```
docker network create app-net
```

**Step 2: MySQL ko is network par chalao**

```
docker run -d --name mysql-db --network app-net -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=company_db -v mysql_data:/var/lib/mysql mysql:8
```

Yahan `-p` nahi lagaya, kyunki hum sirf doosre containers ko database dikhana chahte hain (aage iski wajah dekhenge).

20-30 second wait karo (`docker logs mysql-db` me "ready for connections").

**Step 3: Doosra container banao jo `mysql-db` ko naam se bulaye**

Ek chhota test container chalate hain jisme MySQL ka client hai:

```
docker run -it --rm --network app-net mysql:8 mysql -h mysql-db -uroot -proot123
```

| Hissa               | Matlab                                  |
| ------------------- | --------------------------------------- |
| `--network app-net` | Isi network par chalao                  |
| `mysql -h mysql-db` | `mysql-db` naam ke host se connect karo |
| `--rm`              | Kaam khatam hote hi hata do             |

Prompt `mysql>` aa gaya, matlab **ek container ne doosre container ko uske naam se dhundh liya.** Tum `SHOW DATABASES;` likh ke dekh sakte ho (`company_db` dikhega), aur `exit`.

**Isi ko apni app par lagao:** Ab Spring Boot app ko usi network par chalao, aur database ka address `mysql-db` rakho (localhost nahi):

```
docker run -d --name order-service --network app-net -p 8080:8080 -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql-db:3306/company_db?allowPublicKeyRetrieval=true&useSSL=false" -e SPRING_DATASOURCE_USERNAME=root -e SPRING_DATASOURCE_PASSWORD=root123 order-service:2.0
```

(Ye command lambi hai, isliye hi Compose aata hai. Agle section me ye chhoti ho jaayegi.)

| Hissa                                        | Matlab                                                                                                                                      |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `jdbc:mysql://mysql-db:3306/...`             | Host ki jagah **container ka naam** `mysql-db`                                                                                              |
| `?allowPublicKeyRetrieval=true&useSSL=false` | MySQL 8 ke root user se connect karte waqt aam taur par ye chahiye hota hai (nahi toh "Public Key Retrieval is not allowed" error aata hai) |

```
docker logs -f order-service
```

App ke start hone ka message dikhe, aur DB error na ho. Toh app ne database dhundh liya.

### 2.5 Do alag port (bahut log yahan confuse hote hain)

Container ko **do alag jagah se** bulaya jaata hai:

| Kaun bula raha hai                       | Kaise                              | Kaunsa port                 | Kyu                              |
| ---------------------------------------- | ---------------------------------- | --------------------------- | -------------------------------- |
| **Tumhari machine** (Workbench, browser) | `localhost`                        | **Bahar wala (published)**  | Port mapping (`-p 3307:3306`) se |
| **Doosra container** (tumhari app)       | **Container ka naam** (`mysql-db`) | **Container ke andar wala** | Same network par seedha          |

```
Workbench  ──► localhost:3307  ══(-p 3307:3306)══►  mysql-db container (andar port 3306)
                                                         ▲
order-service container  ──► mysql-db:3306 ──────────────┘   (seedha, -p ki zarurat nahi)
```

**Yaad rakho:**

- `-p` sirf **bahar se (tumhari machine se)** aane ke liye hai.
- Containers aapas me **hamesha container ke andar wala port** (3306) use karte hain, chahe bahar ka port kuch bhi ho.

Isliye MySQL ko `-p 3307:3306` se chalao, tab bhi app ka URL `mysql-db:3306` hi rahega, `mysql-db:3307` nahi.

### Security ka fayda

Agar tumhe database ko **bahar se dikhana hi nahi** (sirf app ko), toh `-p` lagao hi mat. Tab MySQL sirf us network ke containers ko dikhega, internet ya tumhari machine ko nahi. Production me ye achhi aadat hai.

### Tumhari machine se container ko bulana ya ulta

| Kya karna hai                                                                        | Kaise                                                      |
| ------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| Container se **tumhari machine** par chalti cheez (jaise machine ka MySQL) ko bulana | `host.docker.internal`                                     |
| Tumhari machine se container                                                         | `localhost:<published port>`                               |
| Container se container                                                               | `<container ka naam>:<andar wala port>` (same network par) |

### Microservices me ye kaise kaam aata hai

Tumne Eureka, Config Server, RabbitMQ jaisi cheezein padhi hain. Docker me un sab ko aapas me baat karwane ke liye yahi naam wali baat kaam aati hai:

```
Eureka ka address:    http://eureka-server:8761/eureka/       (localhost nahi)
RabbitMQ ka address:  rabbitmq:5672
MySQL ka address:     mysql-db:3306
```

### Networking ki common dikkatein

| Error / Problem                                      | Wajah / Fix                                                                                                          |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `UnknownHostException: mysql-db`                     | Dono container **ek hi network par nahi** hain, ya container chal nahi raha, ya tum default `bridge` use kar rahe ho |
| `Connection refused` / `Communications link failure` | MySQL abhi start ho raha hai (wait karo), ya port galat (andar wala 3306 use karo)                                   |
| `Public Key Retrieval is not allowed`                | JDBC URL me `?allowPublicKeyRetrieval=true&useSSL=false` jodo                                                        |
| App me `localhost` likha reh gaya                    | Container ke andar `localhost` doosra container nahi hota. Container ka naam likho                                   |
| Workbench connect nahi ho raha                       | `-p` lagaya hi nahi tha. Port mapping jodo                                                                           |
| Network hat nahi raha                                | Us par koi container abhi bhi juda hai                                                                               |
| Naam se baat nahi ho rahi, par IP se ho rahi         | Default `bridge` par ho. Apna network banao                                                                          |

---

## 3. Docker Compose

### 3.1 Problem

Ab tak ek asli setup (Spring Boot app + MySQL) chalane ke liye tumhe ye karna pada:

```
docker network create app-net
docker volume create mysql_data
docker run -d --name mysql-db --network app-net -e ... -v ... mysql:8
(wait karo jab tak MySQL ready ho)
docker run -d --name order-service --network app-net -p 8080:8080 -e ... -e ... -e ... order-service:2.0
```

Isme dikkatein:

- **Bahut lambi commands.** Ek akshar galat toh sab galat.
- **Har baar yahi sab dobara likhna.** Teammate ko bhi.
- **Order ka dhyan:** pehle network, phir database, phir app.
- Microservices me **8-10 containers** ho jaate hain. Sab ko haath se chalana namumkin hai.

Hum chahte hain ki **sab kuch ek file me likh dein, aur ek command se sab chal jaaye.**

### Combo meal ka example

Restaurant me alag alag burger, fries aur cold drink order karne ki jagah tum ek **combo meal** order karte ho. Ek hi order me teeno aa jaate hain.

Waise hi: ek file me likho ki kaun kaun se containers chahiye (aur unki settings), aur ek command se sab chalao.

**Isi cheez ka asli naam hai: Docker Compose.**

> **Docker Compose** ek tool hai jisse **kai containers wali application** ko ek **YAML file** me likha jaata hai, aur **ek hi command** se sab chalaya, roka ya hataya jaata hai.

(Combo meal sirf samjhane ke liye tha. Aage hum "Docker Compose" bolenge.)

```
docker-compose.yml  ──(docker compose up)──►  Network + Volume + MySQL container + App container
 (ek file)             (ek command)             (sab apne aap)
```

### 3.2 Compose file ka basic structure

File ka naam: **`docker-compose.yml`** (ya `compose.yaml`). Ye YAML format me hoti hai, jo **spaces (indentation)** se kaam karti hai, **tab nahi.**

```yaml
services: # ← kaun kaun se containers
  naam1: ...
  naam2: ...

volumes: # ← kaun kaun se volumes
  naam:
```

Har **service** ek container hai.

### Compose ke andar kya kya likhte hain

| Key              | Matlab                             | `docker run` me kya tha       |
| ---------------- | ---------------------------------- | ----------------------------- |
| `image`          | Kaunsi image                       | image ka naam                 |
| `build`          | Image khud banao (Dockerfile se)   | `docker build`                |
| `container_name` | Container ka naam                  | `--name`                      |
| `ports`          | Port mapping                       | `-p`                          |
| `environment`    | Environment variables              | `-e`                          |
| `volumes`        | Volume / bind mount                | `-v`                          |
| `depends_on`     | Pehle kaun chalega                 | (khud dhyan rakhna padta tha) |
| `restart`        | Band ho toh dobara chalao          | `--restart`                   |
| `healthcheck`    | Container theek hai ya nahi dekhna | (Part 5 me detail)            |
| `networks`       | Kaunsa network                     | `--network`                   |

### 3.3 Spring Boot + MySQL ki Compose file

Project ke root folder me (jahan Part 3 wala `Dockerfile` hai) `docker-compose.yml` banao:

```yaml
services:
  mysql-db:
    image: mysql:8
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: company_db
    ports:
      - "3307:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test:
        ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-proot123"]
      interval: 10s
      timeout: 5s
      retries: 10

  order-service:
    build: .
    container_name: order-service
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: "jdbc:mysql://mysql-db:3306/company_db?allowPublicKeyRetrieval=true&useSSL=false"
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root123
    depends_on:
      mysql-db:
        condition: service_healthy

volumes:
  mysql_data:
```

### Is file ko samjho

**Service 1: `mysql-db`**

| Line                                 | Matlab                                                                                                                                  |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `image: mysql:8`                     | MySQL 8 ki image use karo                                                                                                               |
| `environment:`                       | `MYSQL_ROOT_PASSWORD` aur `MYSQL_DATABASE` do (Part 2)                                                                                  |
| `ports: "3307:3306"`                 | Bahar (Workbench) ke liye 3307, andar 3306. (Tumhari machine par agar MySQL pehle se 3306 par chal raha ho toh isse conflict nahi hoga) |
| `volumes: mysql_data:/var/lib/mysql` | Data ke liye volume (Section 1)                                                                                                         |
| `healthcheck`                        | Docker har 10 second me `mysqladmin ping` chalakar dekhta hai ki MySQL **sach me ready hai ya nahi**                                    |

**Service 2: `order-service`**

| Line                                                   | Matlab                                                               |
| ------------------------------------------------------ | -------------------------------------------------------------------- |
| `build: .`                                             | Image **khud banao**, current folder ke `Dockerfile` se              |
| `ports: "8080:8080"`                                   | App ko bahar se kholne ke liye                                       |
| `environment: SPRING_DATASOURCE_URL ... mysql-db:3306` | Database ka address **service ka naam** `mysql-db` (localhost nahi!) |
| `depends_on ... condition: service_healthy`            | **MySQL ke "healthy" hone ke baad hi** app shuru karo                |

**Neeche `volumes:`**

`mysql_data:` volume ko yahan declare karna padta hai, taaki Compose use bana de.

### Compose ne apne aap kya kiya (jo tumhe likhna nahi pada)

| Cheez            | Compose ne kya kiya                                                      |
| ---------------- | ------------------------------------------------------------------------ |
| **Network**      | Ek network **apne aap bana diya**, aur dono services ko us par daal diya |
| **Naam se baat** | **Service ka naam** (`mysql-db`, `order-service`) hi hostname ban gaya   |
| **Volume**       | `mysql_data` bana diya                                                   |
| **Order**        | `depends_on` ke hisaab se pehle MySQL, phir app                          |

Isliye `docker network create` likhne ki zarurat hi nahi padi.

### `depends_on` ka ek chhota jaal

`depends_on` **sirf ye dekhta hai ki container start hua ya nahi**, ye nahi ki **andar ki app taiyaar hai ya nahi.** MySQL container start ho gaya, par MySQL ko ready hone me 20-30 second lagte hain. Us beech app ne database ko bulaya toh error.

Isliye:

1. MySQL me **`healthcheck`** lagaya (wo batata hai ki asli me ready hai).
2. App me `depends_on` ke saath `condition: service_healthy` lagaya (healthy hone tak ruko).

(Healthcheck ki detail Part 5 me aayegi.)

### 3.4 Compose ke commands

Docker ke naye versions me command **`docker compose`** (beech me space) hai. Purane me `docker-compose` (hyphen) hota tha. Dono ka kaam wahi hai.

| Command                                | Kaam                                                             |
| -------------------------------------- | ---------------------------------------------------------------- |
| `docker compose up`                    | Sab kuch chalana (terminal me logs dikhte hain)                  |
| `docker compose up -d`                 | Sab kuch **background me** chalana                               |
| `docker compose up -d --build`         | **Image dobara banake** chalana (code badla ho toh)              |
| `docker compose ps`                    | Compose ke containers ki list                                    |
| `docker compose logs`                  | Saare containers ke logs                                         |
| `docker compose logs -f order-service` | Ek service ke live logs                                          |
| `docker compose stop`                  | Sab ko roko (hatao nahi)                                         |
| `docker compose start`                 | Roke hue ko dobara chalao                                        |
| `docker compose restart`               | Dobara chalao                                                    |
| `docker compose down`                  | Containers aur network **hata do** (**volume bachta hai**)       |
| `docker compose down -v`               | Containers, network aur **volumes bhi hata do** (data jaata hai) |
| `docker compose exec mysql-db bash`    | Service ke andar jaana                                           |
| `docker compose build`                 | Sirf images banana                                               |

**Ek zaruri baat:** Ye commands us folder me chalani hain jahan `docker-compose.yml` file hai.

### 3.5 Demo: poori app ek command se

**Folder me ye files hon:**

```
order-service/
├── Dockerfile              (Part 3 ka multi-stage wala)
├── docker-compose.yml      (upar wali)
├── pom.xml
└── src/
```

**Step 1: Sab chalao**

```
docker compose up -d --build
```

Pehli baar thoda lamba chalega (image banegi, MySQL download hogi).

**Step 2: Dekho kya chal raha hai**

```
docker compose ps
```

Dono containers `Up` hone chahiye, aur `mysql-db` ke saamne `healthy`.

**Step 3: App ke logs dekho**

```
docker compose logs -f order-service
```

"Started ... in ... seconds" dikhe toh app chal gayi. (`Ctrl + C` se logs dekhna band.)

**Step 4: API hit karo**

Browser ya Postman se `http://localhost:8080/...`

**Step 5: Workbench se database dekho**

Workbench me nayi connection: host `127.0.0.1`, **port `3307`**, user `root`, password `root123`. `company_db` dikhega, aur tumhari app ne jo tables banayi wo bhi.

**Step 6: Data bachega ya nahi, test karo**

```
docker compose down
```

Containers hat gaye. Ab:

```
docker compose up -d
```

App aur MySQL wapas aa gaye, aur **data wahi hai** (volume ki wajah se).

**Step 7: Poora saaf karna ho toh**

```
docker compose down -v
```

Ye volume bhi hata dega, toh **data chala jaayega.** Dhyan se chalana.

### 3.6 Compose ki kuch aur kaam ki cheezein

**Variables ko alag `.env` file me rakho** (password file me likhne ki jagah):

`.env` file (compose file ke saath):

```
DB_PASSWORD=root123
```

`docker-compose.yml` me:

```yaml
environment:
  MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
```

`.env` ko **Git me mat daalo** (`.gitignore` me likho).

**Container band ho toh apne aap dobara chalao:**

```yaml
restart: unless-stopped
```

**Environment variables ek file se:**

```yaml
env_file:
  - app.env
```

**Ek service ki kai copies (naam jaan lo):**

```
docker compose up -d --scale order-service=3
```

(Isme `container_name` aur fixed host port nahi hona chahiye, warna conflict hoga.)

### Microservices ki Compose file kaisi dikhti hai

Tumhare roadmap ke Microservices ka ek chhota roop:

```yaml
services:
  eureka-server:
    build: ./eureka-server
    ports:
      - "8761:8761"

  mysql-db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root123
    volumes:
      - mysql_data:/var/lib/mysql

  inventory-service:
    build: ./inventory-service
    environment:
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/
    depends_on:
      - eureka-server

  order-service:
    build: ./order-service
    ports:
      - "8080:8080"
    environment:
      EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/
    depends_on:
      - eureka-server
      - mysql-db

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"

volumes:
  mysql_data:
```

Dhyan do: Eureka ka address `localhost` nahi, **`eureka-server`** (service ka naam) hai. Sab services ek hi network par apne aap aa jaati hain. Ek `docker compose up -d` se **poora microservices system** chal jaata hai.

### `docker run` vs Compose

|                      | `docker run`             | Docker Compose                            |
| -------------------- | ------------------------ | ----------------------------------------- |
| **Kitne containers** | Ek ek karke              | **Sab ek saath**                          |
| **Config kahan**     | Lambi command me         | **Ek file me (Git me save kar sakte ho)** |
| **Network**          | Khud banana padta hai    | **Apne aap**                              |
| **Order sambhalna**  | Khud                     | `depends_on` se                           |
| **Dobara chalana**   | Poori command phir likho | `docker compose up`                       |
| **Teammate ko dena** | Commands bhejo           | **File do, ek command chalao**            |
| **Kab use**          | Ek chhota test           | **Kai containers wali app**               |

### Compose ki common dikkatein

| Error / Problem                                     | Wajah / Fix                                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `no configuration file provided: not found`         | Galat folder me ho. `docker-compose.yml` wale folder me jaao                         |
| YAML error (`mapping values are not allowed` jaisa) | **Spaces (indentation)** galat, ya **tab** use kiya. Sirf spaces (2 spaces)          |
| `service refers to undefined volume`                | `volumes:` ke neeche (service ke bahar) volume declare nahi kiya                     |
| `port is already allocated`                         | Host ka port pehle se use me. Alag host port do (`3307:3306`)                        |
| App start hote hi `Communications link failure`     | MySQL ready nahi tha. `healthcheck` + `depends_on: condition: service_healthy` lagao |
| App `localhost` se DB dhundh rahi hai               | URL me `mysql-db` (service ka naam) likho                                            |
| Code badla par purana chal raha hai                 | `docker compose up -d --build` se image dobara banao                                 |
| `container name already in use`                     | Purana container bacha hai. `docker rm -f <naam>` ya `docker compose down`           |
| Data gaya                                           | `down -v` chalaya, ya volume nahi lagaya                                             |
| Naye password se connect nahi ho raha               | Volume me purana data hai. `docker compose down -v` karke naya shuru karo            |

---

## Poori kahani ek saath

```
Volume     →  Data bachaata hai (container hata, data safe)
Network    →  Containers aapas me naam se baat karte hain
Compose    →  Ye sab ek file me, ek command se

┌─────────────────────── docker-compose.yml ───────────────────────┐
│                                                                  │
│   Network (apne aap)                                             │
│   ┌──────────────────┐   mysql-db:3306   ┌──────────────────┐   │
│   │  order-service   │ ────────────────► │     mysql-db     │   │
│   │  (Spring Boot)   │                   │      (MySQL)     │   │
│   └────────┬─────────┘                   └────────┬─────────┘   │
│            │ 8080                                 │ 3307         │
│            │                              ┌───────▼────────┐    │
│            │                              │ Volume          │    │
│            │                              │ mysql_data      │    │
│            │                              └────────────────┘    │
└────────────┼───────────────────────────────────────┼─────────────┘
             ▼                                       ▼
        Browser/Postman                          Workbench
        localhost:8080                           localhost:3307
```

---

## Practice karo

**Volumes:**

1. MySQL ko **bina volume** ke chalao, table banao, `docker rm -f`, phir chalao. Data gaya dekho.
2. Ab **named volume** (`-v mysql_data:/var/lib/mysql`) ke saath wahi karo. Is baar data bachna chahiye.
3. `docker volume ls` aur `docker volume inspect mysql_data` chalao.
4. Nginx ke saath **bind mount** karke apni HTML file dikhao, aur file badalke browser refresh karo.

**Networking:** 5. `docker network create app-net` banao, MySQL ko us par chalao. 6. Doosra container (`mysql:8` image se) `mysql -h mysql-db ...` chalakar naam se connect karke dekho. 7. **Jaan-boojh ke galti:** Wo doosra container `--network` ke bina chalao aur `mysql-db` se connect karne ki koshish karo. Error padho (`Unknown host`). 8. `docker network inspect app-net` me dekho kaun kaun jude hain.

**Compose:** 9. Apni Spring Boot app + MySQL ki `docker-compose.yml` likho (upar wali ko apne project ke hisaab se badlo). 10. `docker compose up -d --build` chalao, aur `docker compose ps` dekho. 11. API hit karo aur Workbench (port 3307) se database dekho. 12. `docker compose down` ke baad `up -d` se dekho ki data bacha. 13. `docker compose down -v` ke baad dekho ki data gaya. 14. **Jaan-boojh ke galti:** App ke URL me `localhost` likh do aur logs me error dekho. Phir `mysql-db` karo.

---

## Quick Revision

| Topic                                           | Ek line me                                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Data kyu jaata hai                              | Container ki likhne wali layer temporary hai, container hata toh data gaya                  |
| **Volume**                                      | Container ke bahar ki storage jagah, container hatne par bhi data bacha rehta hai           |
| Volume ke types                                 | Named volume, Bind mount, tmpfs                                                             |
| **Named volume**                                | Docker sambhalta hai, naam dete ho. **Database ke liye**                                    |
| **Bind mount**                                  | Apni machine ka asli folder container se jodna. **Development ke liye**                     |
| Syntax                                          | `-v kahan_se:kahan_tak` (pehla hissa bahar ka)                                              |
| MySQL ka data folder                            | `/var/lib/mysql`                                                                            |
| `docker volume ls` / `inspect` / `rm` / `prune` | Volumes ki list / detail / hataana / bekaar hataana                                         |
| `docker rm`                                     | Container hataata hai, **volume nahi**                                                      |
| `:ro`                                           | Read-only mount                                                                             |
| MySQL aur purane volume ka password             | Purana data hai toh naya `MYSQL_ROOT_PASSWORD` nahi lagta                                   |
| Container ke andar `localhost`                  | Wo container khud, doosra nahi                                                              |
| **Docker Network**                              | Virtual network, jude containers aapas me baat kar sakte hain aur naam se dhundh sakte hain |
| bridge / host / none                            | Private network (common) / machine ka network / koi network nahi                            |
| **User-defined bridge**                         | Container naam se milte hain. Default `bridge` me nahi                                      |
| `docker network create` / `ls` / `inspect`      | Network banana / list / detail                                                              |
| `--network app-net`                             | Container ko us network par chalana                                                         |
| Container se container                          | `container_ka_naam:andar_wala_port`                                                         |
| Machine se container                            | `localhost:bahar_wala_port` (`-p` se)                                                       |
| `-p` kiske liye                                 | Sirf **bahar se** aane ke liye. Containers aapas me `-p` nahi use karte                     |
| DB ko bahar nahi dikhana                        | `-p` mat lagao (security)                                                                   |
| `allowPublicKeyRetrieval=true&useSSL=false`     | MySQL 8 root user ke JDBC URL me aksar zaruri                                               |
| Machine ko container se bulana                  | `host.docker.internal`                                                                      |
| **Docker Compose**                              | Kai containers ko ek YAML file me likhke ek command se chalana                              |
| File ka naam                                    | `docker-compose.yml` (ya `compose.yaml`)                                                    |
| YAML                                            | Sirf spaces (indentation), tab nahi                                                         |
| `services`                                      | Har service ek container                                                                    |
| `image` / `build`                               | Ready image / Dockerfile se khud banao                                                      |
| `ports`, `environment`, `volumes`               | `-p`, `-e`, `-v` ka Compose roop                                                            |
| Compose ka network                              | Apne aap banta hai, **service ka naam hi hostname**                                         |
| `depends_on`                                    | Order batata hai, par **sirf start hone tak** dekhta hai                                    |
| `healthcheck` + `condition: service_healthy`    | App tab shuru ho jab dependency sach me ready ho                                            |
| `docker compose up -d --build`                  | Sab chalao (background me, image dobara banake)                                             |
| `docker compose down`                           | Containers aur network hatao, **volume bachta hai**                                         |
| `docker compose down -v`                        | Volume bhi hatao, **data jaata hai**                                                        |
| `docker compose logs -f <service>`              | Ek service ke live logs                                                                     |
| `.env` file                                     | Variables ko Compose file se alag rakhna (Git me nahi)                                      |
| Microservices me                                | Eureka ka address `eureka-server:8761` (service ka naam)                                    |

# Docker (Part 2): Commands, Port Mapping, Environment Variables

**Is file me 3 topics hain:**

1. Docker Commands
2. Port Mapping
3. Environment Variables
4. Ek asli demo: MySQL ko Docker me chalake Workbench se connect karna

Part 1 me humne dekha tha ki **Image** ek template hai aur **Container** us image se bana chalta hua dabba. Ab hum khud commands chalayenge. Is file me tumhe **terminal kholke saath me karna hai**, sirf padhna kaafi nahi hai.

---

## 0. Pehle check: Docker chal raha hai ya nahi

1. **Docker Desktop** kholo aur wait karo jab tak neeche "Engine running" jaisa dikhe (Windows par ek whale ka icon).
2. Terminal (ya PowerShell / Command Prompt) kholo aur ye likho:

```
docker --version
```

Kuch aisa dikhna chahiye: `Docker version 27.x.x, build ...`

3. Ab pehla container chalao:

```
docker run hello-world
```

Kuch lines dikhengi, jisme likha hoga: **"Hello from Docker! This message shows that your installation appears to be working correctly."**

### Is ek command ne kya kiya

```
1. Docker ne dekha: hello-world image mere paas nahi hai
2. Docker Hub se image download ki (pull)
3. Us image se container banaya
4. Container chala, message print kiya
5. Kaam khatam hote hi container band ho gaya
```

Part 1 me jo "container apna kaam khatam hote hi band ho jaata hai" padha tha, ye wahi hai.

**Agar error aaye:** "Cannot connect to the Docker daemon" ya "docker daemon is not running" aaye toh Docker Desktop abhi chalu nahi hua. Use kholo aur thoda wait karo. Windows par ye bhi dhyan rakho ki Docker Desktop ko virtualization (WSL2) chahiye hota hai.

---

## 1. Docker Commands

### Pehle ek baat: command ka pattern

Zyada tar commands is tarah ke hote hain:

```
docker  <kis cheez par>  <kya karna hai>
```

Jaise `docker image ls` (images ki list) ya `docker container ls` (containers ki list). Ye lamba tareeka hai, aur sabko chhota roop bhi milta hai (`docker images`, `docker ps`). Hum chhote roop hi use karenge, kyunki sab wahi likhte hain.

### 1.1 Images ke commands

| Command               | Kaam                                    |
| --------------------- | --------------------------------------- |
| `docker pull nginx`   | Docker Hub se image download karna      |
| `docker pull mysql:8` | Ek khaas version download karna         |
| `docker images`       | Machine par jitni images hain unki list |
| `docker rmi nginx`    | Image hataana (`rmi` = remove image)    |

```
docker pull nginx
docker images
```

`docker images` ka output kuch aisa hoga:

```
REPOSITORY   TAG      IMAGE ID       CREATED        SIZE
nginx        latest   a1b2c3d4e5f6   2 weeks ago    190MB
hello-world  latest   d2c94e258dcb   1 year ago     13.3kB
```

**Dhyan:** Image tab tak nahi hat sakti jab tak uska koi container (chalta ya band) bana hua ho. Pehle container hatao.

### 1.2 `docker run`: container banana aur chalana

Sabse zaruri command. Ye teen kaam ek saath karta hai:

```
docker run  =  image download (agar nahi hai)  +  container banao  +  container start karo
```

Syntax:

```
docker run  [options]  image_ka_naam
```

### `docker run` ke options (flags)

| Option   | Matlab                                                                        | Example                       |
| -------- | ----------------------------------------------------------------------------- | ----------------------------- |
| `-d`     | **Detached**: container ko **background** me chalao (terminal free rehta hai) | `docker run -d nginx`         |
| `--name` | Container ko **naam** do (warna Docker random naam deta hai)                  | `--name web`                  |
| `-p`     | Port mapping (agle section me)                                                | `-p 8080:80`                  |
| `-e`     | Environment variable (is file ke aakhri section me)                           | `-e KEY=value`                |
| `--rm`   | Container band hote hi **apne aap hata do**                                   | `docker run --rm hello-world` |
| `-it`    | **Interactive**: container ke andar terminal chahiye                          | `docker run -it ubuntu bash`  |
| `-v`     | Volume (baad me aayega)                                                       |                               |

### Pehla asli container: nginx

nginx ek **web server** hai. Abhi bas ise ek chalta hua container samjho.

```
docker run -d --name web nginx
```

Ye command ek lambi ID print karegi (container ID). Matlab container ban gaya aur background me chal raha hai.

### 1.3 Containers dekhne aur sambhalne ke commands

| Command                     | Kaam                                               |
| --------------------------- | -------------------------------------------------- |
| `docker ps`                 | **Chalte hue** containers ki list                  |
| `docker ps -a`              | **Saare** containers (band wale bhi)               |
| `docker stop web`           | Container ko **band** karna                        |
| `docker start web`          | Band container ko **dobara chalana**               |
| `docker restart web`        | Band karke dobara start                            |
| `docker rm web`             | **Band** container ko hataana                      |
| `docker rm -f web`          | Chalte hue container ko bhi **zabardasti** hataana |
| `docker logs web`           | Container ke **logs** dekhna                       |
| `docker logs -f web`        | Logs ko **live** dekhna (Ctrl + C se band)         |
| `docker logs --tail 20 web` | Sirf aakhri 20 lines                               |
| `docker exec -it web bash`  | Chalte container ke **andar** terminal kholna      |
| `docker stats`              | Containers kitna CPU aur memory use kar rahe hain  |
| `docker inspect web`        | Container ki poori detail (JSON me)                |

### Ab ek ek karke try karo

**Chalte hue container dekho:**

```
docker ps
```

```
CONTAINER ID   IMAGE   COMMAND                  CREATED          STATUS          PORTS    NAMES
a1b2c3d4e5f6   nginx   "/docker-entrypoint.…"   10 seconds ago   Up 9 seconds    80/tcp   web
```

| Column       | Matlab                        |
| ------------ | ----------------------------- |
| CONTAINER ID | Container ki ID (chhoti form) |
| IMAGE        | Kaunsi image se bana          |
| STATUS       | `Up` matlab chal raha hai     |
| PORTS        | Port ki jaankari              |
| NAMES        | Container ka naam (`web`)     |

**Logs dekho:**

```
docker logs web
```

nginx ke start hone ke messages dikhenge.

**Container ke andar jao:**

```
docker exec -it web bash
```

Ab tum container ke **andar** ho. Prompt badal jaayega (`root@a1b2c3d4e5f6:/#`). Kuch commands try karo:

```
ls
pwd
exit
```

`exit` likhte hi wapas apne terminal me. Container chalta rehta hai.

(`exec` ka matlab: chalte hue container me ek command chalana. `-it` isliye, taaki terminal interactive ho. Agar image me `bash` na ho (jaise alpine wali images), toh `sh` likho.)

**Band karo, dobara chalao, hata do:**

```
docker stop web
docker ps            (ab web nahi dikhega)
docker ps -a         (ab web dikhega, STATUS "Exited")
docker start web
docker stop web
docker rm web
docker ps -a         (ab web nahi hai)
```

### Container ke naam ya ID kuch bhi use kar sakte ho

```
docker stop web              ← naam se
docker stop a1b2c3d4e5f6     ← pooori ID se
docker stop a1b           ← ID ke shuru ke kuch akshar (jab tak koi doosra container same akshar se shuru na ho)
```

### Part 1 ki baat ko khud dekho: container kaam khatam hote hi band

```
docker run ubuntu
docker ps -a
```

`ubuntu` ke container ke paas koi kaam nahi tha, toh wo turant band ho gaya. `docker ps -a` me STATUS `Exited (0)` dikhega. (`0` ka matlab: bina error ke khatam hua.)

Ab ek aisa chalao jo zinda rahe:

```
docker run -it ubuntu bash
```

Ab tum ubuntu container ke andar ho, kyunki `bash` ek chalta hua kaam hai. `exit` likho toh bash khatam, aur container band.

### 1.4 Safai ke commands

Bahut saare containers aur images ban jaate hain. Inhe saaf karte hain.

| Command                  | Kaam                                             |
| ------------------------ | ------------------------------------------------ |
| `docker container prune` | Saare **band** containers hataana                |
| `docker image prune`     | Bina naam wali (dangling) images hataana         |
| `docker system prune`    | Band containers, extra images, sab ek saath saaf |

**Dhyan:** `prune` se jo hata, wo wapas nahi aata. Command chalane par Docker confirm poochhta hai (`y` likhna padta hai). Dhyan se padhke `y` likho.

### Commands ka cheat sheet

| Kaam                                             | Command                          |
| ------------------------------------------------ | -------------------------------- |
| Image download                                   | `docker pull mysql:8`            |
| Images ki list                                   | `docker images`                  |
| Container chalana (background me, naam ke saath) | `docker run -d --name web nginx` |
| Chalte containers                                | `docker ps`                      |
| Saare containers                                 | `docker ps -a`                   |
| Band karna                                       | `docker stop web`                |
| Dobara chalana                                   | `docker start web`               |
| Logs                                             | `docker logs web`                |
| Container ke andar jaana                         | `docker exec -it web bash`       |
| Container hataana                                | `docker rm web` (ya `-f`)        |
| Image hataana                                    | `docker rmi nginx`               |

---

## 2. Port Mapping

### Pehle problem

Ek baar phir nginx chalao:

```
docker run -d --name web nginx
```

nginx container ke **andar port 80** par chal raha hai. Ab browser me `http://localhost:80` ya `http://localhost` kholo.

**Kuch nahi khulega.**

### Aisa kyu hota hai

Container ka **apna alag network** hota hai (jo hum ne Part 1 me dekha tha ki container alag-thalag hota hai). Container ke andar ka port 80 container ke andar hi band hai. Tumhari machine (host) ko wo dikhta hi nahi.

```
Tumhara browser (host)          Container
                                ┌────────────────────┐
localhost:80  ───────✗────────► │ nginx (port 80)    │
(rasta band hai)                │ (andar band dabbe) │
                                └────────────────────┘
```

### Hotel ke extension ka example

Ek hotel me tumhe room 80 me rehne wale se baat karni hai. Tum seedha room 80 tak nahi ja sakte. Reception par jaate ho, wo kehta hai: **"Reception ka extension 8080 dial karo, main use room 80 se jod dunga."**

Waise hi hum Docker se kehte hain: **"Meri machine ke port 8080 ko container ke port 80 se jod do."**

**Isi kaam ka asli naam hai: Port Mapping.**

> **Port Mapping** matlab host machine ke ek port ko container ke ek port se jodna, taaki bahar se container tak pahunch sake.

(Hotel ka example sirf samjhane ke liye tha. Aage hum "Port Mapping" bolenge.)

### Syntax: `-p HOST_PORT:CONTAINER_PORT`

```
docker run -p  8080  :  80  nginx
                 ↑       ↑
         host ka port    container ka port
         (jo tum         (jo app ke andar
          browser me      chal raha hai)
          likhoge)
```

**Yaad rakhne ka tareeka:** `-p bahar:andar`. **Pehla number bahar (tumhari machine) ka, doosra number andar (container) ka.**

```
Tumhara browser  ──►  localhost:8080  ══(mapping)══►  Container ka port 80  ──►  nginx
```

### Demo

Pehle purana container hataao (naam wahi hai, isliye):

```
docker rm -f web
```

Ab port mapping ke saath chalao:

```
docker run -d --name web -p 8080:80 nginx
```

Browser me kholo: **`http://localhost:8080`**

**"Welcome to nginx!"** ka page dikhna chahiye. Tumhara pehla container jo browser se khula.

Ab `docker ps` dekho:

```
PORTS
0.0.0.0:8080->80/tcp
```

Iska matlab: host ke har address ke port 8080 se container ke port 80 tak.

### Alag host port: container ka port badalna nahi padta

```
docker rm -f web
docker run -d --name web -p 9090:80 nginx
```

Ab `http://localhost:9090`. Container ke andar wahi port 80, bas bahar ka number badla.

### Ek image, kai containers, alag ports

Ek hi image se do containers, par bahar ke alag ports:

```
docker run -d --name web1 -p 8081:80 nginx
docker run -d --name web2 -p 8082:80 nginx
```

`http://localhost:8081` aur `http://localhost:8082`, dono alag containers hain. Isi se hum ek hi service ki kai copies chala sakte hain (jaise microservices me).

**Kyu alag host ports zaruri hain:** Do containers ek hi host port (jaise dono 8080) nahi le sakte. Container ke andar wale port same ho sakte hain (dono ke andar 80), par bahar ke alag hone chahiye.

### Port mapping dekhna

```
docker port web1
```

Output: `80/tcp -> 0.0.0.0:8081`

### Spring Boot ka example

Maan lo tumhari Spring Boot app container ke andar **port 8080** par chalti hai (default). Tum use bahar se 9090 par kholna chahte ho:

```
docker run -d --name order-service -p 9090:8080 order-service-image
```

Phir `http://localhost:9090/orders/...`. App ko pata bhi nahi chalta ki bahar ka port alag hai, wo andar 8080 hi samajhti hai.

### Kuch aur tareeke (naam jaan lo)

| Option                 | Matlab                                                                     |
| ---------------------- | -------------------------------------------------------------------------- |
| `-p 8080:80`           | Sabse common                                                               |
| `-p 127.0.0.1:8080:80` | Sirf **apni hi machine** se khulega, network ke doosre log nahi dekh sakte |
| `-P` (capital)         | Docker khud koi random host port de deta hai                               |

### Port mapping ki common galtiyan

| Problem                                                   | Wajah / Fix                                                                                                                       |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | Host ka port 8080 pehle se kisi container ya program ne le rakha hai. Alag host port lo (`-p 8081:80`) ya purana container hataao |
| Browser me kuch nahi khula                                | `-p` lagaya hi nahi, ya andar ka port galat likha (app andar 80 pe nahi, 8080 pe chal rahi hai)                                   |
| Left aur right ulta likha                                 | `-p andar:bahar` ho gaya. Hamesha `-p bahar:andar`                                                                                |
| Container band ho gaya, isliye port nahi khul raha        | `docker ps` se dekho container chal raha hai ya nahi                                                                              |

---

## 3. Environment Variables

### Pehle problem

Tumne ek Spring Boot app ka image banaya. Usme database ka address aur password chahiye. Ye cheezein alag alag jagah par alag hoti hain:

```
Tumhare laptop pe:     DB password = "test123", host = localhost
Server (production):   DB password = "Xy#92kP...", host = db.company.com
```

Agar password **image ke andar hi likh diya**, toh:

- Har jagah ke liye alag image banani padegi.
- Password image me ghus gaya, jo kisi ko bhi dikh sakta hai.

Hum chahte hain ki **image ek hi rahe, aur config (password, address) bahar se alag alag do.**

Ye wahi baat hai jo tumne Spring Boot ke **Externalized Configuration** me padhi thi: config code ke bahar rakho. Docker me ye kaam **Environment Variables** se hota hai.

> **Environment Variable** ek naam aur value ki jodi hai (`KEY=value`), jo container ko chalate waqt bahar se di jaati hai, aur container ke andar ki app use padh sakti hai.

### Syntax: `-e KEY=VALUE`

```
docker run -e NAAM=value image_ka_naam
```

### Ek chhota demo

```
docker run --rm -e GREETING=namaste ubuntu printenv GREETING
```

Output: `namaste`

Kya hua:

- `-e GREETING=namaste` se container ke andar `GREETING` naam ka variable ban gaya.
- `printenv GREETING` ne use print kiya.
- `--rm` ki wajah se kaam khatam hote hi container hat gaya.

**Chalte container ke saare variables dekhna:**

```
docker exec web env
```

### Kai variables ek saath

```
docker run -e KEY1=value1 -e KEY2=value2 image_ka_naam
```

### Variables ek file se (`--env-file`)

Bahut saare variables ho toh ek file me likho. Ek file `db.env` banao:

```
MYSQL_ROOT_PASSWORD=root123
MYSQL_DATABASE=company_db
```

Phir:

```
docker run --env-file db.env mysql:8
```

**Dhyan:** Is file me password hai, isliye isse **Git par kabhi push mat karo** (`.gitignore` me daalo).

### Asli use: MySQL image environment variables se kaam karta hai

MySQL ki official image **kuch environment variables padhti hai** aur uske hisaab se khud ko setup karti hai:

| Variable              | Kaam                                          |
| --------------------- | --------------------------------------------- |
| `MYSQL_ROOT_PASSWORD` | Root user ka password. **Ye dena zaruri hai** |
| `MYSQL_DATABASE`      | Shuru me ek database apne aap bana do         |
| `MYSQL_USER`          | Ek naya user banao                            |
| `MYSQL_PASSWORD`      | Us naye user ka password                      |

**Galti karke dekho (seekhne ke liye):** Bina password ke chalao:

```
docker run --name bad-db mysql:8
```

Ye turant band ho jaayega. Dekho kyu:

```
docker logs bad-db
```

Error dikhega ki password ke liye `MYSQL_ROOT_PASSWORD` (ya koi aur option) dena zaruri hai. Safai ke liye:

```
docker rm bad-db
```

Ye ek achhi aadat hai: **container band ho jaaye toh sabse pehle `docker logs` dekho.**

### Spring Boot me environment variables

Spring Boot environment variables ko apne aap padh leta hai. Properties ke naam ko **BADE AKSHAR aur underscore** me likhte hain:

| `application.properties`     | Environment variable         |
| ---------------------------- | ---------------------------- |
| `server.port`                | `SERVER_PORT`                |
| `spring.datasource.url`      | `SPRING_DATASOURCE_URL`      |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` |

Isse tum bina image badle config badal sakte ho:

```
docker run -d -p 9090:9090 -e SERVER_PORT=9090 -e SPRING_DATASOURCE_PASSWORD=secret order-service-image
```

Environment variable `application.properties` ki value ko **override** karta hai (ye priority wali baat tumne externalized configuration me padhi thi).

### Ek zaruri chetavani (aage ke topic ke liye)

Agar tumhari Spring Boot app **ek container** me hai aur MySQL **doosre container** me, toh app ke andar `SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/...` **kaam nahi karega.** Container ke andar `localhost` ka matlab "wahi container khud" hota hai, doosra container nahi.

Iska hal **Docker Networking** aur **Docker Compose** me aayega. Abhi bas ye jaan lo.

### Environment variables ki dhyan rakhne wali baatein

| Baat                                                   | Explanation                                                                                                                    |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **Password command history me dikhta hai**             | `docker run -e PASSWORD=...` terminal ki history me save hota hai. Real projects me secrets ka alag tareeka hota hai (baad me) |
| **`.env` file Git me nahi**                            | Hamesha `.gitignore` me                                                                                                        |
| **Sabko dikh sakta hai**                               | `docker inspect` se container ke variables dikh jaate hain, isliye bahut hi secret cheez ke liye secrets use karo              |
| **Container chalne ke baad variable nahi badal sakte** | Badalna ho toh container hatake naya chalao                                                                                    |

---

## 4. Asli demo: MySQL ko Docker me chalao

Ab tak ke saare topics ek saath use karenge. Tum MySQL **install kiye bina** ek chalta hua database paoge, aur apne Workbench se usse connect karoge. (Ye tumhare database ke practice me bhi kaam aayega.)

### Step 1: MySQL chalao

```
docker run -d --name mysql-db -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=company_db -p 3306:3306 mysql:8
```

Isko tod ke samjho:

| Hissa                            | Matlab                                                    |
| -------------------------------- | --------------------------------------------------------- |
| `-d`                             | Background me                                             |
| `--name mysql-db`                | Container ka naam                                         |
| `-e MYSQL_ROOT_PASSWORD=root123` | Root ka password `root123`                                |
| `-e MYSQL_DATABASE=company_db`   | `company_db` naam ka database bana do                     |
| `-p 3306:3306`                   | Host ka 3306 container ke 3306 se (MySQL ka default port) |
| `mysql:8`                        | Image aur uska version                                    |

Pehli baar image download hogi, toh thoda time lagega.

### Step 2: Wait karo jab tak MySQL ready na ho

MySQL ko start hone me kuch second (kabhi 20-30) lagte hain. Logs live dekho:

```
docker logs -f mysql-db
```

Jab neeche ki line dikhe (aur port `3306` likha ho), toh MySQL ready hai:

```
... ready for connections. Version: '8.x.x'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306 ...
```

(Ye line shuru me do baar aa sakti hai. Pehli baar setup ke dauraan aati hai, doosri asli wali hai jisme `port: 3306` hota hai.) Ab `Ctrl + C` dabao (sirf logs dekhna band hoga, container chalta rahega).

### Step 3: MySQL Workbench se connect karo

1. Workbench kholo. **MySQL Connections** ke paas **+** dabao.
2. **Hostname:** `127.0.0.1`
3. **Port:** `3306`
4. **Username:** `root`
5. **Test Connection** dabao, password `root123` daalo.
6. Success aaye toh **OK**, phir connection par double click.

Left me `company_db` dikhna chahiye (jo humne `MYSQL_DATABASE` se banwaya tha).

**Agar Workbench connect nahi ho raha:**

- Tumhari machine par **pehle se MySQL installed** hai aur wo bhi 3306 par chal raha hai, toh conflict hoga. Us case me container ko alag port par chalao:

```
docker rm -f mysql-db
docker run -d --name mysql-db -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=company_db -p 3307:3306 mysql:8
```

Phir Workbench me port `3307`.

- Container abhi start ho raha hai: `docker logs mysql-db` me "ready for connections" ka wait karo.

### Step 4: Container ke andar se bhi chalao (bina Workbench ke)

```
docker exec -it mysql-db mysql -uroot -p
```

Password poochhe toh `root123`. Prompt `mysql>` aayega:

```sql
SHOW DATABASES;
USE company_db;
CREATE TABLE test (id INT, name VARCHAR(20));
INSERT INTO test VALUES (1, 'Aman');
SELECT * FROM test;
exit
```

### Step 5: Container band karke dobara chalao (data bachega)

```
docker stop mysql-db
docker start mysql-db
```

Thoda wait karo, phir `SELECT * FROM test;` chalao. **Data wahi hai**, kyunki container **band** hua tha, hata nahi tha.

### Step 6: Container hatake dekho (data jaayega)

```
docker rm -f mysql-db
```

Ab wahi command (Step 1) se naya container banao aur `SELECT * FROM test;` karo. **Table nahi milegi**, `company_db` khaali hai.

Ye wahi baat hai jo Part 1 me padhi thi: **container delete hua toh uska data bhi gaya.** Iska samadhan **Volumes** hai, jo agle topic me aayega, aur MySQL ko Docker me real kaam me use karne se pehle ye zaruri hai.

### Step 7: Safai

```
docker rm -f mysql-db
```

---

## Common errors

| Error / Problem                                         | Wajah / Fix                                                                                                                       |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `Cannot connect to the Docker daemon`                   | Docker Desktop chalu nahi hua. Use kholo aur wait karo                                                                            |
| `port is already allocated`                             | Host ka wo port pehle se kisi aur ne liya hai. Alag host port lo (`-p 3307:3306`)                                                 |
| `Conflict. The container name "/web" is already in use` | Us naam ka container pehle se hai. `docker rm -f web` karo                                                                        |
| Container turant band ho gaya                           | `docker logs <naam>` dekho. Aksar koi zaruri variable missing (jaise `MYSQL_ROOT_PASSWORD`), ya container ka koi kaam hi nahi tha |
| `No such container`                                     | Naam ya ID galat. `docker ps -a` se dekho                                                                                         |
| `docker rmi` fail (image in use)                        | Us image ka koi container abhi bhi hai. Pehle container hataao                                                                    |
| `Access denied for user 'root'`                         | Password galat                                                                                                                    |
| `Can't connect to MySQL server`                         | MySQL abhi start ho raha hai, ya port galat                                                                                       |
| Image download fail                                     | Internet check karo, ya Docker Hub ka limit                                                                                       |
| Windows par Docker start nahi ho raha                   | Virtualization (WSL2) enable karni padti hai                                                                                      |

---

## Practice karo

Ye sab khud karke dekho:

1. `docker run hello-world` chalao, aur `docker ps -a` me dekho ki wo `Exited (0)` hai.
2. `nginx` ko `-d`, `--name web` aur `-p 8080:80` se chalao, aur browser me kholo.
3. Wahi nginx ek **doosre port** (`-p 9090:80`) par bhi chalao (naya naam do). Dono browser me kholo.
4. `docker logs web` dekho, aur `docker exec -it web bash` se andar jaake `ls` karo.
5. Container ko `stop`, `start`, aur phir `rm -f` karo. Har step ke baad `docker ps -a` dekho.
6. `docker run -it ubuntu bash` chalao, andar `exit` likho, aur `docker ps -a` me dekho.
7. `docker run --rm -e MY_NAME=<apna naam> ubuntu printenv MY_NAME` chalao.
8. MySQL ko bina `MYSQL_ROOT_PASSWORD` ke chalao, `docker logs` se error padho, phir sahi tareeke se chalao.
9. Section 4 ka poora MySQL demo karo, aur Workbench se `company_db` me ek table banao.
10. `docker stop` aur `docker start` ke baad data check karo. Phir `docker rm -f` ke baad check karo.

---

## Quick Revision

| Topic                               | Ek line me                                                                       |
| ----------------------------------- | -------------------------------------------------------------------------------- |
| `docker --version`                  | Docker install check                                                             |
| `docker run hello-world`            | Pehla test container                                                             |
| **`docker run`**                    | Image download (agar nahi hai) + container banao + start                         |
| `-d`                                | Background me chalao (detached)                                                  |
| `--name`                            | Container ko naam do                                                             |
| `-it`                               | Container ke andar interactive terminal                                          |
| `--rm`                              | Band hote hi container hata do                                                   |
| `docker pull`                       | Image download                                                                   |
| `docker images`                     | Images ki list                                                                   |
| `docker rmi`                        | Image hataana                                                                    |
| `docker ps`                         | Chalte containers                                                                |
| `docker ps -a`                      | Saare containers (band wale bhi)                                                 |
| `docker stop` / `start` / `restart` | Container band / chalu / dobara                                                  |
| `docker rm`                         | Band container hataana (`-f` se chalta hua bhi)                                  |
| `docker logs`                       | Container ke logs (`-f` live, `--tail N` aakhri N lines)                         |
| `docker exec -it <naam> bash`       | Chalte container ke andar terminal                                               |
| `docker stats` / `inspect`          | CPU-memory / poori detail                                                        |
| `prune` commands                    | Band containers, extra images saaf karna (dhyan se)                              |
| Container band kyu ho jaata hai     | Uska main kaam khatam hua ya error aaya, `docker logs` dekho                     |
| **Port Mapping**                    | Host ke port ko container ke port se jodna taaki bahar se pahunch sake           |
| `-p bahar:andar`                    | `-p 8080:80` matlab host ka 8080 → container ka 80                               |
| Port mapping ke bina                | Container ke andar ki app bahar se nahi khulti                                   |
| Do containers, same host port       | Nahi ho sakta, host ke port alag hone chahiye                                    |
| `docker port <naam>`                | Mapping dekhna                                                                   |
| **Environment Variable**            | Container ko bahar se di gayi `KEY=value` config                                 |
| `-e KEY=VALUE`                      | Ek variable dena                                                                 |
| `--env-file`                        | File se kai variables dena (Git me mat daalo)                                    |
| Image ek, config alag               | Environment variables se alag-alag jagah ka config                               |
| MySQL image ke variables            | `MYSQL_ROOT_PASSWORD` (zaruri), `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` |
| Spring Boot aur env vars            | `spring.datasource.url` → `SPRING_DATASOURCE_URL` (override karta hai)           |
| Container ke andar `localhost`      | Wo container khud, doosra container nahi (Networking/Compose me hal)             |
| Container stop/start                | Data bacha rehta hai                                                             |
| Container `rm`                      | Data chala jaata hai (hal: Volumes)                                              |

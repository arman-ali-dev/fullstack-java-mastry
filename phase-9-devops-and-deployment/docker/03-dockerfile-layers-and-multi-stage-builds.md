# Docker (Part 3): Troubleshooting, Dockerfile, Layers aur Multi-stage Builds

## 1. Troubleshooting Containers

Containers me kabhi na kabhi kuch toot-ta hai: container band ho jaata hai, browser me page nahi khulta, ya app chal hi nahi rahi. Isliye pehle ye seekhte hain ki **dikkat ko dhundhte kaise hain.** Iske baad Dockerfile likhte waqt galtiyan hongi, toh ye kaam aayega.

### Ek hi tareeka: upar se neeche chalo

Har baar is order me dekho:

```
Step 1:  docker ps -a            →  container chal raha hai ya band hai?
Step 2:  docker logs <naam>      →  app ne kya kaha? (sabse zyada kaam ka)
Step 3:  Exit code dekho         →  kaise band hua?
Step 4:  docker inspect <naam>   →  config theek hai? (ports, env, mounts)
Step 5:  docker exec -it <naam> sh →  andar jaake dekho
```

Zyada tar dikkat **Step 2 (logs)** me hi mil jaati hai.

### Step 1: container ki haalat dekho

```
docker ps -a
```

| STATUS         | Matlab                                      |
| -------------- | ------------------------------------------- |
| `Up 5 minutes` | Chal raha hai                               |
| `Exited (0)`   | Bina error ke khatam hua                    |
| `Exited (1)`   | Error ke saath band hua                     |
| `Exited (137)` | Zabardasti maara gaya (aksar memory khatam) |
| `Restarting`   | Baar baar crash karke restart ho raha hai   |

### Step 2: logs dekho

```
docker logs web                  # poore logs
docker logs --tail 50 web        # aakhri 50 lines
docker logs -f web               # live (Ctrl + C se band)
```

Spring Boot app me aksar yahan exception ya error ki wajah likhi hoti hai (jaise "Port already in use", "Cannot connect to database", "Could not find main class").

### Step 3: Exit code ka matlab

Container band hone par ek number deta hai, jise **exit code** kehte hain.

| Exit code     | Matlab                                                                   |
| ------------- | ------------------------------------------------------------------------ |
| `0`           | Sab theek, kaam khatam hua                                               |
| `1`           | App me error aaya (logs dekho)                                           |
| `125`         | Docker ka apna error (command galat)                                     |
| `126` / `127` | Command chali nahi / mili nahi (`ENTRYPOINT` galat)                      |
| `137`         | **Maara gaya (SIGKILL)**. Aksar **memory khatam** (OOM) ya `docker kill` |
| `139`         | Memory ka gambhir error (segmentation fault)                             |
| `143`         | Pyaar se band kiya gaya (`docker stop`)                                  |

Exit code seedha dekhna:

```
docker inspect --format "{{.State.ExitCode}}" web
docker inspect --format "{{.State.OOMKilled}}" web
```

Doosri command `true` de toh container **memory khatam hone** ki wajah se maara gaya.

### Step 4: inspect: poori detail

```
docker inspect web
```

Bahut lamba JSON aata hai. In hisson me dekho:

| Hissa                   | Kya dekhna hai                             |
| ----------------------- | ------------------------------------------ |
| `State`                 | `Status`, `ExitCode`, `OOMKilled`, `Error` |
| `Config.Env`            | Environment variables sahi hain?           |
| `NetworkSettings.Ports` | Port mapping sahi hai?                     |
| `Mounts`                | Volume lage hain? (Part 4 me)              |
| `HostConfig`            | Memory limit wagairah                      |

### Step 5: andar jaake dekho

```
docker exec -it web sh
```

(`bash` ho toh `bash`, nahi toh `sh`.) Andar `ls`, `env`, `pwd` se dekho ki files aur variables jaise tum soch rahe the waise hain ya nahi.

### Jo container turant band ho jaata hai, uske andar kaise jaayein

`docker exec` sirf **chalte** container me chalta hai. Container turant band ho jaata hai toh uske andar jaana mushkil hai. Iske liye ek trick: **uska normal kaam rok ke sirf shell chalao.**

```
docker run -it --entrypoint sh order-service:1.0
```

Ab image ke andar shell khul gaya, aur tum dekh sakte ho ki jar file (`ls /app`) hai ya nahi, wagairah.

### Memory ka masla

```
docker stats
```

Har container ka CPU aur memory dikhta hai. Memory limit lagakar test karna ho:

```
docker run -d -m 512m --name web nginx
```

`-m 512m` matlab maximum 512 MB. Isse zyada maangne par container (exit code 137) maara jaata hai.

### Aam dikkatein aur unka tareeka

| Dikkat                                       | Kahan dekho                      | Kya ho sakta hai                                                                       |
| -------------------------------------------- | -------------------------------- | -------------------------------------------------------------------------------------- |
| Container band ho gaya                       | `docker logs`, exit code         | App me error, zaruri variable missing                                                  |
| Container `Up` hai par browser me nahi khula | `docker ps` ka PORTS column      | `-p` nahi lagaya, ya andar ka port galat                                               |
| "port is already allocated"                  | Error message                    | Host ka wo port pehle se kisi ne le rakha hai                                          |
| Baar baar `Restarting`                       | `docker logs`                    | App start hote hi crash kar rahi hai                                                   |
| Exit code 137                                | `docker inspect` (`OOMKilled`)   | Memory kam, ya limit chhoti                                                            |
| "No such file" (jar nahi mili)               | `docker run -it --entrypoint sh` | `COPY` ka raasta galat                                                                 |
| App database se connect nahi kar rahi        | `docker logs`                    | Container ke andar `localhost` doosre container ko nahi dhoondhta (Part 4: Networking) |
| Image banate waqt fail                       | `docker build` ka output         | Dockerfile ki kisi line me galti                                                       |

### Troubleshooting ki aadat

1. **Pehle logs padho**, andaza mat lagao.
2. **Ek hi cheez badlo**, phir dobara try karo.
3. Error message ko **poora** padho, aur Google/search karo.
4. Container hatao aur naya banao agar shak ho (`docker rm -f`).

---

## 2. Writing Dockerfile for Spring Boot App

### Pehle problem

Ab tak tumne **dusron ki banayi images** chalayi (nginx, mysql). Ab tumhe **apni Spring Boot app** ko container me chalana hai. Iske liye apna **image** banana padega.

Image kaise banta hai? Docker ko batana padta hai: "Ek base lo, apna jar daalo, aur ye command chalao." Ye saari baatein ek file me likhte hain.

### Khane ki recipe ka example

Khana banane ki recipe me steps likhe hote hain: "Pehle ye saamaan lo, phir ye milao, phir ye pakao." Koi bhi us recipe ko follow karke wahi khana bana sakta hai.

**Image banane ki recipe ka asli naam hai: Dockerfile.**

> **Dockerfile** ek text file hai jisme **step by step instructions** likhe hote hain, jinse Docker ek image banata hai.

(Recipe sirf samjhane ke liye thi. Aage hum "Dockerfile" bolenge.)

```
Dockerfile  ──(docker build)──►  Image  ──(docker run)──►  Container
 (recipe)                       (naksha)                   (chalta dabba)
```

### Pehla Dockerfile

**Step 1: Jar file banao** (apne Spring Boot project me, terminal se)

```
mvn clean package -DskipTests
```

(Ya `./mvnw clean package -DskipTests`.) Isse `target` folder me ek jar file ban jaati hai (jaise `target/order-service-0.0.1-SNAPSHOT.jar`).

**Step 2: Project ke root folder me `Dockerfile` naam ki file banao** (koi extension nahi, `.txt` bhi nahi):

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Java ka version apne project ke hisaab se rakho.** Project Java 17 pe hai toh `eclipse-temurin:17-jre`. Version alag hua toh error aayega (`UnsupportedClassVersionError`).

### Har line ka matlab

| Line                          | Matlab                                                                                                                           |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `FROM eclipse-temurin:21-jre` | **Base image.** Pehle se ek image jisme Java 21 (sirf chalane wala hissa, `jre`) maujood hai. Hum iske upar apna kaam jodte hain |
| `WORKDIR /app`                | Container ke andar kaam karne ka folder `/app`. Folder na ho toh bana deta hai                                                   |
| `COPY target/*.jar app.jar`   | Apni machine ki `target` folder ki jar file ko container ke andar `/app/app.jar` naam se copy karo                               |
| `EXPOSE 8080`                 | Ye image port 8080 use karti hai (sirf **bataane ke liye**)                                                                      |
| `ENTRYPOINT [...]`            | Container start hote hi ye command chalao: `java -jar app.jar`                                                                   |

### Dockerfile ki saari common instructions

| Instruction      | Kaam                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------- |
| **`FROM`**       | Kis image se shuru karna hai (har Dockerfile ki pehli line)                            |
| **`WORKDIR`**    | Aage ki instructions kis folder me chalengi                                            |
| **`COPY`**       | Apni machine ki file/folder ko image ke andar copy karna                               |
| **`ADD`**        | `COPY` jaisa, par URL aur zip file bhi kholta hai. Aam taur par **`COPY`** hi use karo |
| **`RUN`**        | Image **banate waqt** ek command chalana (jaise software install karna)                |
| **`CMD`**        | Container **chalte waqt** default command (badli ja sakti hai)                         |
| **`ENTRYPOINT`** | Container **chalte waqt** wo command jo hamesha chalegi                                |
| **`EXPOSE`**     | Kaun sa port use hota hai, iski jaankari                                               |
| **`ENV`**        | Environment variable image me hi set karna                                             |
| **`ARG`**        | Sirf **build ke waqt** ki value                                                        |
| **`USER`**       | Kis user ke naam se chalana hai (security wale part me)                                |

### `RUN` vs `CMD`/`ENTRYPOINT`: ek aam confusion

|                      | Kab chalta hai                           |
| -------------------- | ---------------------------------------- |
| `RUN`                | **Image banate waqt** (ek baar)          |
| `CMD` / `ENTRYPOINT` | **Container start hote waqt** (har baar) |

Jaise `RUN apt-get install curl` image me curl install karega. `ENTRYPOINT ["java", "-jar", "app.jar"]` container start hote hi app chalayega.

### `CMD` vs `ENTRYPOINT` (seedha fark)

|                     | ENTRYPOINT                           | CMD                                                     |
| ------------------- | ------------------------------------ | ------------------------------------------------------- |
| Kaam                | **Fixed** command jo hamesha chalegi | **Default** command, `docker run` me badli ja sakti hai |
| Bahar se badalna    | Mushkil (`--entrypoint` se)          | Aasan (`docker run image <naya command>`)               |
| Spring Boot ke liye | **Ye use karo**                      | Chal sakta hai                                          |

### Command ko array form me likho

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]      # sahi (exec form)
ENTRYPOINT java -jar app.jar                # kaam karta hai, par behtar nahi (shell form)
```

Array form me `java` seedha **main process** banta hai. Isliye `docker stop` karne par Spring Boot app ko band hone ka signal seedha milta hai, aur wo **gracefully band** hoti hai. Shell form me signal beech me kho sakta hai.

### `EXPOSE` kya karta hai aur kya nahi

`EXPOSE 8080` sirf ek **note** hai (documentation). **Isse port bahar nahi khulta.** Bahar kholne ke liye `docker run -p 8080:8080` hi chahiye (jo Part 2 me dekha).

### Step 3: Image build karo

Dockerfile wale folder me:

```
docker build -t order-service:1.0 .
```

| Hissa                  | Matlab                                                             |
| ---------------------- | ------------------------------------------------------------------ |
| `docker build`         | Image banao                                                        |
| `-t order-service:1.0` | Image ko **naam aur tag** do (`naam:version`)                      |
| `.` (aakhir me dot)    | **Build context**: current folder, jahan Dockerfile aur files hain |

Output me har step dikhega:

```
[1/3] FROM eclipse-temurin:21-jre
[2/3] WORKDIR /app
[3/3] COPY target/*.jar app.jar
...
naming to docker.io/library/order-service:1.0
```

Dekho:

```
docker images
```

`order-service` image list me aa gayi hogi.

### Step 4: Container chalao

```
docker run -d --name order-service -p 8080:8080 order-service:1.0
```

```
docker logs -f order-service
```

Jab "Started OrderServiceApplication in ... seconds" dikhe, toh browser me `http://localhost:8080/...` kholo.

**Environment variable se config badalna** (jo Part 2 me seekha):

```
docker run -d --name order-service -p 9090:9090 -e SERVER_PORT=9090 order-service:1.0
```

Spring Boot ko `SERVER_PORT` environment variable mil gaya, aur wo port 9090 par chali. Image wahi, config alag.

### `.dockerignore` file

`docker build` ke dauraan **poora folder** (build context) Docker ko bheja jaata hai. Isme `.git`, `.idea` jaisi bekaar badi cheezein bhi chali jaati hain, jisse build slow hota hai.

Dockerfile ke saath ek `.dockerignore` file banao:

```
.git
.idea
*.iml
*.log
```

Ye files Docker ko bhejne se rok deti hai.

**Dhyan:** Is simple Dockerfile me hum `target/*.jar` copy kar rahe hain, isliye `target` ko `.dockerignore` me **mat** daalna.

### Dusra tareeka (naam jaan lo): Dockerfile ke bina

Spring Boot ke Maven plugin se bhi image ban sakti hai:

```
mvn spring-boot:build-image
```

Ye Dockerfile ke bina image banata hai. Par Dockerfile seekhna zaruri hai, kyunki sabhi jagah wahi use hota hai.

### JVM aur container ki memory

Java 10 ke baad se JVM ko pata hota hai ki wo container me chal raha hai aur container ki memory limit padh leta hai. Zyada tar cases me kuch karna nahi padta. Memory kaise use ho, ye badalna ho toh environment variable se:

```
docker run -d -m 512m -e JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0" order-service:1.0
```

Matlab container ki memory ka 75% tak Java heap use kar sakta hai. Abhi zaruri nahi, bas jaan lo.

### Common errors

| Error                                                             | Wajah / Fix                                                                             |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `COPY failed: no source files were specified` ya `file not found` | Jar banayi hi nahi (`mvn package` chalao) ya `target` folder ka raasta galat            |
| `no main manifest attribute, in app.jar`                          | Jar sahi se `repackage` nahi hui. `pom.xml` me `spring-boot-maven-plugin` hona chahiye  |
| `Unable to access jarfile app.jar`                                | `WORKDIR` ya `COPY` ka naam/raasta galat                                                |
| `UnsupportedClassVersionError`                                    | Base image ka Java version project se chhota hai (jaise project Java 21, image Java 17) |
| Container band, logs me "Port ... in use"                         | App ko doosre port par chalao ya host ka port badlo                                     |
| App database se connect nahi kar rahi                             | Container ke andar `localhost` ka matlab wo container khud hai (Part 4: Networking)     |
| `docker build` ne `Dockerfile` nahi dhoondha                      | Galat folder me ho. Naam ka bhi dhyan (`Dockerfile`, `D` bada)                          |
| Build me purani jar copy ho gayi                                  | Pehle `mvn clean package` dobara chalao                                                 |

---

## 3. Image Layering aur Multi-stage Builds

### 3.1 Image Layering

Part 1 me humne dekha tha ki image **kai parton (layers)** se bani hoti hai. Ab dekhte hain ye Dockerfile me kaise hota hai.

> Dockerfile ki **har instruction ek nayi layer** banati hai.

```
FROM eclipse-temurin:21-jre    →  Layer 1  (Linux + Java)
WORKDIR /app                   →  Layer 2
COPY target/*.jar app.jar      →  Layer 3  (tumhari jar)
...
```

### Layers ka sabse bada fayda: cache

Docker har layer ko **yaad rakhta** hai (cache). Dobara build karne par, jis layer me kuch badla nahi, use **dobara nahi banata**, purani wali use kar leta hai.

**Khud dekho:** `docker build -t order-service:1.0 .` ek aur baar chalao (bina kuch badle). Output me ye dikhega:

```
[2/3] WORKDIR /app           CACHED
[3/3] COPY target/*.jar ...  CACHED
```

`CACHED` matlab Docker ne use purani layer. Build **second me** ho gaya.

### Cache kab toot-ta hai

Jab kisi layer me kuch badalta hai, toh **us layer aur uske baad ki saari layers dobara banti hain.**

```
Layer 1  (cached)     ← kuch nahi badla
Layer 2  (cached)
Layer 3  (BADLA)  ←── yahan se
Layer 4  (dobara banegi)
Layer 5  (dobara banegi)
```

### Order ka sabse zaruri rule

> **Jo cheez kam badalti hai, use Dockerfile me upar rakho. Jo cheez bar bar badalti hai, use neeche rakho.**

Isse zyada tar layers cache me rehti hain, aur build tez hota hai.

Jaise tumhara code roz badalta hai, par Java ka base image mahino tak nahi badalta. Isliye `FROM` upar, aur `COPY` jar neeche.

### Layers dekhna

```
docker history order-service:1.0
```

Har layer, uska size, aur kis command se bani, ye dikhta hai.

### Simple Dockerfile ki ek kami

Spring Boot ki jar me **teri apni code (kuch KB)** ke saath **saari libraries (kai MB)** bhi hoti hain. Tumne ek line ka code badla, toh poori jar badal gayi, aur Docker **poori jar wali layer** dobara banata hai (libraries bhi, jo badli hi nahi).

Iska hal: Spring Boot ki jar ko **parton me baantna** (libraries alag, tumhara code alag), taaki code badalne par sirf chhota hissa badle. Isse **layered jars** kehte hain. Ye thoda advanced hai, aur command Spring Boot ke version ke hisaab se badalti hai, isliye abhi nahi karenge. Naam jaan lo, aur kabhi zarurat padi toh Spring Boot ke docs me "Efficient container images" dekh lena.

Ek aur, asaan tareeka isi problem ka (dependencies ko alag cache karna) hum multi-stage me dekhenge.

---

### 3.2 Multi-stage Builds

### Pehle problem

Pichhle Dockerfile me hum ne kya kiya:

1. **Apni machine par** `mvn package` chalaya (jar banayi).
2. Phir us jar ko image me copy kiya.

Isme teen dikkatein hain:

| Problem                              | Matlab                                                                                                                                                    |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Build apni machine par hota hai**  | Maven aur Java apni machine par chahiye. Teammate ya server par alag version ho toh jar alag ban sakti hai ("mere laptop pe chal raha tha" wapas aa gaya) |
| **Jar pehle se banani padti hai**    | Bhool gaye toh purani jar image me chali gayi                                                                                                             |
| **Sab kuch image me daal dein toh?** | Agar Maven, JDK aur poora source code bhi image me daal denge, toh image **bahut bhaari** ho jaayegi, aur code bhi andar rahega (security risk)           |

Hum chahte hain:

- Build **Docker ke andar hi** ho (kisi bhi machine par ek jaisa).
- Par final image me **sirf chalane wali cheezein** hon (JRE aur jar), build ke auzaar nahi.

### Ghar banane ka example

Ghar banane ke liye cement, mixer machine, aur auzaar chahiye hote hain. Ghar ban jaane ke baad ye sab **construction site par hi chhod dete hain**, aur tum sirf **taiyaar ghar** me rehne jaate ho.

Waise hi: **pehle ek bade stage me build karo (Maven, JDK chahiye), phir sirf taiyaar jar ko ek chhote stage me le jao, aur baaki sab chhod do.**

**Isi idea ka asli naam hai: Multi-stage Build.**

> **Multi-stage build** me ek hi Dockerfile ke andar **kai `FROM` (stages)** hote hain. Pehle stage me app build hoti hai, aur aakhri stage me sirf zaruri cheezein (jar) copy hoti hain. Aakhri stage hi final image banta hai.

(Ghar ka example sirf samjhane ke liye tha. Aage hum "Multi-stage Build" bolenge.)

```
Stage 1 (build):                         Stage 2 (run):
┌──────────────────────────┐             ┌──────────────────────────┐
│ Maven + JDK              │             │ Sirf JRE                 │
│ Tumhara source code      │   sirf jar  │ Sirf taiyaar jar         │
│ mvn package  →  jar bani │ ──────────► │ (yahi final image)       │
└──────────────────────────┘   copy      └──────────────────────────┘
   (ye sab FEKA gaya)                       (yahi image rehti hai)
```

### Multi-stage Dockerfile

```dockerfile
# ---------- Stage 1: build ----------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /build

COPY pom.xml .
RUN mvn dependency:go-offline -B

COPY src ./src
RUN mvn clean package -DskipTests

# ---------- Stage 2: run ----------
FROM eclipse-temurin:21-jre
WORKDIR /app

COPY --from=build /build/target/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Ek ek hissa samjho

**Stage 1 (build):**

| Line                                         | Matlab                                                                          |
| -------------------------------------------- | ------------------------------------------------------------------------------- |
| `FROM maven:3.9-eclipse-temurin-21 AS build` | Ek image jisme **Maven aur JDK dono** hain. `AS build` se is stage ko naam diya |
| `WORKDIR /build`                             | Is stage ka kaam karne ka folder                                                |
| `COPY pom.xml .`                             | **Sirf `pom.xml`** copy karo (code abhi nahi)                                   |
| `RUN mvn dependency:go-offline -B`           | Saari libraries (dependencies) **pehle hi download** kar lo                     |
| `COPY src ./src`                             | Ab tumhara code copy karo                                                       |
| `RUN mvn clean package -DskipTests`          | Jar banao                                                                       |

**Stage 2 (run):**

| Line                                            | Matlab                                                             |
| ----------------------------------------------- | ------------------------------------------------------------------ |
| `FROM eclipse-temurin:21-jre`                   | Naya, **chhota** base image (sirf JRE). Yahi se final image banegi |
| `COPY --from=build /build/target/*.jar app.jar` | **Pehle stage (`build`) se** sirf jar copy karo                    |
| `ENTRYPOINT ...`                                | Wahi purana                                                        |

Maven, JDK aur tumhara source code **final image me nahi aate.** Wo sirf Stage 1 me the, jo fenk diya gaya.

### Pehle `pom.xml` copy karne ka kya fayda (cache ki trick)

Yahan layers ka rule kaam aata hai:

```
COPY pom.xml .                       ← pom.xml kam badalta hai
RUN mvn dependency:go-offline        ← libraries download (bhaari kaam, kai second/minute)
COPY src ./src                       ← tumhara code roz badalta hai
RUN mvn package
```

Jab tum sirf **code** badlo, toh `pom.xml` wali layer aur dependencies wali layer **CACHED** rehti hain. Sirf `COPY src` aur uske baad ki layers dobara chalti hain. Libraries dobara download nahi hoti.

Agar tum saari files ek saath copy kar dete (`COPY . .`), toh code badalte hi poori layer toot-ti, aur libraries phir se download hoti.

### Build aur chalao

```
docker build -t order-service:2.0 .
docker run -d --name order-service -p 8080:8080 order-service:2.0
```

**Is baar apni machine par `mvn package` chalane ki zarurat nahi.** Sirf Docker chahiye.

Pehli baar build lamba chalega (libraries download hongi). Kuch code badalke dobara build karo, tab bahut tez hoga.

### `.dockerignore` (multi-stage ke liye)

Ab `target` folder ki zarurat nahi (Docker khud banata hai), toh use bhej mat:

```
.git
.idea
*.iml
target
*.log
```

### Size dekho

```
docker images
```

Agar tumne `order-service:1.0` (simple) aur `order-service:2.0` (multi-stage) dono bana rakhe hain, toh dono ka size aas paas hoga (dono me JRE aur jar hai). Fark tab dikhta hai jab tum **multi-stage ke bina** Maven wale bhaari image me hi sab kuch chalate. Multi-stage ka asli fayda ye hai ki **build ke auzaar final image me nahi aate.**

### Simple vs Multi-stage

|                                         | Simple Dockerfile (jar bahar se) | Multi-stage                        |
| --------------------------------------- | -------------------------------- | ---------------------------------- |
| **Jar kahan banti hai**                 | Apni machine par                 | **Docker ke andar**                |
| **Maven/Java apni machine par chahiye** | **Haan**                         | **Nahi**, sirf Docker              |
| **Har jagah ek jaisa build**            | Nahi                             | **Haan**                           |
| **Final image**                         | Chhoti                           | **Chhoti** (build ke auzaar nahi)  |
| **Source code image me**                | Nahi                             | Nahi                               |
| **Pehli build**                         | Tez                              | Dheemi (Maven, libraries download) |
| **Kab use**                             | Seekhne ke liye, jaldi test      | **Real projects, CI/CD**           |

### Multi-stage ke aur kaam (naam jaan lo)

| Cheez                           | Matlab                                                  |
| ------------------------------- | ------------------------------------------------------- |
| `docker build --target build .` | Sirf pehle stage tak build karo (debug ke liye)         |
| `docker build --no-cache .`     | Cache ignore karke poora dobara build                   |
| Kai stages                      | 3-4 stages bhi ho sakte hain (jaise test ka alag stage) |

### Common errors (multi-stage)

| Problem                                         | Wajah / Fix                                                                                              |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `COPY --from=build` ne file nahi payi           | Stage ka naam (`AS build`) ya jar ka raasta galat. `/build/target/...` Stage 1 ke `WORKDIR` ke hisaab se |
| Build me libraries baar baar download hoti hain | `pom.xml` aur `src` ek saath copy kiye (`COPY . .`). Pehle `pom.xml`, phir `src`                         |
| `mvn` command nahi mila                         | Stage 1 me Maven wala image nahi (`maven:...`)                                                           |
| Build me test fail                              | `-DskipTests` lagao (ya tests theek karo)                                                                |
| Java version mismatch                           | Maven image aur JRE image dono me Java version project jaisa                                             |
| Build bahut dheema                              | `.dockerignore` lagao aur dependencies layer cache hone do                                               |

---

## Ek poora flow ek saath

```
Apna Spring Boot project
        │
        ├── Dockerfile (multi-stage)
        ├── .dockerignore
        └── src/, pom.xml
                │
         docker build -t order-service:2.0 .
                │   (Stage 1: Maven jar banata hai)
                │   (Stage 2: sirf JRE + jar)
                ▼
          Image: order-service:2.0
                │
   docker run -d -p 8080:8080 order-service:2.0
                ▼
          Container chal raha hai
                │
        Dikkat aaye toh:  docker ps -a  →  docker logs  →  exit code  →  inspect  →  exec
```

---

## Practice karo

1. Apne Spring Boot project me `mvn clean package -DskipTests` chalao, aur `target` folder me jar dekho.
2. Section 2 wala simple `Dockerfile` banao, `docker build -t myapp:1.0 .` chalao.
3. Container chalao (`-p 8080:8080`) aur browser/Postman se ek API hit karo.
4. `docker run -d -p 9090:9090 -e SERVER_PORT=9090 myapp:1.0` se port badlo.
5. `docker build` dobara chalao bina kuch badle, aur `CACHED` dekho.
6. `docker history myapp:1.0` chalao aur layers dekho.
7. **Jaan-boojh ke galti karo:** `COPY` me galat jar ka naam likho, build karo, aur error padho. Phir theek karo.
8. Container ko memory kam do (`-m 100m`) aur dekho wo chalta hai ya exit code 137 aata hai.
9. Multi-stage Dockerfile banao aur `myapp:2.0` build karo.
10. Ek chhota code change (jaise ek message badlo) karke `myapp:2.0` dobara build karo, aur dekho kaun si layers `CACHED` hain (dependencies wali layer cached honi chahiye).
11. `docker run -it --entrypoint sh myapp:2.0` chalao, aur `ls /app` se jar dekho.

---

## Quick Revision

| Topic                                          | Ek line me                                                                         |
| ---------------------------------------------- | ---------------------------------------------------------------------------------- |
| Troubleshooting ka order                       | `docker ps -a` → `docker logs` → exit code → `docker inspect` → `docker exec`      |
| Sabse pehle kya dekho                          | **`docker logs`**                                                                  |
| Exit code 0 / 1                                | Theek khatam / app me error                                                        |
| Exit code 137                                  | Maara gaya, aksar memory khatam (`OOMKilled`)                                      |
| Exit code 143                                  | `docker stop` se pyaar se band                                                     |
| `docker inspect`                               | Container ki poori detail (State, Env, Ports, Mounts)                              |
| `docker stats`                                 | CPU aur memory use                                                                 |
| Turant band hone wale container ke andar jaana | `docker run -it --entrypoint sh <image>`                                           |
| **Dockerfile**                                 | Image banane ke steps ki text file                                                 |
| `FROM`                                         | Base image (pehli line)                                                            |
| `WORKDIR`                                      | Kaam ka folder                                                                     |
| `COPY`                                         | Apni machine se image me file copy                                                 |
| `RUN`                                          | Image **banate waqt** command chalana                                              |
| `ENTRYPOINT` / `CMD`                           | Container **start hone par** chalne wala command                                   |
| Array form `["java", "-jar", ...]`             | Behtar, signal seedha app ko milta hai (graceful stop)                             |
| `EXPOSE`                                       | Sirf note, port bahar nahi kholta (bahar kholne ko `-p`)                           |
| `ENV` / `ARG`                                  | Image me variable / sirf build ke waqt ki value                                    |
| `docker build -t naam:tag .`                   | Image banana (`.` = build context)                                                 |
| Build context                                  | Wo folder jo Docker ko bheja jaata hai                                             |
| `.dockerignore`                                | Bekaar files (`.git`, `.idea`) ko build se bahar rakhna                            |
| Layer                                          | Dockerfile ki har instruction ek layer banati hai                                  |
| Build cache                                    | Jo layer nahi badli, wo `CACHED`, dobara nahi banti                                |
| Cache rule                                     | Kam badalne wali cheez upar, jyada badalne wali neeche                             |
| Ek layer badli                                 | Us layer aur uske baad ki saari layers dobara banti hain                           |
| `docker history`                               | Image ki layers dekhna                                                             |
| **Multi-stage build**                          | Ek Dockerfile me kai `FROM`. Pehle stage me build, aakhri me sirf jar              |
| `AS build` / `COPY --from=build`               | Stage ko naam / us stage se file copy                                              |
| Multi-stage ka fayda                           | Docker ke andar hi build, kahin bhi ek jaisa, final image me build ke auzaar nahi  |
| `pom.xml` pehle copy                           | Dependencies layer cache hoti hai, code badalne par libraries dobara download nahi |
| `COPY . .` ki galti                            | Code badalte hi libraries phir se download                                         |
| Java version                                   | Base image ka Java version project se milna chahiye                                |

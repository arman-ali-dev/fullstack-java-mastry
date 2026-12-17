# Docker (Part 1): Concepts, Architecture, Images aur Containers

**Is file me 2 topics hain:**
1. Containerization aur Docker Architecture
2. Images aur Containers

**Part 2 me:** Docker Commands, Port Mapping, Environment Variables (jahan tum khud commands chalaoge).

Maine 4 topics ko 2 files me baanta hai. Pehle yahan ke concepts samjho, kyunki Part 2 ke commands tabhi samajh aayenge jab "image" aur "container" ka fark saaf ho. Is file me koi command chalane ki zarurat nahi, bas samajhna hai.

---

## 1. Containerization aur Docker Architecture

### 1.1 Problem: "Mere laptop pe toh chal raha tha!"

Ye line har developer ne kabhi na kabhi boli hai.

Tumne apna Spring Boot project banaya. Tumhare laptop pe sab chal raha hai:

```
Tumhara laptop:
  Java 21, MySQL 8.0, Windows, port 8080 khaali
```

Ab ye project tumhare dost ko dena hai, ya server pe chalana hai:

```
Dost ka laptop:    Java 17, MySQL 5.7, Mac     →  Error!
Server:            Java 11, MySQL nahi, Linux  →  Error!
```

| Problem | Matlab |
|---|---|
| **Version alag** | Java ya MySQL ka version alag, toh code alag tareeke se chalta hai ya chalta hi nahi |
| **Setup lamba** | Naye teammate ko pehle din Java, MySQL, config sab install karne me ghante lag jaate hain |
| **OS alag** | Windows, Mac, Linux me files ke raaste, commands alag |
| **Ek machine pe do projects** | Ek ko Java 8 chahiye, doosre ko Java 21, dono ek saath mushkil |
| **Config chhoot jaana** | "Environment variable set karna bhool gaye" jaisi galtiyan |

Hum chahte hain ki **jo cheez mere yahan chal rahi hai, wo bilkul waise hi kahin bhi chale.**

### 1.2 Samadhan ka idea: shipping container

Bade jahaz par maal bhejne ka socho. Maal alag alag shape ka hota hai (gaadi, kapde, anaaj). Pehle har cheez ko alag tareeke se sambhalna padta tha, bahut dikkat thi.

Phir ek **standard steel ka dabba (container)** aaya. Kuch bhi us dabbe me bhar do, band kar do. Ab wo dabba **kisi bhi jahaz, truck ya train** par chadhta hai, aur andar ka maal waisa hi rehta hai. Jahaz ko ye pata hone ki zarurat nahi ki andar kya hai.

Software me bhi yahi idea laaya gaya:

```
Tumhari app  +  uska Java  +  uski saari libraries  +  uska config
                    ↓
          sab ek dabbe me pack
                    ↓
     Wo dabba kisi bhi machine pe chalao, waise hi chalega
```

**Is dabbe ka asli naam hai: Container.** Aur ye idea (app ko uski saari zarurat ke saath ek dabbe me pack karna) **Containerization** kehlata hai.

(Shipping container sirf samjhane ke liye tha. Aage hum "Container" bolenge.)

> **Containerization** matlab application aur uski chalne ki saari zarurat (Java, libraries, config) ko ek **container** me pack karna, taaki wo kahin bhi **ek jaisa** chale.

### 1.3 Docker kya hai

> **Docker** ek tool hai jo containers **banata, chalata aur manage** karta hai.

Container banane ke aur bhi tareeke hain (jaise Podman), par **Docker sabse popular hai**, isliye hum use sikhte hain.

Docker se:
- Tumhara project teammate ke laptop par **ek command me** chal jaata hai.
- MySQL jaisa software **install kiye bina** chal jaata hai.
- Wahi container **laptop se server tak** jaata hai.

### 1.4 Container aur Virtual Machine me fark

Aksar log poochhte hain: "Ye Virtual Machine (VM) jaisa hi toh hai?" Nahi, dono alag hain.

**Ek building ka example:**
- **Virtual Machine:** Har kiraayedaar ke liye **poori alag building**, uski apni neev (foundation), apni bijli, sab kuch. Bahut bhaari.
- **Container:** **Ek hi building ke alag flats.** Neev aur bijli sab ke liye common hai, par har flat ka andar ka hissa alag aur privacy ke saath.

**Is fark ke asli naam:**

```
Virtual Machine:                          Container:
┌──────────┐ ┌──────────┐                ┌────────┐ ┌────────┐ ┌────────┐
│  App A   │ │  App B   │                │ App A  │ │ App B  │ │ App C  │
│ Libraries│ │ Libraries│                │ + libs │ │ + libs │ │ + libs │
│ Guest OS │ │ Guest OS │                └────────┴─┴────────┴─┴────────┘
└──────────┴─┴──────────┘                │        Docker Engine         │
│       Hypervisor        │              │      Host OS (ek hi)         │
│       Host OS           │              │        Hardware              │
│       Hardware          │              └──────────────────────────────┘
```

| | Virtual Machine | Container |
|---|---|---|
| **Operating System** | Har VM ka **poora alag OS** (Guest OS) | **Host ka hi OS** share karta hai |
| **Size** | **Bhaari** (GB me) | **Halka** (MB me) |
| **Start hone me time** | **Minute** | **Second** |
| **Resource use** | Zyada (har VM me poora OS) | **Kam** |
| **Ek machine par kitne** | Kuch | **Bahut saare** |
| **Isolation** | Bahut strong (poori alag machine jaisa) | Achhi (process level), VM jitni strong nahi |
| **Kab use** | Poora alag OS chahiye, ya bahut strong isolation | Apps ko pack karke chalana (microservices) |

Isliye microservices me containers pasand kiye jaate hain: har service ek halka container, jo second me start hota hai.

**Ek chhoti baat:** Windows aur Mac par Docker Desktop andar se ek chhoti Linux machine chalata hai, aur containers us Linux ke andar chalte hain. Tumhe iske baare me kuch karna nahi padta, bas ye jaan lo.

### 1.5 Docker Architecture: andar kya kya hai

Docker ek hi cheez nahi, kai hisso se bana hai. Pehle naam dekh lo:

```
┌────────────────┐        ┌──────────────────────────────────────┐        ┌──────────────┐
│ Docker Client  │  ───►  │          Docker Daemon (Engine)      │  ───►  │   Registry   │
│ (docker       │  API    │                                      │ pull/  │ (Docker Hub) │
│  commands)     │        │   ┌────────┐         ┌────────────┐  │ push   │              │
└────────────────┘        │   │ Images │         │ Containers │  │        └──────────────┘
                          │   └────────┘         └────────────┘  │
                          └──────────────────────────────────────┘
```

### Har hissa kya karta hai

| Hissa | Kaam | Seedhi baat |
|---|---|---|
| **Docker Client** | Wo jahan tum **commands likhte ho** (`docker run`, `docker ps`) | Tumhara remote control |
| **Docker Daemon** (Docker Engine) | Background me chalne wala **asli kaam karne wala**. Images aur containers banata aur chalata hai | Asli mazdoor |
| **Images** | Container banane ka **template** | Container ka blueprint (aage detail me) |
| **Containers** | Image se bana **chalta hua** instance | Chalti hui app (aage detail me) |
| **Registry** | Images ko **store aur share** karne ki jagah | Images ka godown |
| **Docker Hub** | Sabse bada public registry (`hub.docker.com`) | Images ka sabse bada godown |

### Docker Desktop kya hai

Windows aur Mac par tum **Docker Desktop** install karte ho. Isme ye sab ek saath aata hai:
- Docker Engine (daemon)
- Docker Client (`docker` command)
- Ek screen (GUI) jahan containers aur images dikhte hain

### Ek command ka poora safar

Tum ye command likhte ho:

```
docker run nginx
```

Andar kya hota hai:

```
1. Docker Client:   "daemon, nginx chalao" (command bheja)
          ↓
2. Docker Daemon:   "mere paas nginx image hai?"
          ↓
3a. Haan hai  →  seedha container banao
3b. Nahi hai  →  Registry (Docker Hub) se image download karo (pull)
          ↓
4. Daemon:   Image se container banata hai
          ↓
5. Daemon:   Container ko start karta hai
          ↓
6. Container chalne laga (nginx web server)
```

Client sirf command bhejta hai. Saara kaam Daemon karta hai.

### Containers andar se kaise alag-alag rehte hain (sirf naam jaan lo)

Docker, Linux ki do cheezein use karta hai:

| Cheez | Kaam |
|---|---|
| **Namespaces** | Har container ko lagta hai ki wo **akela hai** (uski apni process list, network, files) |
| **cgroups** | Har container ko **kitni memory aur CPU milegi**, uski limit |

Abhi inhe gehraai se seekhne ki zarurat nahi.

---

## 2. Images aur Containers

Docker ke do sabse zaruri shabd: **Image** aur **Container**. Inka fark samajhna bahut zaruri hai, kyunki log aksar inhe mila dete hain.

### Java ke class aur object se samjho

Tum Java jaante ho, toh ye example tumhe turant samajh aayega:

```
Java:       class Student { ... }       →  Student s1 = new Student();
            (blueprint)                     Student s2 = new Student();
                                            (alag alag objects)

Docker:     Image                        →  Container 1
            (blueprint)                     Container 2
                                            (alag alag chalte hue containers)
```

| Java | Docker |
|---|---|
| **Class** (naksha) | **Image** (naksha) |
| **Object** (class se bana asli cheez) | **Container** (image se bana chalta hua cheez) |
| Ek class se **kai objects** | Ek image se **kai containers** |

Isi se samjho:

- **Image** ek naksha hai. Wo khud kuch **chalta nahi**.
- **Container** us naksha se bana **chalta hua** dabba.

(Class aur object wali baat sirf samjhane ke liye thi. Aage hum "Image" aur "Container" hi bolenge.)

### 2.1 Image kya hai

> **Image** ek **read-only (sirf padhne wala) template** hai, jisme app chalane ke liye zaruri sab kuch hota hai: ek chhota OS ka hissa, Java, libraries, tumhara code, aur config.

Image ke baare me zaruri baatein:

| Baat | Matlab |
|---|---|
| **Read-only** | Ek baar ban gayi toh badalti nahi |
| **Portable** | Kisi bhi machine par le jao, wahi cheez |
| **Layers** | Image kai **parton (layers)** se banti hai, har part ek step hota hai |
| **Share ho sakti hai** | Registry (Docker Hub) par daal ke doosre use kar sakte hain |
| **Chalti nahi** | Image sirf template hai |

### Layers kyu hoti hain (seedhi baat)

Image ek ke upar ek parton (layers) se bani hoti hai:

```
┌─────────────────────────┐
│ Tumhara app ka code     │  ← Layer 3 (sabse upar)
├─────────────────────────┤
│ Java                    │  ← Layer 2
├─────────────────────────┤
│ Chhota Linux OS         │  ← Layer 1 (sabse neeche)
└─────────────────────────┘
```

**Fayda:** Agar tum sirf apna code badlo, toh sirf upar ki layer dobara banti hai. Neeche ki layers (Linux, Java) wahi rehti hain aur dobara download nahi hoti. Isse build tez hota hai. Ye baat Dockerfile wale topic me aur samajh aayegi.

### Image ka naam aur tag

Image ka poora naam aisa hota hai:

```
nginx:1.25
 ↑      ↑
naam   tag (version)
```

| Example | Matlab |
|---|---|
| `mysql:8` | MySQL ka version 8 |
| `mysql:8.0.36` | Ek khaas version |
| `nginx:latest` | Nginx ka sabse naya (jo `latest` tag wala ho) |
| `nginx` | Tag nahi likha toh Docker maan leta hai `latest` |
| `eclipse-temurin:21-jre` | Java 21 (sirf chalane wala hissa) |

**Dhyan:** `latest` ka matlab "sabse naya" hamesha nahi hota, ye bas ek naam hai. Project me **hamesha saaf version likho** (`mysql:8`), `latest` mat chhodo, warna ek din achanak version badal sakta hai.

### Images kahan se aati hain

| Source | Matlab |
|---|---|
| **Docker Hub** (registry) | Kisi ki bhi banayi hui ready image download karo |
| **Khud banao** | Apni app ke liye Dockerfile se (agle lectures me) |

Docker Hub par **official images** hoti hain (jaise `mysql`, `nginx`, `redis`, `rabbitmq`), jo bharose ki hoti hain. Isi se tum MySQL ya RabbitMQ bina install kiye chalate ho.

### 2.2 Container kya hai

> **Container** ek image se bana **chalta hua (running) instance** hai.

Image ko chalane par container banta hai.

```
        docker run
Image  ─────────────►  Container (chal raha hai)
(naksha)                 (asli dabba)
```

Container ke baare me zaruri baatein:

| Baat | Matlab |
|---|---|
| **Chalta hua** | Isme tumhari app asli me chal rahi hoti hai |
| **Ek image se kai** | Ek `mysql` image se 5 alag MySQL containers chala sakte ho |
| **Alag alag (isolated)** | Har container doosre se alag, apni cheez dekhta hai |
| **Chhota writable hissa** | Image ke upar ek patli layer jisme container apna data likhta hai |
| **Temporary** | Container delete hua toh **us ka data bhi gaya** |

### Ek image se kai containers

```
                  ┌── Container 1  (naam: db1, port 3306)
mysql:8 image ────┼── Container 2  (naam: db2, port 3307)
                  └── Container 3  (naam: db3, port 3308)
```

Ek hi image tum ek baar download karte ho, aur usse jitne chahe containers banao.

### Container ka data kyu chala jaata hai

Container, image ke **upar ek patli likhne wali layer** banata hai:

```
┌─────────────────────────────┐
│ Container ki likhne wali    │  ← container jo likhta hai (database ka data, files)
│ layer (patli, temporary)    │     container delete = ye bhi delete
├─────────────────────────────┤
│ Image ki layers (read-only) │  ← kabhi badalti nahi
└─────────────────────────────┘
```

Isliye MySQL container me tumne data daala aur container delete kar diya, toh **data bhi gaya.** Iska samadhan **Volumes** hai, jo baad me aayega. Abhi bas ye baat yaad rakho.

### Container ki life (states)

```
Created  ──start──►  Running  ──stop──►  Stopped (Exited)  ──rm──►  Removed
                        ▲                      │
                        └──────── start ───────┘
```

| State | Matlab |
|---|---|
| **Created** | Ban gaya, abhi chala nahi |
| **Running** | Chal raha hai |
| **Exited / Stopped** | Band ho gaya, par abhi bhi maujood hai (data bacha hai), dobara start kar sakte ho |
| **Removed** | Hata diya gaya, data bhi gaya |

### Ek zaruri baat: container tab tak zinda jab tak uska main kaam chalta hai

Container ek **kaam (process)** chalane ke liye banta hai. Wo kaam khatam hua toh container bhi **apne aap band** ho jaata hai.

```
docker run nginx     →  nginx web server hamesha chalta hai  →  container zinda rehta hai
docker run ubuntu    →  koi kaam nahi, turant khatam         →  container turant band
```

Isliye kabhi kabhi container "start hote hi band" ho jaata hai. Ye galti nahi, container ka tareeka hai.

### Image vs Container: ek table me

| | Image | Container |
|---|---|---|
| **Kya hai** | Template / naksha | Image se bana chalta hua dabba |
| **Chalta hai?** | **Nahi** | **Haan** |
| **Badal sakti hai?** | Nahi (read-only) | Haan, par temporary |
| **Kitne** | Ek image | Ek image se **kai** containers |
| **Data** | Sirf code aur files | Chalte waqt ka data (delete par jaata hai) |
| **Kaise banta hai** | Dockerfile se build karke, ya Docker Hub se pull karke | `docker run` se |
| **Java me** | Class | Object |
| **Naam** | `mysql:8` | `my-database` (tum khud de sakte ho) |
| **Pehchaan** | Image ID | Container ID |

---

## Ab sab ek saath

```
Dockerfile ──build──► Image ──run──► Container
    │                   │                │
(banane ka          (naksha,         (chalta hua dabba)
 tareeka)           Docker Hub se
                    bhi aa sakti hai)
```

```
Docker Hub (Registry)
       │ pull
       ▼
   Image (mysql:8)  ───run───►  Container (mera-database, port 3306 pe)
```

### Poori kahani ek line me

> Tum **Docker Hub** se ek **Image** download karte ho (ya khud banate ho), aur us image se **Container** chalate ho. Image ek baar, container kitne bhi.

---

## Quick Revision

| Topic | Ek line me |
|---|---|
| Problem | "Mere laptop pe chal raha tha" (alag version, alag OS, lamba setup) |
| **Containerization** | App aur uski saari zarurat ek container me pack karna, taaki kahin bhi ek jaisa chale |
| **Container** | App ka halka, alag-thalag chalne wala dabba |
| **Docker** | Containers banane, chalane aur manage karne wala tool |
| Container vs VM | Container host ka OS share karta hai (halka, second me start), VM me poora alag OS (bhaari, minute me) |
| **Docker Client** | Jahan commands likhte hain (`docker run`) |
| **Docker Daemon (Engine)** | Background me asli kaam karta hai (images aur containers banata/chalata) |
| **Registry** | Images ko store aur share karne ki jagah |
| **Docker Hub** | Sabse bada public registry |
| Docker Desktop | Windows/Mac par Engine + Client + GUI ek saath |
| `docker run` ka safar | Client → Daemon → image local me hai? nahi toh Registry se pull → container banao → start |
| Namespaces / cgroups | Isolation / CPU-memory ki limit (sirf naam) |
| **Image** | Read-only template, app chalane ki saari cheezein, layers me bani |
| Image layers | Ek ke upar ek, code badlo toh sirf upar ki layer dobara banti hai |
| Image ka naam | `naam:tag` (jaise `mysql:8`) |
| `latest` tag | Tag na likho toh yahi lagta hai, par project me saaf version likho |
| **Container** | Image se bana chalta hua instance |
| Ek image, kai containers | Haan (class se kai objects jaisa) |
| Container ka data | Container delete hua toh data gaya (iska hal Volumes) |
| Container states | Created, Running, Exited, Removed |
| Container kab band ho jaata hai | Jab uska main kaam (process) khatam ho jaaye |
| Image vs Container | Image: template, chalta nahi. Container: chalta hua instance |

---

## Agla step

**Part 2** (`docker-part2-commands-simple-notes.md`) me tum khud commands chalaoge:
- `docker run`, `ps`, `stop`, `logs`, `exec`
- Port mapping (container ko browser se kholna)
- Environment variables (MySQL container ko password dena)
- Ek asli demo: **MySQL ko Docker me chalake Workbench se connect karna** (ye tumhare database ke kaam bhi aayega)

Agar abhi tak Docker Desktop install nahi kiya, toh Part 2 shuru karne se pehle kar lena.
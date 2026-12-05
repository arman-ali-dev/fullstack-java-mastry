# Resilience & Fault Tolerance in Microservices: Notes

**Topics covered:**

1. The Reality of Distributed Systems
2. What Is Resilience?
3. What Is Fault Tolerance?
4. Why Microservices Fail?
5. Cascading Failures
6. Building Resilient Systems
7. Introduction To Resilience Patterns
8. Roadmap Ahead

_(Is note me sirf concept aur big picture hai. Har pattern ka dedicated lecture hoga, isliye yahan patterns ki depth me detail nahi hai, sirf naam aur ek line ka matlab.)_

---

## 1. The Reality of Distributed Systems

### Monolith me kya hota tha

Monolith me saare features ek hi application ke andar hote hain. Ek feature doosre ko **method call** se bulata hai, jo same process ke andar hota hai.

```
Monolith:
  OrderModule ──(method call)──► InventoryModule      (same process, bahut kam fail hota hai)
```

Method call me network nahi hota. Wo almost hamesha chalti hai, aur tez hoti hai.

### Microservices me kya badla

Microservices me har service **alag process** me (aur aksar alag machine pe) chalti hai. Ek service doosri ko **network ke through** call karti hai.

```
Microservices:
  Order Service ──(network call)──► Inventory Service     (alag machines, kuch bhi ho sakta hai)
```

Isse humara system ek **distributed system** ban gaya. Aur network call ke saath ek nayi duniya aati hai, jisme cheezein **fail hoti rehti hain**.

### Network ke baare me galat dharnayein

Distributed systems ke baare me kuch galat maanyataayein hoti hain (ye "Fallacies of Distributed Computing" kehlati hain):

| Galat maanyata               | Sach                                          |
| ---------------------------- | --------------------------------------------- |
| Network hamesha reliable hai | Network fail hota hai, packets kho jaate hain |
| Latency zero hai             | Har call me time lagta hai, kabhi bahut zyada |
| Bandwidth infinite hai       | Limit hoti hai                                |
| Network secure hai           | Nahi hota                                     |
| Topology badalti nahi        | Servers aate-jaate rehte hain                 |
| Network sasta aur fast hai   | Nahi                                          |

### Sabse zaroori baat

> **Distributed systems me failure ek "agar" nahi, ek "kab" hai.**

Matlab sawaal ye nahi ki "kya kuch fail hoga?", sawaal ye hai ki "**jab fail hoga, tab hamara system kya karega?**"

### Partial failure

Monolith me aksar ya sab chalta hai ya sab band. Microservices me **partial failure** hota hai:

```
Order Service     ✅ chal rahi hai
Payment Service   ✅ chal rahi hai
Inventory Service ❌ down hai
```

Kuch hissa kaam kar raha hai, kuch band. Isko sambhalna hi is lecture series ka main topic hai.

---

## 2. What Is Resilience?

**Resilience** ka matlab hai: system ki wo **kshamata** jisme wo failure ke baad ya failure ke dauraan bhi **sambhal ke chalta rahe** aur jaldi **theek ho jaaye**.

### Real life example

**Rubber ball ya spring:** Dabane par pichak jaati hai, par chhodne par wapas apni shape me aa jaati hai, toot-ti nahi. Resilient system bhi failure ke dabaav me toot-ta nahi, wapas sambhal jaata hai.

### Definition

> Resilience is the ability of a system to handle failures gracefully, keep working (maybe with reduced functionality), and recover quickly.

### Resilience ke teen pehlu

| Pehlu                       | Matlab                                             |
| --------------------------- | -------------------------------------------------- |
| **Failure handle karna**    | Failure aaye toh system crash na ho                |
| **Chalte rehna (graceful)** | Pura nahi toh kam se kam zaroori hissa chalta rahe |
| **Jaldi recover karna**     | Problem theek hote hi system wapas normal ho jaaye |

### Example

Online shopping app me **Recommendation Service** down hai.

| System             | Kya hota hai                                                                                                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Resilient nahi** | Poori home page error de deti hai, user kuch khareed hi nahi paata                                                  |
| **Resilient**      | Home page khulta hai, bas "Recommended for you" wala hissa khali ya default dikhta hai. User shopping kar sakta hai |

---

## 3. What Is Fault Tolerance?

**Fault Tolerance** ka matlab hai: system me **kuch hissa fail ho jaaye, tab bhi system apna kaam sahi tarah karta rahe**, aur user ko failure ka pata bhi na chale (ya bahut kam asar ho).

### Real life example

**Airplane ke do engine:** Ek engine kharab ho jaaye toh doosre se plane ud-ta rehta hai. Passengers ko shayad pata bhi na chale. Ye fault tolerance hai.

### Definition

> Fault tolerance is the ability of a system to continue operating correctly even when some of its components fail.

### Fault tolerance kaise milta hai

Mostly **redundancy** (extra copies) se:

```
Inventory Service ki 3 copies:   [A ✅]  [B ❌ crash]  [C ✅]
                                   │                      │
                       Request A ya C ko jaati hai, B ko nahi
                       User ko kuch pata nahi chala
```

### Resilience vs Fault Tolerance

Dono milte-julte hain, par thoda alag:

| Point           | Fault Tolerance                               | Resilience                                                                              |
| --------------- | --------------------------------------------- | --------------------------------------------------------------------------------------- |
| Focus           | Failure ke **bawajood** sahi kaam karte rehna | Failure se **sambhalna aur wapas aana**                                                 |
| Tareeka         | Redundancy, backup, replication               | Timeout, retry, fallback, recovery                                                      |
| Failure ka asar | Kam ya zero (user ko pata nahi)               | Kuch asar ho sakta hai (reduced functionality), phir recovery                           |
| Example         | 3 copies me se ek mari, baaki chalti rahi     | Service slow hui, toh timeout laga ke default response diya aur baad me wapas theek hui |

**Ek line me:** Fault tolerance = failure hone par bhi **kaam na ruke**. Resilience = failure aane par **sambhal jao aur wapas theek ho jao**.

Real systems me dono ki zarurat hoti hai, aur aksar dono shabd saath me bole jaate hain.

---

## 4. Why Microservices Fail?

Microservices ke fail hone ki kai wajah hoti hain.

### Failure ke common karan

| Karan                            | Explanation                                              |
| -------------------------------- | -------------------------------------------------------- |
| **Network failure**              | Connection toot gaya, packet kho gaya, DNS problem       |
| **High latency (slow response)** | Service chal rahi hai par bahut dheere jawab de rahi hai |
| **Service down**                 | Crash, deployment, ya server band                        |
| **Overload (zyada traffic)**     | Achanak bahut zyada requests, service sambhal nahi paati |
| **Resource exhaustion**          | Memory, CPU, threads ya database connections khatam      |
| **Bugs**                         | Code me galti ya exception                               |
| **Dependency failure**           | Doosri service, database ya third-party API fail ho gayi |
| **Bad deployment / config**      | Nayi release me issue, galat configuration               |
| **Database problem**             | Slow queries, locks, connection pool full                |
| **Third-party APIs**             | Payment gateway ya SMS service jo hamare control me nahi |

### Slow service, down service se zyada khatarnak hota hai

Ye ek bahut important baat hai.

| Situation                   | Kya hota hai                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Service completely down** | Request turant fail hoti hai (connection refused). Caller ko jaldi pata chal jaata hai                  |
| **Service slow**            | Request atki rehti hai, caller wait karta rehta hai, **threads ruk jaate hain**. Ye zyada khatarnak hai |

Slow service ki wajah se caller ke resources (threads) fas jaate hain. Isse **cascading failure** hota hai (agla topic).

### Failure ke prakar

| Prakar                    | Matlab                                                           |
| ------------------------- | ---------------------------------------------------------------- |
| **Transient (temporary)** | Kuch der ke liye, apne aap theek ho jaata hai (network glitch)   |
| **Permanent**             | Theek nahi hota jab tak koi fix na kare (code bug, service band) |

Ye fark isliye zaruri hai ki temporary failure me dobara koshish (retry) kaam karti hai, par permanent me nahi.

---

## 5. Cascading Failures

### Kya hai?

**Cascading failure** me ek service ki failure **chain reaction** ki tarah doosri services me phailti hai, aur poora system gir jaata hai.

### Real life example

**Dominoes:** Ek domino giri toh usne doosri giraayi, phir teesri, aur sab gir gaye.

### Example: ek slow service poore system ko kaise girata hai

Chain: **Client → Order Service → Inventory Service → Database**

```
Client ──► Order Service ──► Inventory Service ──► Database (SLOW ho gaya)
```

**Step by step:**

```
1. Database slow ho jaata hai
        ↓
2. Inventory Service ki queries atak gayi, response slow
        ↓
3. Inventory Service ke saare threads queries ke wait me fas gaye
        ↓
4. Inventory Service naye requests nahi le paati (threads khatam)
        ↓
5. Order Service Inventory Service ko call karti hai, jawab nahi aata
        ↓
6. Order Service ke threads bhi jawab ke wait me fas jaate hain
        ↓
7. Order Service bhi naye requests nahi le paati
        ↓
8. Order Service ko call karne wali services bhi fas gayi... aur chain aage badhti hai
        ↓
9. POORA SYSTEM DOWN
```

Ek chhoti problem (slow database) se poora system gir gaya. Ye cascading failure hai.

### Cascading failure kyu hota hai

| Karan                           | Explanation                                                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Synchronous calls**           | Caller response ka wait karta hai, aur uske threads ruk jaate hain                                                              |
| **Timeout nahi**                | Wait kabhi khatam nahi hota, threads hamesha fase rehte hain                                                                    |
| **Limited threads / resources** | Threads ya connections kam hote hain, jaldi khatam                                                                              |
| **Tight coupling**              | Services ek dusre pe bahut depend karti hain                                                                                    |
| **Retry storm**                 | Fail hone par sab services baar baar retry karti hain, jisse bimaar service pe aur load padta hai aur wo theek hi nahi ho paati |

### Retry storm ka example

```
Inventory Service overloaded hai (jawab nahi de paa rahi)
      ↓
Order Service ki har request retry karti hai (3 baar)
      ↓
Inventory Service pe load 3 guna badh gaya
      ↓
Wo aur zyada bimaar, kabhi theek nahi hoti
```

### Cascading failure ka asar

| Asar                | Matlab                                                                           |
| ------------------- | -------------------------------------------------------------------------------- |
| Poora system down   | Ek service ki wajah se sab band                                                  |
| Recovery mushkil    | Problem ki jad dhundhna mushkil, aur theek karne par bhi load wapas aa jaata hai |
| Business ka nuksaan | User khareed nahi paate, revenue jaata hai                                       |

**Isiliye resilience zaruri hai:** taaki ek service ki failure ko **wahin rok diya jaaye**, aage phailne na di jaaye.

---

## 6. Building Resilient Systems

Resilient system banane ke liye kuch **principles (sochne ke tareeke)** hote hain.

### Core principles

| Principle                                      | Matlab                                                                                                |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Failure maan ke chalo (Design for failure)** | Ye soch ke design karo ki cheezein fail hongi, "agar" nahi "kab"                                      |
| **Failure ko alag rakho (Isolation)**          | Ek hissa fail ho toh baaki hisse na girein                                                            |
| **Jaldi fail ho jao (Fail fast)**              | Lambe wait ke bajaye jaldi error de do, resources fase na rahein                                      |
| **Gracefully degrade karo**                    | Poora kaam nahi ho sakta toh kam se kam zaroori hissa chalao (jaise recommendations ke bina shopping) |
| **Redundancy rakho**                           | Ek service ki kai copies, taaki ek mare toh doosri sambhal le                                         |
| **Dependencies par bharosa mat karo**          | Doosri service kabhi bhi slow ya down ho sakti hai                                                    |
| **Dekhte raho (Observability)**                | Logs, metrics aur tracing se problem jaldi pakadna                                                    |
| **Failure ko test karo**                       | Jaan-boojh ke failure laake dekho ki system kaisa behave karta hai                                    |

### Resilient system ke kuch gun

```
Resilient system:
  ✅ Slow ya down dependency ke saath bhi crash nahi karta
  ✅ Ek service ki failure ko phailne nahi deta
  ✅ Kam resources me bhi zaroori kaam chalata hai
  ✅ Jaldi pata chal jaata hai ki kya toota
  ✅ Problem theek hote hi apne aap wapas normal ho jaata hai
```

### Resilience kahan kahan banate hain

| Level                        | Kaise                                                                              |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| **Code / Application level** | Timeouts, retry, fallback, circuit breaker (resilience patterns, aage ke lectures) |
| **Infrastructure level**     | Service ki kai copies, load balancer, auto-scaling, health checks                  |
| **Data level**               | Database replication, backups                                                      |
| **Monitoring level**         | Alerts, dashboards, logs                                                           |

Is series me hum mostly **application level** ke patterns padhenge.

### Pehle se jo cheezein humne seekhi hain (jo resilience me madad karti hain)

| Cheez                          | Kaise madad karti hai                                                       |
| ------------------------------ | --------------------------------------------------------------------------- |
| **Service Discovery (Eureka)** | Mari hui instance ko list se hata deta hai (heartbeat se)                   |
| **Load balancing**             | Kai copies me request baanta hai, ek mari toh doosri                        |
| **API Gateway**                | Ek jagah se rate limiting, filters, aur resilience features laga sakte hain |
| **Asynchronous communication** | Caller wait nahi karta, toh failure ka asar kam hota hai                    |

---

## 7. Introduction To Resilience Patterns

**Resilience patterns** wo tested tareeke hain jo failure ko sambhalte hain. Yahan sirf **naam aur ek line ka matlab** hai, har ek ka dedicated lecture aage aayega.

| Pattern             | Ek line me matlab                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Timeout**         | Jawab ka wait karne ki ek limit lagana, uske baad haar maan lena                                              |
| **Retry**           | Fail hone par (temporary failure me) dobara koshish karna                                                     |
| **Circuit Breaker** | Agar service baar baar fail ho rahi hai, toh kuch der ke liye usse call hi mat karo (jaise bijli ka fuse)     |
| **Fallback**        | Main kaam fail ho toh ek default ya backup response dena                                                      |
| **Bulkhead**        | Resources ko hisson me baant do, taaki ek hissa fail ho toh baaki na girein (jaise jahaz ke alag-alag khaane) |
| **Rate Limiter**    | Ek time me kitni requests allow karni hain, uski limit                                                        |
| **Load Balancing**  | Request ko kai copies me baantna (kuch humne dekha hai)                                                       |
| **Health Checks**   | Service zinda aur theek hai ya nahi, regular check karna                                                      |

### In patterns ka maksad

```
Failure aayi
    │
    ├── Timeout          → atakne se bachao
    ├── Retry            → temporary glitch sambhalo
    ├── Circuit Breaker  → bimaar service ko aaram do, failure ko phailne se roko
    ├── Fallback         → user ko kuch na kuch jawab do
    ├── Bulkhead         → ek failure ko alag rakho
    └── Rate Limiter     → overload se bachao
```

### Tool

Spring Boot me ye patterns aksar **Resilience4j** library se lagaye jaate hain. _(Iski detail dedicated lectures me aayegi.)_

Ye patterns akele nahi, **milke** kaam karte hain. Jaise Timeout + Retry + Circuit Breaker + Fallback saath me ek resilient call banate hain.

---

## 8. Roadmap Ahead

Aage ke lectures me hum ek ek pattern ko detail me padhenge aur Spring Boot me implement karenge.

### Aage ka plan (aam taur pe ye order hota hai)

```
1. Timeout                  ← atakne se bachna
        ↓
2. Retry                    ← temporary failure sambhalna
        ↓
3. Circuit Breaker          ← failure ko phailne se rokna
        ↓
4. Fallback                 ← backup response dena
        ↓
5. Bulkhead                 ← resources ko alag rakhna
        ↓
6. Rate Limiter             ← overload se bachna
        ↓
(Phir in sabko saath me use karna aur Resilience4j configuration)
```

_(Ye order ek aam roadmap hai. Tumhare course me exact order alag ho sakta hai, toh lecture ke hisaab se adjust kar lena.)_

### Ab tak ka safar

```
Microservices basics  →  Communication (RestTemplate, RestClient, Feign)
        →  Service Discovery (Eureka)  →  API Gateway
        →  Resilience & Fault Tolerance (ab yahan)
```

Ab tak humne services ko **banana aur jodna** seekha. Ab seekhenge ki **jab ye services fail hon, tab system ko kaise bachana hai.**

---

## Quick Revision (ek line me)

| Topic                          | Ek line me                                                                                    |
| ------------------------------ | --------------------------------------------------------------------------------------------- |
| Distributed systems ki reality | Network call fail hoti hai, slow hoti hai. Failure "kab" hai, "agar" nahi                     |
| Partial failure                | Kuch services chal rahi hain, kuch band                                                       |
| Resilience                     | Failure ko sambhal ke chalte rehna aur jaldi recover karna                                    |
| Fault tolerance                | Kuch hissa fail ho tab bhi system sahi kaam karta rahe (redundancy se)                        |
| Fark                           | Fault tolerance = kaam na ruke, Resilience = sambhal ke wapas aao                             |
| Microservices kyu fail         | Network, slow response, service down, overload, bugs, dependency failure                      |
| Slow vs down                   | Slow service zyada khatarnak, kyunki caller ke threads fas jaate hain                         |
| Cascading failure              | Ek service ki failure chain reaction se poora system girati hai (dominoes)                    |
| Cascading ke karan             | Synchronous calls, timeout nahi, limited threads, tight coupling, retry storm                 |
| Resilient system banana        | Failure maan ke design, isolation, fail fast, graceful degradation, redundancy, observability |
| Resilience patterns            | Timeout, Retry, Circuit Breaker, Fallback, Bulkhead, Rate Limiter                             |
| Tool                           | Resilience4j (aage ke lectures me)                                                            |
| Aage                           | Har pattern ka dedicated lecture aur implementation                                           |

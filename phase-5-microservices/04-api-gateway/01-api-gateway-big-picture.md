# API Gateway: The Big Picture: Notes

**Topics covered:**

1. Problem Without API Gateway
2. What Is API Gateway?
3. API Gateway Architecture
4. Benefits Of API Gateway

_(Is note me sirf concept aur big picture hai. Implementation (Spring Cloud Gateway ka code) dedicated lectures me aayega.)_

---

## 1. Problem Without API Gateway

Ab tak hamare paas ye setup hai:

```
Order Service  ──►  Inventory Service      (services ek dusre ko call karti hain)
```

Par sawaal ye hai: **bahar ka client (browser, mobile app) in services se kaise baat karega?**

### Bina API Gateway ke client ka setup

```
                        ┌──────────────────────┐
                    ┌──►│    User Service      │
                    │   │   (localhost:8081)   │
                    │   └──────────────────────┘
                    │   ┌──────────────────────┐
Client  ────────────┼──►│   Order Service      │
(Web / Mobile)      │   │   (localhost:8082)   │
                    │   └──────────────────────┘
                    │   ┌──────────────────────┐
                    ├──►│  Inventory Service   │
                    │   │   (localhost:8083)   │
                    │   └──────────────────────┘
                    │   ┌──────────────────────┐
                    └──►│   Payment Service    │
                        │   (localhost:8084)   │
                        └──────────────────────┘
```

Client **seedha har service** ko call karta hai. Isse kai problems aati hain.

### Problem 1: Client ko saari services ke address pata hone chahiye

Client (frontend/mobile app) ko har service ka URL aur port yaad rakhna padta hai.

```
http://user-service:8081/users
http://order-service:8082/orders
http://inventory-service:8083/inventory
```

Agar kisi service ka address badla, toh **client ko bhi update** karna padega (mobile app me toh user ko update install karwana padega).

### Problem 2: Client ko kai calls karni padti hain

Ek screen (jaise "Order details") ko data kai services se chahiye. Client ko **alag-alag 3-4 calls** karni padti hain.

```
Client → User Service        (user ka naam)
Client → Order Service       (order ki details)
Client → Inventory Service   (product ka stock)
Client → Payment Service     (payment status)
```

Mobile network pe 4 alag calls = **slow** aur battery bhi zyada kharch.

### Problem 3: Cross-cutting concerns har service me repeat

Ye kaam har service ko khud karne padte hain:

| Kaam                             | Problem                  |
| -------------------------------- | ------------------------ |
| **Authentication** (token check) | Har service me same code |
| **Authorization**                | Har service me repeat    |
| **Logging**                      | Har service me alag      |
| **Rate limiting**                | Har service me alag      |
| **CORS**                         | Har service me configure |
| **SSL / HTTPS**                  | Har service me setup     |

Agar 20 services hain, toh **ye code 20 baar** likhna aur maintain karna padega. Ek jagah change karna ho toh 20 jagah karna padega.

### Problem 4: Security risk

Saari internal services **direct internet pe khuli** hain. Attacker ko har service ka address aur API dikh jaata hai. Har service ko khud ko protect karna padta hai.

### Problem 5: Internal structure client ke saamne khula

Client ko pata chalta hai ki backend me kaun kaun si services hain. Kal ko hum 2 services ko merge karein ya ek ko tod ke 2 banayein, toh **client ko bhi badalna padega.**

### Problem 6: Different clients, different needs

Web, mobile, aur third-party clients ko alag-alag format ya data chahiye ho sakta hai. Har service ko sabke liye alag handle karna padta hai.

### Saari problems ek table me

| Problem                                     | Nuksaan                              |
| ------------------------------------------- | ------------------------------------ |
| Client ko saare addresses pata hone chahiye | Address badla toh client toot-ta hai |
| Kai alag calls                              | Slow aur zyada network use           |
| Auth, logging, rate limit har service me    | Code repeat, maintenance mushkil     |
| Services direct exposed                     | Security risk                        |
| Internal structure khula                    | Backend change = client change       |
| Alag clients, alag needs                    | Services pe extra bojh               |

**Zarurat:** Client aur services ke beech ek **single entry point** jo ye sab sambhal le.

---

## 2. What Is API Gateway?

**API Gateway** ek **single entry point** hai, jiske through client **saari microservices** se baat karta hai. Client ko sirf Gateway ka address pata hota hai. Gateway request ko sahi service tak pahunchata hai.

### Real life example

**Hotel ka reception desk (ya building ka security gate):** Guest seedha kisi bhi kamre me nahi ghus jaata. Pehle reception pe jaata hai. Reception pehchaan check karta hai, aur guest ko sahi kamre/department tak bhejta hai. Guest ko kamron ke andar ke rastein pata hone ki zarurat nahi.

Waise hi: client Gateway pe jaata hai, Gateway sahi service tak bhejta hai.

### Definition

> API Gateway is a single entry point for all client requests. It routes each request to the correct microservice and handles common tasks like authentication, logging and rate limiting.

### Gateway ke saath ka setup

```
                                           ┌──────────────────┐
                                       ┌──►│  User Service    │
                                       │   └──────────────────┘
                       ┌─────────────┐ │   ┌──────────────────┐
Client  ──────────────►│ API Gateway │─┼──►│  Order Service   │
(Web / Mobile)         │ (ek hi      │ │   └──────────────────┘
                       │  address)   │ │   ┌──────────────────┐
                       └─────────────┘ ├──►│ Inventory Service│
                                       │   └──────────────────┘
                                       │   ┌──────────────────┐
                                       └──►│ Payment Service  │
                                           └──────────────────┘
```

Client ke liye **sirf ek address**. Peeche kitni services hain, kahan hain, ye client ko nahi pata.

### Routing ka example

Gateway URL ke path dekh ke decide karta hai ki request kahan jaayegi:

| Client ki request       | Gateway kahan bhejta hai |
| ----------------------- | ------------------------ |
| `GET /api/users/1`      | User Service             |
| `GET /api/orders/5`     | Order Service            |
| `GET /api/inventory/10` | Inventory Service        |
| `POST /api/payments`    | Payment Service          |

### Gateway kya hai aur kya nahi

| Gateway hai                        | Gateway nahi hai            |
| ---------------------------------- | --------------------------- |
| Single entry point                 | Business logic wali service |
| Request router                     | Database wali service       |
| Cross-cutting concerns ka ek jagah | Services ka replacement     |

Gateway me **business logic nahi** hota. Wo sirf router aur guard ka kaam karta hai.

### Popular API Gateway tools

| Tool                     | Detail                                                 |
| ------------------------ | ------------------------------------------------------ |
| **Spring Cloud Gateway** | Spring ka apna gateway. **Is course me yahi use hoga** |
| Zuul                     | Purana Netflix gateway (ab naye projects me kam)       |
| Kong, NGINX              | Alag, language-independent tools                       |
| AWS API Gateway          | Cloud ka managed service                               |

---

## 3. API Gateway Architecture

### Poora architecture

```
                         ┌────────────────────────────────┐
                         │          API GATEWAY           │
                         │                                │
   Client  ─────────────►│  1. Request aayi               │
 (Web/Mobile)            │  2. Filters (auth, logging,    │
                         │     rate limit, etc.)          │
                         │  3. Route decide (kis service) │
                         │  4. Service ka address pata    │
                         │     karna (Eureka se)          │
                         │  5. Load balance + forward     │
                         └──────┬──────────────▲──────────┘
                                │              │
                    address     │              │  response
                    poochna     ▼              │
                         ┌──────────────┐      │
                         │    Eureka    │      │
                         │ (Registry)   │      │
                         └──────────────┘      │
                                │              │
                    ┌───────────┼──────────────┘
                    ▼           ▼           ▼
              ┌──────────┐ ┌──────────┐ ┌──────────┐
              │  User    │ │  Order   │ │Inventory │
              │ Service  │ │ Service  │ │ Service  │
              └──────────┘ └──────────┘ └──────────┘
                  (private network, internet se seedha nahi dikhti)
```

### Request ka poora flow

```
1. Client → Gateway:  GET /api/orders/5
        ↓
2. Gateway pe filters chalte hain
   (token valid hai? rate limit cross to nahi hua? log likho)
        ↓
3. Gateway route dekhta hai: "/api/orders/**" → ORDER-SERVICE
        ↓
4. Gateway Eureka se ORDER-SERVICE ka address leta hai
        ↓
5. Load balancing se ek instance chunta hai
        ↓
6. Request us instance ko forward karta hai
        ↓
7. Order Service jawab deti hai
        ↓
8. Gateway response pe bhi filters chala sakta hai (headers add, log, etc.)
        ↓
9. Response client ko wapas
```

### Gateway ke andar ke main concepts (naam yaad rakho)

_(Detail aage ke lectures me aayegi.)_

| Concept       | Matlab                                                                 |
| ------------- | ---------------------------------------------------------------------- |
| **Route**     | Ek rule: kaunsa path/URL kis service ko jaayega                        |
| **Predicate** | Rule ki **shart** (jaise path `/api/orders/**` ho, ya method GET ho)   |
| **Filter**    | Request/response pe kaam (auth check, header add, logging, rate limit) |

Ek route ka matlab: **"Agar (predicate) match ho, toh (filters) chalao aur (service) ko bhejo."**

### Gateway ke responsibilities

| Responsibility                      | Kya karta hai                                       |
| ----------------------------------- | --------------------------------------------------- |
| **Routing**                         | Request ko sahi service tak bhejna                  |
| **Authentication / Authorization**  | Token ya login check, ek jagah                      |
| **Load balancing**                  | Service ki kai copies me request baantna            |
| **Rate limiting**                   | Ek client kitni requests bhej sakta hai, uski limit |
| **Logging / Monitoring**            | Saari incoming requests ka record                   |
| **CORS handling**                   | Browser se cross-origin requests ko manage karna    |
| **SSL termination**                 | HTTPS Gateway pe khatam, andar simple HTTP          |
| **Request / Response modification** | Headers add/hatana, path badalna                    |
| **Resilience**                      | Timeout, retry, circuit breaker                     |
| **Aggregation (optional)**          | Kai services ka response jod ke ek response banana  |

### Gateway aur Eureka saath me

|             | Kaam                                                                             |
| ----------- | -------------------------------------------------------------------------------- |
| **Eureka**  | Batata hai ki **kaun si service kahan hai**                                      |
| **Gateway** | Client ki request ko **sahi service tak pahunchata hai**, Eureka se address leke |

Dono alag kaam karte hain aur saath me use hote hain.

### Gateway vs Load Balancer

|                   | API Gateway                                        | Load Balancer                                     |
| ----------------- | -------------------------------------------------- | ------------------------------------------------- |
| Kaam              | Smart routing + auth, rate limit, logging, etc.    | Traffic ko ek hi service ki kai copies me baantna |
| Samajh            | Application level (URL, headers, token dekhta hai) | Mostly network level, simple                      |
| Services ke beech | Kai alag services ka entry point                   | Ek service ki copies ke beech                     |

Gateway ke andar load balancing bhi hoti hai, par Gateway uske alawa bhi bahut kuch karta hai.

### Architecture me services ki security

Services ko **private network** me rakha jaata hai, aur sirf **Gateway public** hota hai. Client seedha kisi service tak pahunch hi nahi sakta. Isse security ek jagah centralized ho jaati hai.

### Gateway ko khud scale karna padta hai

Saara traffic Gateway se guzarta hai, isliye Gateway ki bhi **kai copies** chalayi jaati hain (aur unke aage ek load balancer). Warna Gateway khud bottleneck ban sakta hai.

---

## 4. Benefits Of API Gateway

| Benefit                              | Explanation                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| **Single entry point**               | Client ko sirf ek address pata hona chahiye. Services ke address badle toh client pe asar nahi         |
| **Centralized security**             | Authentication aur authorization ek jagah, har service me repeat nahi                                  |
| **Services hidden**                  | Internal structure aur addresses client se chhupe rehte hain. Backend badla toh client pe asar nahi    |
| **Less duplicate code**              | Logging, rate limiting, CORS jaise common kaam ek jagah                                                |
| **Cleaner services**                 | Services sirf business logic pe focus karti hain, common kaam Gateway sambhalta hai                    |
| **Load balancing**                   | Request kai instances me baant ti hai                                                                  |
| **Rate limiting / protection**       | Ek client zyada requests bhej ke system ko overload na kar sake                                        |
| **Easy monitoring / logging**        | Saari requests ek jagah se guzarti hain, toh track karna aasan                                         |
| **Fewer client calls (aggregation)** | Kai services ka data ek call me mil sakta hai                                                          |
| **Client-specific handling**         | Web aur mobile ke liye alag response ya format ban sakta hai                                           |
| **Easier change / versioning**       | URL version (`/v1`, `/v2`) ya services ko tod-jod ke Gateway pe route badal do, client ko nahi chhedna |
| **Protocol translation**             | Client HTTP/REST bheje, andar kuch aur protocol ho sakta hai                                           |

### Before vs After

```
BEFORE (Gateway nahi):
  Client ──► 4 alag addresses, har service me auth/logging, services exposed

AFTER (Gateway ke saath):
  Client ──► 1 address (Gateway) ──► Gateway sambhalta hai routing, auth, logging
                                      Services private aur simple
```

### Dhyan rakhne wali baatein (Gateway ki limitations)

Benefits ke saath kuch cheezein sambhalni padti hain:

| Baat                                    | Explanation                                                                                       |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Extra hop**                           | Request ek aur jagah se guzarti hai, thoda latency badhta hai                                     |
| **Single point of failure**             | Gateway down hua toh poora system client ke liye band. Isliye uski kai copies chahiye             |
| **Bottleneck ka risk**                  | Saara traffic yahin se jaata hai, scale karna padta hai                                           |
| **Extra component**                     | Ek aur cheez ko build, deploy aur maintain karna padta hai                                        |
| **Gateway me business logic mat daalo** | Wo "god service" ban ke tight coupling laa sakta hai. Usse sirf routing aur common kaam tak rakho |

---

## Quick Revision (ek line me)

| Topic                    | Ek line me                                                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Problem without Gateway  | Client ko saare addresses, kai calls, har service me auth/logging repeat, services exposed                               |
| API Gateway              | Saari microservices ke aage ek single entry point jo request sahi service tak bhejta hai                                 |
| Real life                | Hotel reception: pehchaan check karke sahi kamre tak bhejta hai                                                          |
| Route                    | Ek rule: kaunsa path kis service ko jaayega                                                                              |
| Predicate                | Route ki shart (jaise path match)                                                                                        |
| Filter                   | Request/response pe kaam (auth, logging, rate limit)                                                                     |
| Gateway + Eureka         | Eureka batata hai service kahan hai, Gateway request wahan bhejta hai                                                    |
| Gateway vs Load Balancer | Gateway smart routing + common kaam, Load Balancer sirf traffic baantna                                                  |
| Benefits                 | Single entry point, centralized security, hidden services, kam duplicate code, load balancing, rate limiting, monitoring |
| Limitations              | Extra hop, single point of failure, bottleneck risk, extra component                                                     |
| Tool                     | Spring Cloud Gateway (is course me)                                                                                      |

# Service Discovery Internals: Notes

**Topics covered:**

1. What Happens At Startup?
2. Service Registry & Local Cache
3. Heartbeats & Registry Updates
4. How Feign Client Automatically Resolves Service URL?

_(Pichle lecture me hum ne Eureka setup kiya aur use kiya. Is lecture me ye dekhenge ki **andar kya hota hai**.)_

---

## 0. Big picture

```
                    ┌─────────────────────────┐
                    │      Eureka Server      │
                    │    (Service Registry)   │
                    └───────▲──────────┬──────┘
          register,         │          │  registry
          heartbeat         │          │  (list of services)
                            │          ▼
┌──────────────────┐   ┌─────────────────────┐
│ Inventory Service│   │    Order Service    │
│   (provider)     │   │     (consumer)      │
│                  │   │  [Local Cache]      │
└──────────────────┘   └─────────────────────┘
```

Teen kaam chalte rehte hain:

1. **Register** (startup pe)
2. **Heartbeat** (zinda hone ka signal)
3. **Registry fetch** (doosri services ki list lena aur cache me rakhna)

---

## 1. What Happens At Startup?

Jab ek Eureka Client service (jaise Inventory Service) start hoti hai, toh ye steps hote hain.

### Startup ka flow

```
1. Application start hoti hai
        ↓
2. Eureka Client initialize hota hai
   (application.properties se Eureka Server ka address padhta hai)
        ↓
3. Service apni jaankari ke saath Eureka Server me REGISTER hoti hai
        ↓
4. Eureka Server registry me entry save karta hai
        ↓
5. Client Eureka se poori registry ki list FETCH karta hai
        ↓
6. Wo list client ke paas LOCAL CACHE me save hoti hai
        ↓
7. Background me heartbeat aur registry refresh ke timers chalu ho jaate hain
```

### Register karte waqt kya bheja jaata hai?

Service Eureka ko apni **instance info** bhejti hai:

| Info             | Example                                            |
| ---------------- | -------------------------------------------------- |
| Application name | `INVENTORY-SERVICE` (`spring.application.name` se) |
| Instance ID      | `host:inventory-service:8082` jaisa unique ID      |
| Host / IP        | `192.168.1.10`                                     |
| Port             | `8082`                                             |
| Status           | `UP`, `DOWN`, `STARTING`                           |
| Health check URL | Service zinda hai ya nahi dekhne ka URL            |
| Metadata         | Extra info (optional)                              |

### Registration ek REST call hi hai

Eureka Client aur Server ke beech ki baat-cheet bhi **HTTP REST calls** se hi hoti hai. Registration ke liye client Eureka Server ko ek POST request bhejta hai.

| Kaam                     | Kaise hota hai                                         |
| ------------------------ | ------------------------------------------------------ |
| Register                 | Eureka Server ko POST request (instance info ke saath) |
| Heartbeat                | Server ko PUT request (renew)                          |
| Registry fetch           | Server se GET request                                  |
| Unregister (shutdown pe) | Server ko DELETE request                               |

### Status ka lifecycle

```
STARTING  →  UP  →  DOWN / OUT_OF_SERVICE
 (start       (ready,     (band ho gayi ya
  ho rahi)    traffic le   health fail)
              sakti hai)
```

Service jab tak poori tarah ready nahi hoti, status `STARTING` rehta hai, aur ready hone par `UP` ho jaata hai. Doosri services ko sirf `UP` instances hi dikhte hain.

### Ek important baat: Eureka Server nahi mila toh?

Agar service start hote waqt Eureka Server down hai, toh register nahi ho paati aur console me errors aate hain. Par client **retry** karta rehta hai, aur Eureka Server aate hi register ho jaata hai.

---

## 2. Service Registry & Local Cache

### Service Registry kya hota hai?

Eureka Server ke andar ek **in-memory registry** hoti hai, jo ek tarah ka table hai:

| Service Name      | Instances                                          |
| ----------------- | -------------------------------------------------- |
| INVENTORY-SERVICE | `192.168.1.10:8082` (UP), `192.168.1.11:8083` (UP) |
| ORDER-SERVICE     | `192.168.1.20:8081` (UP)                           |
| PAYMENT-SERVICE   | `192.168.1.30:8084` (UP)                           |

Ye registry **memory me** hoti hai (database me nahi).

### Local Cache kya hai?

**Eureka Client bhi registry ki ek copy apne paas rakhta hai**, jise **local cache** kehte hain.

```
Eureka Server:   [ Poori Registry ]
                       │
                       │  fetch (copy)
                       ▼
Order Service:   [ Registry ki Local Cache ]
```

Matlab jab Order Service ko Inventory Service ka address chahiye, toh wo **har baar Eureka Server ko call nahi karti.** Wo apni **local cache** se address leti hai.

### Local cache kyu zaruri hai?

| Karan                  | Explanation                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| **Speed**              | Har request pe Eureka ko call karna slow hota. Cache se address turant mil jaata hai                   |
| **Eureka pe load kam** | Hazaron requests ke liye hazaron baar Eureka ko call nahi jaati                                        |
| **Resilience**         | Agar Eureka Server **down** ho jaaye, toh bhi services purani cache se ek dusre ko call kar sakti hain |

### Cache kaise update hoti hai?

| Step            | Kab                                  | Kya hota hai                                                                   |
| --------------- | ------------------------------------ | ------------------------------------------------------------------------------ |
| **Full fetch**  | Startup pe                           | Client poori registry ek baar download karta hai                               |
| **Delta fetch** | Baad me regular (default har 30 sec) | Client sirf **changes** (nayi/hatayi hui services) mangta hai, poori list nahi |

**Delta ka fayda:** Poori list baar baar transfer nahi karni padti, sirf badlaav aata hai, toh network aur load kam rehta hai.

### Cache ki limitation: stale data

Cache ek **snapshot** hai, live data nahi. Isliye kabhi kabhi:

| Situation                    | Kya ho sakta hai                                                   |
| ---------------------------- | ------------------------------------------------------------------ |
| Koi instance abhi crash hua  | Cache me abhi bhi dikh sakta hai, aur us pe call fail ho sakti hai |
| Nayi instance abhi start hui | Cache me abhi nahi dikhegi, kuch der baad dikhegi                  |

Isko **eventual consistency** kehte hain: registry ka sab jagah ek hi updated view aane me **thoda time** lagta hai.

### Server side par bhi ek cache

Eureka Server bhi apne responses ko thodi der cache karta hai (default lagbhag 30 sec), taaki baar baar registry banane ka load na pade. Isliye ek nayi service ke poore system me dikhne me **kuch second se lekar 1-2 minute tak** lag sakte hain. Isliye demo me jab service start karo, toh turant call karne par error aa sakta hai. Thoda wait karo.

---

## 3. Heartbeats & Registry Updates

### Heartbeat kya hai?

Registered service Eureka Server ko regular intervals pe ek chhota signal bhejti hai: **"Main abhi zinda hu."** Isko **heartbeat** (technically _lease renewal_) kehte hain.

```
Inventory Service ──── "Main zinda hu" ────► Eureka Server    (har 30 sec)
Inventory Service ──── "Main zinda hu" ────► Eureka Server
Inventory Service ──── "Main zinda hu" ────► Eureka Server
```

### Lease ka concept

Eureka me registration ek **lease** (kiraye ki tarah) hoti hai.

| Concept     | Matlab                                         |
| ----------- | ---------------------------------------------- |
| **Lease**   | Registration ek limited time ke liye valid hai |
| **Renewal** | Heartbeat se lease badh jaati hai              |
| **Expiry**  | Heartbeat nahi aaya toh lease khatam           |

### Default timings (yaad rakho)

| Setting                                | Default    | Matlab                                                                   |
| -------------------------------------- | ---------- | ------------------------------------------------------------------------ |
| `lease-renewal-interval-in-seconds`    | **30 sec** | Client kitni der baad heartbeat bhejta hai                               |
| `lease-expiration-duration-in-seconds` | **90 sec** | Itni der heartbeat na aaye toh Eureka instance ko mara hua maan leta hai |
| `registry-fetch-interval-seconds`      | **30 sec** | Client kitni der baad registry ki updates mangta hai                     |

Ye settings `application.properties` me badal sakte hain:

```properties
eureka.instance.lease-renewal-interval-in-seconds=10
eureka.instance.lease-expiration-duration-in-seconds=30
```

_(Local testing me aksar chhote values rakhte hain, taaki changes jaldi dikhein.)_

### Eviction: mari hui instance ko hatana

```
Inventory instance crash ho gayi (heartbeat band)
        ↓
Eureka Server 90 sec tak heartbeat ka wait karta hai
        ↓
Heartbeat nahi aaya → instance ko registry se HATA deta hai (eviction)
        ↓
Doosre clients ki cache me ye change delta fetch se pahunchta hai
        ↓
Ab koi us instance ko call nahi karta
```

Eviction ek background task karta hai, jo regular interval pe chalta hai (isliye hatne me 90 sec se thoda zyada bhi lag sakta hai).

### Graceful shutdown

Agar service **normal tareeke se band** hoti hai (crash nahi), toh wo Eureka ko ek **cancel/unregister** request bhejti hai, aur registry se **turant** hat jaati hai. 90 sec ka wait nahi lagta.

| Tareeka              | Kya hota hai                                        |
| -------------------- | --------------------------------------------------- |
| Normal shutdown      | Service khud unregister karti hai, turant hatti hai |
| Crash / network down | Heartbeat band, ~90 sec baad Eureka hataata hai     |

### Registry updates ka poora cycle

```
Naya instance start hua
   → Eureka me register
   → Eureka registry update
   → Doosre clients ki agli fetch (≈30 sec) me cache update
   → Ab sab us instance ko dekh sakte hain

Instance band hua / mar gaya
   → (graceful) turant unregister   YA   (crash) 90 sec heartbeat nahi → eviction
   → Eureka registry update
   → Clients ki agli fetch me cache update
   → Ab koi us instance ko call nahi karta
```

### Self-Preservation Mode

Eureka ka ek protection mode hai.

**Problem:** Agar network me gadbad ho jaaye aur **bahut saari instances ke heartbeat ek saath** na pahunchein, toh Eureka sabko mara hua maan ke saari registry khaali kar dega, jabki asal me services zinda hain.

**Solution:** Agar heartbeats ek threshold se zyada gir jaayein (lagbhag 85% se kam aayein), toh Eureka **eviction rok deta hai**, aur registry ko jaise hai waise rakhta hai. Isko **self-preservation mode** kehte hain.

Dashboard me iska warning dikhta hai (jaise _"EMERGENCY! EUREKA MAY BE INCORRECTLY CLAIMING INSTANCES ARE UP..."_). Local testing me aksar ye warning aati hai (kyunki kam instances hain), aur demo me ignore kar sakte ho.

|         | Matlab                                                            |
| ------- | ----------------------------------------------------------------- |
| Fayda   | Network problem me galti se saari services registry se nahi hatti |
| Nuksaan | Mari hui instances bhi list me reh sakti hain (stale)             |

---

## 4. How Feign Client Automatically Resolves Service URL?

Pichle lecture me hum ne Feign client se `url` hata diya aur sirf `name` rakha:

```java
@FeignClient(name = "inventory-service")
public interface InventoryClient {

    @GetMapping("/inventory/{id}")
    ProductDTO getProduct(@PathVariable("id") Long id);
}
```

Ab sawaal: **`inventory-service` naam se asli `host:port` kaise mil jaata hai?**

### Poora flow (step by step)

```
orderController
   │  inventoryClient.getProduct(1)
   ▼
1. Feign proxy: URL banata hai  →  http://inventory-service/inventory/1
   (yahan host ki jagah service ka NAAM hai)
   │
   ▼
2. Feign load-balancer-aware client ko ye request deta hai
   │
   ▼
3. Spring Cloud LoadBalancer: "inventory-service" ke instances kya hain?
   │
   ▼
4. Eureka Client ki LOCAL CACHE se instances ki list leta hai
   [ 192.168.1.10:8082, 192.168.1.11:8083 ]
   │
   ▼
5. Load balancing algorithm (default: round-robin) se ek instance chunta hai
   → 192.168.1.11:8083
   │
   ▼
6. Service naam ko asli host:port se REPLACE karta hai
   → http://192.168.1.11:8083/inventory/1
   │
   ▼
7. Asli HTTP call bhejta hai
   │
   ▼
8. Response aata hai → JSON se ProductDTO → Order Service ko
```

### Har component ka role

| Component                           | Kaam                                                                           |
| ----------------------------------- | ------------------------------------------------------------------------------ |
| **Feign proxy**                     | Method call ko HTTP request me badalta hai (URL me service ka naam rakhta hai) |
| **Spring Cloud LoadBalancer**       | Service naam ko dekh ke decide karta hai kaunsa instance chunna hai            |
| **DiscoveryClient (Eureka Client)** | Instances ki list deta hai, **apni local cache se**                            |
| **Eureka Server**                   | Registry ka source, par har request pe use call nahi jaati                     |
| **Load balancing algorithm**        | Kai instances me se ek chunna (default round-robin)                            |

### Ek important point

**Eureka Server ko har Feign call pe hit nahi kiya jaata.** Order Service pehle se hi registry ko apni local cache me rakhe hoti hai. Feign call ke waqt wahi cache padhi jaati hai, isliye call fast rehti hai.

```
Feign call ke waqt:
   Order Service ──► [Local Cache] ──► address mila ──► Inventory Service
                         ✗ Eureka Server ko call nahi
```

### `url` attribute ka asar

| Feign client me                                                           | Kya hota hai                                                                            |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `@FeignClient(name = "inventory-service")` (url nahi)                     | **Eureka + LoadBalancer** use hota hai, naam se address milta hai                       |
| `@FeignClient(name = "inventory-service", url = "http://localhost:8082")` | **Seedha wahi URL** use hota hai, discovery aur load balancing **bypass** ho jaate hain |

Isliye Eureka ke saath Feign me **`url` mat likhna**, warna discovery kaam hi nahi karegi.

### Round-robin load balancing

```
Call 1 → Inventory Instance 1
Call 2 → Inventory Instance 2
Call 3 → Inventory Instance 1
Call 4 → Inventory Instance 2
```

Ye **client-side load balancing** hai: balancing ka decision **client (Order Service) ke andar** hota hai, kisi alag load balancer machine me nahi.

### RestClient / RestTemplate me bhi wahi mechanism

`@LoadBalanced` lagane par RestClient/RestTemplate me bhi yahi cheez hoti hai: URL me service ka naam (`http://inventory-service/...`), aur LoadBalancer + Eureka cache se asli address milta hai.

---

## Poora picture ek jagah

```
STARTUP
  Inventory Service ──register──► Eureka Server
  Order Service     ──register──► Eureka Server
  Order Service     ◄──full registry fetch── Eureka Server  → LOCAL CACHE

RUNTIME (background, regular)
  Har 30 sec: Heartbeat (zinda hu)        → Eureka Server
  Har 30 sec: Delta fetch (changes)       ← Eureka Server → cache update

REQUEST
  Order Service → Feign → LoadBalancer → LOCAL CACHE → instance chuna → call

FAILURE
  Instance crash → heartbeat band → ~90 sec baad eviction → cache update
```

---

## Quick Revision (ek line me)

| Topic                | Ek line me                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| Startup              | Client register hota hai, poori registry fetch karta hai, local cache banata hai, timers chalu |
| Registration         | Instance info (naam, IP, port, status) Eureka ko REST call se bheji jaati hai                  |
| Registry             | Eureka Server ke andar in-memory table (service naam → instances)                              |
| Local cache          | Har client registry ki copy rakhta hai, fast aur Eureka down hone par bhi kaam karta hai       |
| Delta fetch          | Poori list ki jagah sirf changes (default har 30 sec)                                          |
| Stale data           | Cache snapshot hai, thodi der purani ho sakti hai (eventual consistency)                       |
| Heartbeat            | Har 30 sec "main zinda hu" ka signal (lease renewal)                                           |
| Eviction             | ~90 sec heartbeat nahi aaya toh instance registry se hat jaata hai                             |
| Graceful shutdown    | Service khud unregister karti hai, turant hatti hai                                            |
| Self-preservation    | Network problem me Eureka eviction rok deta hai (dashboard me warning)                         |
| Feign URL resolution | Feign → LoadBalancer → Eureka client ki local cache → instance chuna → naam ki jagah host:port |
| `url` attribute      | Feign me `url` diya toh discovery aur load balancing bypass                                    |
| Load balancing       | Client-side, default round-robin                                                               |

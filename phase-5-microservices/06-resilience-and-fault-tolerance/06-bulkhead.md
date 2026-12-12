# Bulkhead In Spring Boot Microservices Using Resilience4j: Notes

**Topics covered:**

1. The Problem
2. What Is Bulkhead?
3. Why Is It Called Bulkhead?
4. Types of Bulkhead
   - Semaphore Bulkhead
   - Thread Pool Bulkhead
5. Demo

---

## 1. The Problem

Order Service ke paas **limited threads** hote hain (Spring Boot ka embedded Tomcat by default lagbhag **200 threads** rakhta hai). Har incoming request ek thread leti hai.

Order Service ke kai endpoints hain, jo alag-alag services ko call karte hain:

```
Order Service
   ├── /orders/check      ──► Inventory Service   (slow ho gayi hai)
   ├── /orders/pay        ──► Payment Service     (theek hai)
   └── /orders/history    ──► Database            (theek hai)
```

### Ab Inventory Service slow ho jaati hai

```
Request to /orders/check  →  thread 1  →  Inventory ka wait (30 sec)...
Request to /orders/check  →  thread 2  →  Inventory ka wait (30 sec)...
Request to /orders/check  →  thread 3  →  Inventory ka wait (30 sec)...
...
Request to /orders/check  →  thread 200 →  Inventory ka wait...

Sab 200 threads Inventory ke wait me fas gaye
```

### Fir kya hota hai

```
Request to /orders/pay      →  koi thread khaali nahi  ❌ (Payment theek hai, phir bhi fail)
Request to /orders/history  →  koi thread khaali nahi  ❌ (Database theek hai, phir bhi fail)
```

| Problem                                    | Explanation                                                                             |
| ------------------------------------------ | --------------------------------------------------------------------------------------- |
| **Ek slow service sab kuch roak deti hai** | Inventory ki wajah se **poori Order Service** nahi chal paati                           |
| **Healthy endpoints bhi fail**             | `/pay` aur `/history` ka Inventory se koi lena dena nahi, par unhe thread hi nahi milta |
| **Shared resource**                        | Saare endpoints **ek hi thread pool** share karte hain                                  |
| **Cascading failure**                      | Order Service gir gayi toh uspe depend karne wali services bhi girti hain               |

### Time Limiter aur Circuit Breaker se bhi ye puri tarah solve kyu nahi hota

| Pattern             | Kya karta hai                     | Kami                                                                                                                                               |
| ------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Time Limiter**    | Ek call ko max time deta hai      | Time limit tak (jaise 2 sec) har call thread rokti hai. Bahut saari requests ek saath aayein toh saare threads **2 second ke liye** fas jaate hain |
| **Circuit Breaker** | Failure zyada hone par calls band | Circuit OPEN hone me **kuch calls lagti hain**. Us dauraan threads fas sakte hain                                                                  |

Humein ek aisa tareeka chahiye jo **ek dependency ke liye limited resources hi dede**, taaki wo slow ho toh bhi **baaki system ke resources** bache rahein.

---

## 2. What Is Bulkhead?

**Bulkhead** pattern ek dependency (ya feature) ke liye **resources ko alag aur limited** kar deta hai. Isse ek hissa fail ya slow ho toh uska asar sirf **usi hisse tak** rehta hai, poore system tak nahi phailta.

### Definition

> A Bulkhead isolates resources (like threads or concurrent calls) for each dependency, so a failure or slowness in one part cannot consume all resources and bring down the whole system.

### Bulkhead ke saath

```
Order Service (200 threads)
   ├── /orders/check  ──► Inventory   [Bulkhead: max 10 concurrent calls]
   ├── /orders/pay    ──► Payment     [Bulkhead: max 20 concurrent calls]
   └── /orders/history ──► Database

Inventory slow hui:
   10 calls Inventory ke wait me fas gayi (limit poori)
   11vi call se aage ki calls → TURANT reject (BulkheadFullException) / fallback

   Baaki 190 threads → /pay, /history aaram se chalte rahe ✅
```

|                    | Bulkhead ke bina           | Bulkhead ke saath            |
| ------------------ | -------------------------- | ---------------------------- |
| Inventory slow     | Saare 200 threads fas gaye | Sirf 10 threads fase         |
| `/pay`, `/history` | Fail                       | **Chalte rehte hain**        |
| Extra requests     | Wait me atakti hain        | **Turant reject / fallback** |

### Bulkhead kya karta hai

| Kaam                             | Matlab                                     |
| -------------------------------- | ------------------------------------------ |
| **Concurrent calls limit karna** | Ek dependency ko ek saath max N calls      |
| **Resources alag rakhna**        | Har dependency ka apna "hissa"             |
| **Limit cross hone par**         | Turant reject (ya thoda wait) aur fallback |
| **Failure ko contain karna**     | Ek ka problem baaki tak nahi jaata         |

---

## 3. Why Is It Called Bulkhead?

**Bulkhead** ek **jahaz (ship)** ka shabd hai.

### Jahaz ka design

Ek bade jahaz ke andar ka hissa **kai alag-alag compartments** (khaane) me baanta hota hai, jinke beech **majboot deewarein (bulkheads)** hoti hain, jo paani nahi jaane deti.

```
Bina bulkhead ka jahaz:                Bulkhead wala jahaz:
┌───────────────────────────┐          ┌─────┬─────┬─────┬─────┐
│                           │          │  1  │  2  │  3  │  4  │
│   Ek bada khula hissa     │          │     │ 💧 │     │     │
│   💧 paani bhar gaya      │          └─────┴─────┴─────┴─────┘
│   → poora jahaz doob gaya │          Khaana 2 me paani aaya, par deewar ki
└───────────────────────────┘          wajah se baaki khaane safe
                                       → jahaz tairta rehta hai
```

**Agar jahaz me ek jagah chhed ho jaaye**, toh paani sirf **us ek compartment** me bharta hai, baaki compartments ki deewarein use rok deti hain, aur **jahaz doobta nahi.**

### Software me wahi idea

| Jahaz             | Microservices                                                    |
| ----------------- | ---------------------------------------------------------------- |
| Jahaz             | Poori application / service                                      |
| Compartment       | Ek dependency ke liye alag resources (threads, concurrent calls) |
| Deewar (bulkhead) | Limit (jaise max 10 concurrent calls)                            |
| Paani bharna      | Slow ya failing dependency                                       |
| Jahaz na doobna   | Baaki system chalta rehta hai                                    |

Isliye isse **Bulkhead pattern** kehte hain: ek hissa fail ho jaaye toh poora system na doobe.

---

## 4. Types of Bulkhead

Resilience4j me Bulkhead ke **do types** hain.

| Type                     | Kaise limit karta hai                                      |
| ------------------------ | ---------------------------------------------------------- |
| **Semaphore Bulkhead**   | **Concurrent calls ki ginti** limit karta hai (ek counter) |
| **Thread Pool Bulkhead** | Dependency ke liye **alag thread pool** deta hai           |

```
Semaphore Bulkhead:       caller ke thread pe call chalti hai, bas ginti limit
Thread Pool Bulkhead:     call ek alag, dedicated thread pool me chalti hai
```

---

### 4.1 Semaphore Bulkhead

**Semaphore** ek counter hai jo ginta hai ki ek time pe kitni calls chal rahi hain. Jab limit poori ho jaati hai, toh nayi calls ko **andar nahi jaane deta.**

### Real life example

**Parking lot (ya cinema hall):** Parking me 10 jagah hain. 10 gaadiyan aa gayi toh 11vi gaadi ko **gate pe hi rok diya** jaata hai. Koi gaadi nikle toh ek jagah khaali hoti hai.

### Kaise kaam karta hai

```
max-concurrent-calls = 3

Call 1 aayi  →  permits 3 → 2  →  chal rahi hai
Call 2 aayi  →  permits 2 → 1  →  chal rahi hai
Call 3 aayi  →  permits 1 → 0  →  chal rahi hai
Call 4 aayi  →  permits 0      →  BulkheadFullException (reject) ❌
Call 1 khatam →  permits 0 → 1
Call 5 aayi  →  permits 1 → 0  →  chal rahi hai ✅
```

### Semaphore Bulkhead ki khaasiyat

| Point                        | Detail                                                                 |
| ---------------------------- | ---------------------------------------------------------------------- |
| **Kis thread pe chalta hai** | **Caller ka apna thread** (Tomcat ka request thread). Alag thread nahi |
| **Kya limit karta hai**      | Ek saath chalne wali calls ki ginti                                    |
| **Overhead**                 | **Bahut kam** (sirf ek counter)                                        |
| **Method ka return type**    | **Normal (synchronous)**, `CompletableFuture` zaruri nahi              |
| **Default type**             | Haan, `@Bulkhead` ka default yahi hai                                  |
| **Queue**                    | Nahi. Limit poori hui toh reject (ya `max-wait-duration` tak wait)     |
| **Best for**                 | Synchronous, blocking calls (RestClient, Feign, normal service calls)  |

### Config

```yaml
resilience4j:
  bulkhead:
    instances:
      inventoryService:
        max-concurrent-calls: 3
        max-wait-duration: 0
```

| Property               | Matlab                                                                 | Default               |
| ---------------------- | ---------------------------------------------------------------------- | --------------------- |
| `max-concurrent-calls` | Ek saath **maximum kitni calls** chal sakti hain                       | **25**                |
| `max-wait-duration`    | Limit poori ho toh nayi call **kitni der wait** kare (permit milne ka) | **0** (turant reject) |

**`max-wait-duration`:**

| Value   | Matlab                                                                               |
| ------- | ------------------------------------------------------------------------------------ |
| `0`     | Wait nahi. Limit poori hui toh **turant** `BulkheadFullException`                    |
| `500ms` | Itni der tak wait. Is beech koi call khatam hui toh permit mil jaayega, warna reject |

Wait lamba rakhne se **threads wait me fasenge**, jo Bulkhead ka maksad hi tod deta hai. Isliye aksar `0` ya bahut chhota rakhte hain.

### Code

```java
@Service
public class InventoryService {

    private final RestClient restClient;

    public InventoryService(RestClient restClient) {
        this.restClient = restClient;
    }

    @Bulkhead(name = "inventoryService", type = Bulkhead.Type.SEMAPHORE,
              fallbackMethod = "getProductFallback")
    public ProductDTO getProduct(Long id) {
        return restClient.get()
                .uri("/inventory/{id}", id)
                .retrieve()
                .body(ProductDTO.class);
    }

    public ProductDTO getProductFallback(Long id, Throwable ex) {
        System.out.println("Fallback: " + ex.getClass().getSimpleName());
        return new ProductDTO(id, "Too many requests, try later", 0);
    }
}
```

| Part                             | Matlab                                                    |
| -------------------------------- | --------------------------------------------------------- |
| `@Bulkhead`                      | Is method pe bulkhead lagao                               |
| `name`                           | Config ke instance ka naam                                |
| `type = Bulkhead.Type.SEMAPHORE` | Semaphore wala (ye default hai, na bhi likho toh chalega) |
| `fallbackMethod`                 | Limit poori hone par (ya failure par) chalne wala method  |

Limit poori hone par exception: **`BulkheadFullException`**.

### Semaphore Bulkhead ki limitation

| Limitation                                     | Explanation                                                      |
| ---------------------------------------------- | ---------------------------------------------------------------- |
| **Caller ka thread phir bhi istemal hota hai** | Jo calls andar hain (jaise 3), wo Tomcat ke 3 threads rokti hain |
| **Call ko cancel nahi kar sakta**              | Sirf ginti rakhta hai, running call nahi rokta                   |
| **Thread level isolation nahi**                | Alag thread pool nahi, bas ginti                                 |

Par **limit ke baad ki saari calls reject** ho jaati hain, isliye baaki Tomcat threads bache rehte hain. Isse zyada tar cases me kaam ban jaata hai.

---

### 4.2 Thread Pool Bulkhead

**Thread Pool Bulkhead** me us dependency ke liye ek **alag, dedicated thread pool** hota hai. Call **us pool ke thread me chalti hai**, caller ke thread me nahi.

### Real life example

**Restaurant ki alag kitchens:** Ek restaurant me Chinese, Indian aur Dessert ke liye **alag-alag kitchens aur alag chefs** hain. Chinese kitchen ke chef busy ho gaye toh Indian aur Dessert kitchens ke chef free rehte hain, aur unka kaam nahi rukta.

### Kaise kaam karta hai

```
Request thread (Tomcat)                  Inventory ke liye alag Thread Pool
        │                                ┌────────────────────────────┐
        │  call submit karta hai ──────► │ thread 1 ← kaam chal raha  │
        │  (turant free ho jaata hai)    │ thread 2 ← kaam chal raha  │
        │                                │ Queue: [call, call, call]  │
        ▼                                └────────────────────────────┘
  CompletableFuture wapas milta hai       Pool + queue full → reject
```

1. Call ko **Inventory ke thread pool** me bheja jaata hai.
2. Agar pool ke saare threads busy hain, toh call **queue** me jaati hai.
3. Agar **queue bhi full** hai, toh `BulkheadFullException`.
4. Caller ka (Tomcat) thread **turant free** ho jaata hai, kyunki kaam alag thread me ho raha hai.

### Thread Pool Bulkhead ki khaasiyat

| Point                        | Detail                                                                |
| ---------------------------- | --------------------------------------------------------------------- |
| **Kis thread pe chalta hai** | **Alag, dedicated thread pool**                                       |
| **Isolation**                | **Zyada mazboot.** Dependency ke threads alag, caller ke threads alag |
| **Queue**                    | **Haan.** Pool busy ho toh calls queue me wait karti hain             |
| **Overhead**                 | Zyada (alag threads, context switching)                               |
| **Method ka return type**    | **`CompletableFuture<T>` zaruri**                                     |
| **Best for**                 | Jab strong isolation chahiye, ya async/non-blocking style             |

### Config

```yaml
resilience4j:
  thread-pool-bulkhead:
    instances:
      inventoryService:
        core-thread-pool-size: 2
        max-thread-pool-size: 4
        queue-capacity: 5
        keep-alive-duration: 20ms
```

| Property                | Matlab                                                        | Default       |
| ----------------------- | ------------------------------------------------------------- | ------------- |
| `core-thread-pool-size` | Pool me **hamesha rehne wale** threads                        | CPU cores - 1 |
| `max-thread-pool-size`  | Pool me **maximum** threads                                   | CPU cores     |
| `queue-capacity`        | Queue me **kitni calls** wait kar sakti hain                  | 100           |
| `keep-alive-duration`   | Extra (core se zyada) threads kitni der idle rehke band honge | 20 ms         |

**Capacity ka hisaab:**

```
Kul capacity = max-thread-pool-size + queue-capacity = 4 + 5 = 9 calls
10vi call → BulkheadFullException
```

### Code

```java
@Bulkhead(name = "inventoryService", type = Bulkhead.Type.THREADPOOL,
          fallbackMethod = "getProductFallback")
public CompletableFuture<ProductDTO> getProduct(Long id) {
    return CompletableFuture.supplyAsync(() ->
            restClient.get()
                    .uri("/inventory/{id}", id)
                    .retrieve()
                    .body(ProductDTO.class)
    );
}

public CompletableFuture<ProductDTO> getProductFallback(Long id, Throwable ex) {
    return CompletableFuture.completedFuture(
            new ProductDTO(id, "Too many requests, try later", 0));
}
```

**Dhyan:** Thread Pool Bulkhead me method `CompletableFuture<T>` return karta hai. (CompletableFuture ka concept Time Limiter wale lecture me samjha tha.) Bulkhead khud call ko apne thread pool me chalata hai.

### Semaphore vs Thread Pool Bulkhead

| Point                            | Semaphore Bulkhead                        | Thread Pool Bulkhead           |
| -------------------------------- | ----------------------------------------- | ------------------------------ |
| **Kaise limit karta hai**        | Concurrent calls ki **ginti**             | **Alag thread pool** + queue   |
| **Call kis thread me**           | **Caller ke thread** me                   | **Bulkhead ke thread pool** me |
| **Return type**                  | **Normal**                                | **`CompletableFuture`**        |
| **Queue**                        | Nahi                                      | **Haan**                       |
| **Isolation**                    | Kam (sirf ginti)                          | **Zyada** (alag threads)       |
| **Overhead**                     | **Kam**                                   | Zyada                          |
| **Caller thread free hota hai?** | Nahi (call khatam hone tak)               | **Haan** (async)               |
| **Configuration**                | Simple (2 properties)                     | Thoda zyada (pool size, queue) |
| **Kab use karo**                 | Normal synchronous calls, zyada tar cases | Strong isolation ya async code |
| **Default**                      | Haan                                      | Nahi                           |

### Kab kaunsa

| Situation                                                          | Kaunsa          |
| ------------------------------------------------------------------ | --------------- |
| Normal REST/Feign call, simple chahiye                             | **Semaphore**   |
| Chhota overhead chahiye                                            | **Semaphore**   |
| Dependency bahut slow aur unreliable hai, strong isolation chahiye | **Thread Pool** |
| Code pehle se `CompletableFuture` / async hai                      | **Thread Pool** |

**Zyada tar fresher projects me Semaphore Bulkhead** hi kaafi hota hai.

---

## Bulkhead aur baaki Resilience patterns

| Pattern             | Kya limit/control karta hai                                       |
| ------------------- | ----------------------------------------------------------------- |
| **Retry**           | Fail hone par dobara try                                          |
| **Circuit Breaker** | Failure zyada ho toh calls band                                   |
| **Time Limiter**    | Ek call ka **time**                                               |
| **Rate Limiter**    | Ek time period me **kitni calls** (rate)                          |
| **Bulkhead**        | Ek saath **kitni calls chal rahi hain** (concurrency / resources) |

### Rate Limiter vs Bulkhead (confusion hota hai)

|                      | Rate Limiter                                   | Bulkhead                                         |
| -------------------- | ---------------------------------------------- | ------------------------------------------------ |
| Kya naapta hai       | **Time ke hisaab se** requests (10 per second) | **Ek saath** chal rahi calls (max 10 concurrent) |
| Call khatam hone par | Koi farak nahi, rate ki ginti time se refresh  | **Permit wapas aa jaata hai**                    |
| Maksad               | Overload se bachna, fair use                   | Resource isolation, failure contain karna        |
| Example              | "Ek second me 5 requests"                      | "Ek time pe 5 calls chal sakti hain"             |

Example: Agar ek call 10 second leti hai:

- **Rate Limiter** (5 per second): har second 5 nayi calls aa sakti hain, aur 10 sec me 50 calls chal rahi hongi
- **Bulkhead** (max 5 concurrent): ek time pe sirf 5 chalengi, baaki reject

### Order me kaise lagta hai

```
Retry
  └── CircuitBreaker
        └── RateLimiter
              └── TimeLimiter
                    └── Bulkhead      ← sabse andar (method ke sabse paas)
                          └── method
```

### Saath me use

```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "fallback")
@Bulkhead(name = "inventoryService")
public ProductDTO getProduct(Long id) { ... }
```

`BulkheadFullException` Circuit Breaker ko ek failure ki tarah dikh sakti hai. Fallback **sabse bahar wale pattern** pe lagao (jaisa Circuit Breaker wale lecture me dekha tha).

---

## 5. Demo

### Setup

```
Order Service (8081)  ──►  Inventory Service (8082)
 (Bulkhead yahan)            (jaan-boojh ke slow)
```

Order Service ke **do endpoints** rakhenge:

| Endpoint             | Kya karta hai                                                      |
| -------------------- | ------------------------------------------------------------------ |
| `/orders/check/{id}` | Inventory Service ko call (**bulkhead yahan**)                     |
| `/orders/ping`       | Koi call nahi, turant "pong" (**Inventory se koi lena dena nahi**) |

### Step 1: Inventory Service ko slow banana

```java
@RestController
@RequestMapping("/inventory")
public class InventoryController {

    private long delayMillis = 0;

    @GetMapping("/{id}")
    public ProductDTO getProduct(@PathVariable Long id) throws InterruptedException {
        if (delayMillis > 0) {
            Thread.sleep(delayMillis);
        }
        return new ProductDTO(id, "Laptop", 10);
    }

    @PostMapping("/delay/{ms}")
    public String setDelay(@PathVariable long ms) {
        this.delayMillis = ms;
        return "delay = " + ms + " ms";
    }
}
```

### Step 2: Order Service

**Config:**

```yaml
server:
  tomcat:
    threads:
      max: 5 # demo ke liye Tomcat ke threads bahut kam

resilience4j:
  bulkhead:
    instances:
      inventoryService:
        max-concurrent-calls: 2
        max-wait-duration: 0
```

_(Tomcat ke threads 5 isliye, taaki demo me thread starvation jaldi dikhe. Real me 200 hote hain.)_

**Controller aur service:**

```java
@GetMapping("/check/{id}")
public ProductDTO check(@PathVariable Long id) {
    return inventoryService.getProduct(id);
}

@GetMapping("/ping")
public String ping() {
    return "pong";
}
```

Service me `@Bulkhead` wala `getProduct` (upar ka Semaphore code).

### Step 3: Pehle Bulkhead ke BINA dekho (problem samajhne ke liye)

1. Service me `@Bulkhead` abhi hata do (ya comment kar do).
2. Inventory ko slow karo: `POST localhost:8082/inventory/delay/10000` (10 sec).
3. **6 requests ek saath** `/orders/check/1` pe bhejo.
4. Turant `/orders/ping` hit karo.

```
Tomcat ke 5 threads → 5 requests Inventory ke wait me fase (10 sec)
6th request        → queue me wait
/orders/ping       → koi thread free nahi → ATAK GAYA ❌ (jabki ping ka Inventory se kuch lena dena nahi)
```

**Ye wahi problem hai:** ek slow dependency ne poori service ko roak diya.

### Step 4: Ab Bulkhead lagao

1. `@Bulkhead` wapas lagao (max-concurrent-calls: 2).
2. Service restart karo.
3. Inventory abhi bhi 10 sec delay pe.
4. Dobara **6 requests ek saath** `/orders/check/1` pe bhejo.

**Result:**

```
Request 1  →  Inventory me gayi (10 sec wait)       permit 2 → 1
Request 2  →  Inventory me gayi (10 sec wait)       permit 1 → 0
Request 3  →  TURANT fallback (BulkheadFullException) ✅
Request 4  →  TURANT fallback
Request 5  →  TURANT fallback
Request 6  →  TURANT fallback

/orders/ping  →  "pong" TURANT ✅   (3 Tomcat threads abhi free hain)
```

Console me:

```
Fallback: BulkheadFullException
```

Sirf 2 threads Inventory ke wait me fase, baaki 3 free rahe, aur `/ping` bina rukavat ke chalta raha.

### Ek saath requests kaise bhejein

Postman ka Runner requests ek ke baad ek bhejta hai, ek saath nahi. Concurrent testing ke liye:

**Git Bash / Linux / Mac:**

```bash
for i in {1..6}; do curl http://localhost:8081/orders/check/1 & done
```

(`&` har command ko background me chalata hai, toh sab ek saath jaati hain.)

**Windows PowerShell:**

```powershell
1..6 | ForEach-Object { Start-Job { Invoke-RestMethod http://localhost:8081/orders/check/1 } }
```

Ya **JMeter / Apache Bench (ab)** jaise tools. Ya browser ke 6 tabs ek saath.

### Step 5: Bulkhead ki state dekhna

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, bulkheads, bulkheadevents, metrics
```

| Endpoint                                                             | Kya dikhata hai                             |
| -------------------------------------------------------------------- | ------------------------------------------- |
| `/actuator/bulkheads`                                                | Bulkhead instances                          |
| `/actuator/bulkheadevents`                                           | Events (call permitted, rejected, finished) |
| `/actuator/metrics/resilience4j.bulkhead.available.concurrent.calls` | Abhi kitne permits bache hain               |

### Step 6: Thread Pool Bulkhead try karo (optional)

1. Method ko `CompletableFuture<ProductDTO>` return karne wala banao (Thread Pool wala code upar hai).
2. Config:

```yaml
resilience4j:
  thread-pool-bulkhead:
    instances:
      inventoryService:
        core-thread-pool-size: 2
        max-thread-pool-size: 2
        queue-capacity: 1
```

3. Capacity = 2 threads + 1 queue = 3 calls.
4. 6 requests ek saath bhejo.

```
Request 1, 2  →  pool ke 2 threads me chal rahi hain
Request 3     →  queue me wait
Request 4, 5, 6 →  BulkheadFullException (fallback)
```

### Demo me kya observe karna hai

| Cheez                        | Kya dekhna hai                                                                                       |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Bulkhead ke bina**         | Slow Inventory ki wajah se `/ping` bhi atak jaata hai                                                |
| **Bulkhead ke saath**        | Extra calls turant reject, `/ping` turant chalta hai                                                 |
| **Exception**                | `BulkheadFullException`                                                                              |
| **Permit**                   | Call khatam hote hi permit wapas aa jaata hai                                                        |
| **Semaphore vs Thread Pool** | Thread pool me queue ki wajah se ek extra call wait karti hai, rejection thodi der se shuru hoti hai |

---

## Common galtiyan

| Problem                                   | Wajah / Fix                                                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Bulkhead kaam nahi kar raha               | AOP dependency missing, ya self-invocation (usi class ke andar se call)                         |
| Limit poori hone par bhi reject nahi hota | Default `max-concurrent-calls` 25 hai. Testing ke liye chhota rakho                             |
| Config apply nahi hui                     | `@Bulkhead(name=...)` ka naam config ke instance se match nahi karta                            |
| Thread Pool type me error                 | Method `CompletableFuture` return nahi karta                                                    |
| Thread pool ki config nahi lagi           | Config ka prefix `resilience4j.thread-pool-bulkhead` hai (semaphore ka `resilience4j.bulkhead`) |
| Demo me saari requests ek-ek karke gayi   | Requests concurrent nahi thi. `&` ya JMeter use karo                                            |
| `max-wait-duration` bada rakha            | Threads wait me fas ke bulkhead ka maksad toot jaata hai. `0` ya chhota rakho                   |
| Fallback nahi chala                       | Return type ya parameters match nahi                                                            |

---

## Quick Revision (ek line me)

| Topic                    | Ek line me                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| Problem                  | Ek slow dependency saare threads kha leti hai, aur healthy endpoints bhi fail ho jaate hain |
| Bulkhead                 | Ek dependency ke liye limited, alag resources, taaki failure phailey nahi                   |
| Naam kyu                 | Jahaz ke watertight compartments, ek me paani aaye toh jahaz na doobe                       |
| Do types                 | Semaphore Bulkhead aur Thread Pool Bulkhead                                                 |
| Semaphore                | Concurrent calls ki ginti limit, caller ke thread me chalta hai, kam overhead, default      |
| Thread Pool              | Dedicated thread pool + queue, strong isolation, `CompletableFuture` zaruri                 |
| Semaphore config         | `max-concurrent-calls` (default 25), `max-wait-duration` (default 0)                        |
| Thread pool config       | `core-thread-pool-size`, `max-thread-pool-size`, `queue-capacity`, `keep-alive-duration`    |
| Exception                | `BulkheadFullException`                                                                     |
| Config prefix            | `resilience4j.bulkhead` (semaphore), `resilience4j.thread-pool-bulkhead` (thread pool)      |
| `@Bulkhead`              | `name`, `type` (`SEMAPHORE` ya `THREADPOOL`), `fallbackMethod`                              |
| Rate Limiter vs Bulkhead | Rate Limiter: time ke hisaab se rate. Bulkhead: ek saath chal rahi calls                    |
| Order                    | Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead → method                      |
| Zyada tar kaunsa         | Semaphore Bulkhead kaafi hota hai                                                           |
| Limitation               | AOP proxy: public method, self-invocation bypass                                            |

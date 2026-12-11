# Time Limiter In Spring Boot Microservices Using Resilience4j: Notes

**Topics covered:**

1. The Problem
2. What Is Time Limiter?
3. Why Do We Need It?
4. Time Limiter Flow
5. Timeout vs Time Limiter
6. Implementation & Configuration
7. Demo

---

## 1. The Problem

Order Service, Inventory Service ko call karti hai. Ab Inventory Service **down nahi hai, par bahut slow hai.**

```
Order Service ──► Inventory Service (jawab dene me 30 second laga raha hai)
```

### Slow service, down service se zyada khatarnak kyu hai

| Situation        | Kya hota hai                                                                                |
| ---------------- | ------------------------------------------------------------------------------------------- |
| **Service down** | Connection turant fail ho jaata hai. Caller ko jaldi pata chal jaata hai                    |
| **Service slow** | Request **atki rehti hai**. Caller wait karta rehta hai, aur uska **thread ruka rehta hai** |

### Bina limit ke kya hota hai

```
Request 1  → thread 1 → Inventory ka wait (30 sec)...
Request 2  → thread 2 → Inventory ka wait (30 sec)...
Request 3  → thread 3 → Inventory ka wait (30 sec)...
...
Request 200 → thread 200 → saare threads fas gaye

Request 201 → koi thread bacha hi nahi → Order Service naye requests nahi le paati
```

| Problem                     | Explanation                                                      |
| --------------------------- | ---------------------------------------------------------------- |
| **User ko lamba wait**      | Page 30 second tak load hota rehta hai                           |
| **Threads khatam**          | Saare threads wait me fas jaate hain                             |
| **Order Service khud down** | Naye requests (jo Inventory se related bhi nahi) bhi nahi chalte |
| **Cascading failure**       | Order Service ke upar wali services bhi atak jaati hain          |

**Zarurat:** Ek call ko **maximum kitna time dena hai, ye tay karna**, aur us time ke baad **haar maan lena** (wait band, fallback ya error).

---

## 2. What Is Time Limiter?

**Time Limiter** Resilience4j ka ek pattern hai jo ek operation ko **maximum time limit** me bandh deta hai. Agar operation us time me poora nahi hua, toh usse **timeout** maana jaata hai aur turant error ya fallback diya jaata hai.

### Real life example

**Exam ka time limit:** 3 ghante ka paper hai. 3 ghante ke baad copy le li jaati hai, chahe tumne likha ho ya nahi. Tum hamesha ke liye wait nahi kar sakte.

Ya **restaurant me order:** "Agar 30 minute me khana nahi aaya, toh hum chale jaayenge."

### Definition

> A Time Limiter sets a maximum time for an operation to complete. If it takes longer, the operation is treated as failed (timed out) and the caller gets an exception or a fallback.

### Example

```
Time limit: 2 seconds

Call 1:  Inventory 500ms me jawab diya   →  OK, response mila
Call 2:  Inventory 1.8s me jawab diya    →  OK, response mila
Call 3:  Inventory 5s tak jawab nahi     →  2s par TIMEOUT, fallback turant
```

### Time Limiter kya karta hai

| Kaam                             | Matlab                                               |
| -------------------------------- | ---------------------------------------------------- |
| **Time limit lagana**            | Call ko max time dena (jaise 2 sec)                  |
| **Time cross hone par**          | `TimeoutException` throw karna                       |
| **Running task ko cancel karna** | (Config se) wo atka hua task cancel karne ki koshish |
| **Fallback**                     | Timeout par default response dena                    |

---

## 3. Why Do We Need It?

| Karan                            | Explanation                                                                                              |
| -------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Threads ko atakne se bachana** | Slow service ke wait me threads hamesha ke liye nahi fasenge                                             |
| **Fail fast**                    | Lambe wait ke bajaye jaldi error ya fallback                                                             |
| **Cascading failure rokna**      | Ek slow service poore system ko slow nahi karegi                                                         |
| **Predictable response time**    | Hum pehle se jaante hain ki maximum kitna time lagega                                                    |
| **User experience**              | 30 second ke wait ki jagah 2 second me fallback                                                          |
| **Circuit Breaker ko madad**     | Timeout ek failure maani jaati hai, jisse Circuit Breaker slow service ko pehchaan ke trip kar sakta hai |
| **SLA follow karna**             | "Humari API 3 second me jawab degi" jaise promise pure karna                                             |

### Time Limiter ke bina sab kuch ruk jaata hai

```
Bina Time Limiter:   User ──► Order ──► Inventory (slow)  ── 30 sec ──► jawab
Time Limiter ke saath: User ──► Order ──► Inventory (slow)  ── 2 sec ──► TIMEOUT → fallback
```

---

## 4. Time Limiter Flow

### Pehle ek zaruri baat

Resilience4j ka Time Limiter **asynchronous (CompletableFuture)** code ke saath kaam karta hai. Matlab jis method pe `@TimeLimiter` lagana hai, wo normal value ki jagah **`CompletableFuture<T>` return karna chahiye.**

**Kyu?** Time Limiter ko ek aisi cheez chahiye jise wo "wait" kar sake aur time khatam hone par "cancel" kar sake. `CompletableFuture` (ek future result) me ye possible hai. Agar method seedha value return kare (synchronous), toh Time Limiter ke paas beech me rukne ka tareeka nahi hota.

### Flow step by step

```
Caller (Controller)
     │  inventoryService.getProduct(1)
     ▼
Time Limiter proxy (AOP)
     │
     ▼
Method ko ek alag thread me chalaya jaata hai (CompletableFuture)
     │
     ├── Time limit (jaise 2 sec) ka timer shuru
     │
     ▼
Future ka result aane ka wait... (maximum 2 sec)
     │
     ├── 2 sec ke ANDAR result aa gaya  ──►  result caller ko do
     │
     └── 2 sec me result NAHI aaya
              │
              ▼
         Future ko cancel karne ki koshish (cancel-running-future)
              │
              ▼
         TimeoutException throw
              │
              ▼
         Fallback method chale (agar diya hai)
```

### Flow ko ek line me

```
Call → future me chalao → max time tak wait → result mila? haan: return | nahi: cancel + TimeoutException → fallback
```

### Ek zaruri baat: cancel ka matlab

Time Limiter `future.cancel(true)` se running task ko **interrupt** karne ki koshish karta hai. Par **har cheez interrupt nahi hoti.** Agar ek HTTP call kisi aise tareeke se wait kar rahi hai jo interrupt support nahi karta, toh wo background me chalti reh sakti hai, chahe caller ko timeout mil gaya ho.

Isliye Time Limiter ke saath-saath **HTTP client ke apne timeouts** (connect aur read timeout) bhi lagane chahiye. Ye agla topic hai.

### Time Limiter aur baaki patterns ka order

Resilience4j me annotations ek fixed order me lagte hain:

```
Retry
  └── CircuitBreaker
        └── RateLimiter
              └── TimeLimiter
                    └── Bulkhead
                          └── actual method
```

Time Limiter **Circuit Breaker ke andar** hai. Isliye timeout hone par wo `TimeoutException` Circuit Breaker ko **failure** ki tarah dikhta hai. Isse slow service par circuit OPEN ho sakta hai, jo hum chahte hain.

---

## 5. Timeout vs Time Limiter

Dono ka maksad ek hi lagta hai (zyada wait nahi karna), par ye alag cheezein hain.

### Timeout (HTTP client ka timeout)

Ye **HTTP client ya library ka apna setting** hota hai (RestClient, RestTemplate, Feign, database driver).

| Type                | Matlab                                                  |
| ------------------- | ------------------------------------------------------- |
| **Connect timeout** | Doosri service se **connection banane** me kitna wait   |
| **Read timeout**    | Connection ban gaya, ab **response aane** ka kitna wait |

```
Client ──(connect timeout)──► Server se connection
Client ──(read timeout)─────► Server ka response
```

### Time Limiter (Resilience4j)

Ye **poore operation** pe ek **upar se (outer)** time limit lagata hai, chahe usme kitni bhi cheezein ho.

### Fark

| Point                              | Timeout (HTTP client)                      | Time Limiter (Resilience4j)                             |
| ---------------------------------- | ------------------------------------------ | ------------------------------------------------------- |
| **Kahan lagta hai**                | HTTP client / library ke andar             | Method ke upar (AOP annotation)                         |
| **Kya naapta hai**                 | **Ek network operation** (connect ya read) | **Poora operation** (kai calls, processing, sab milke)  |
| **Kaun implement karta hai**       | Client library                             | Resilience4j                                            |
| **Kaun si cheezein cover**         | Sirf wahi library jisme set kiya           | Koi bhi code (DB, HTTP, ya kuch bhi) jo future me chale |
| **Config**                         | Har client me alag tareeke se              | Ek jaisi config (`resilience4j.timelimiter...`)         |
| **Circuit Breaker se integration** | Nahi (khud nahi)                           | **Haan**, timeout failure ki tarah gina jaata hai       |
| **Return type**                    | Normal method chalega                      | `CompletableFuture` chahiye                             |
| **Cancel karna**                   | Connection toot jaata hai (real)           | Future cancel (par running thread rukna zaruri nahi)    |
| **Monitoring**                     | Alag se                                    | Resilience4j ke metrics aur events                      |

### Ek example se samjho

```java
@TimeLimiter(name = "orderFlow")   // Time Limiter: poore method pe 5 sec
public CompletableFuture<Order> createOrder() {
    return CompletableFuture.supplyAsync(() -> {
        user = userClient.getUser();        // HTTP timeout: is call pe 2 sec
        stock = inventoryClient.getStock(); // HTTP timeout: is call pe 2 sec
        payment = paymentClient.pay();      // HTTP timeout: is call pe 2 sec
        ...
    });
}
```

|                                        | Kya naapta hai                                        |
| -------------------------------------- | ----------------------------------------------------- |
| **Har client ka read timeout (2 sec)** | Har **ek call** ko max 2 sec                          |
| **Time Limiter (5 sec)**               | **Teeno calls milke** (poora `createOrder`) max 5 sec |

Agar har call 1.9 second le (har ek timeout ke andar), par teeno milke 5.7 second ho jaayein, toh **client timeouts nahi lagenge, par Time Limiter timeout dega.**

### Dono saath me kyu use karein

```
Time Limiter (outer)      ← poore operation ki limit, aur Circuit Breaker se judta hai
   └── HTTP client timeouts (inner)   ← real network call ko sach me rokta hai, connection chhodta hai
```

| Layer                   | Kaam                                                                 |
| ----------------------- | -------------------------------------------------------------------- |
| **HTTP client timeout** | Sach me network resource chhod deta hai (thread aur connection free) |
| **Time Limiter**        | Operation ki upar se limit + Resilience4j patterns se judna          |

Sirf Time Limiter lagaoge toh caller ko jaldi jawab milega, par background me HTTP call chalti reh sakti hai. Sirf client timeout lagaoge toh poore operation ki limit nahi hogi. **Dono achha combination hain.**

---

## 6. Implementation & Configuration

### Step 1: Dependencies

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

_(Wahi dependencies jo Rate Limiter aur Circuit Breaker me thi. Version ke hisaab se artifact ka naam alag ho sakta hai.)_

### Step 2: Configuration (`application.yml`)

```yaml
resilience4j:
  timelimiter:
    instances:
      inventoryService:
        timeout-duration: 2s
        cancel-running-future: true
```

### Config ke properties

| Property                | Matlab                                                                              | Default      |
| ----------------------- | ----------------------------------------------------------------------------------- | ------------ |
| `timeout-duration`      | Maximum kitna time wait karna hai                                                   | **1 second** |
| `cancel-running-future` | Timeout hone par chalte hue future ko **cancel** karne ki koshish karni hai ya nahi | `true`       |

Sirf ye do hi main properties hain, isliye Time Limiter ki config bahut chhoti hai.

**`cancel-running-future`:**
| Value | Matlab |
|---|---|
| `true` | Timeout par running task ko interrupt karne ki koshish |
| `false` | Task ko chalne do (bas caller ko timeout mil jaayega) |

### Step 3: Method `CompletableFuture` return karega

```java
@Service
public class InventoryService {

    private final RestClient restClient;

    public InventoryService(RestClient restClient) {
        this.restClient = restClient;
    }

    @TimeLimiter(name = "inventoryService", fallbackMethod = "getProductFallback")
    public CompletableFuture<ProductDTO> getProduct(Long id) {
        return CompletableFuture.supplyAsync(() ->
                restClient.get()
                        .uri("/inventory/{id}", id)
                        .retrieve()
                        .body(ProductDTO.class)
        );
    }

    public CompletableFuture<ProductDTO> getProductFallback(Long id, Throwable ex) {
        System.out.println("Fallback: " + ex.getClass().getSimpleName());
        return CompletableFuture.completedFuture(
                new ProductDTO(id, "Inventory slow, try later", 0));
    }
}
```

| Part                                        | Matlab                                     |
| ------------------------------------------- | ------------------------------------------ |
| `@TimeLimiter`                              | Is method pe time limit lagao              |
| `name`                                      | Config me instance ka naam                 |
| Return type `CompletableFuture<ProductDTO>` | **Zaruri.** Time Limiter ko future chahiye |
| `CompletableFuture.supplyAsync(...)`        | Asli kaam ko alag thread me chalata hai    |
| `fallbackMethod`                            | Timeout par chalne wala method             |

### Fallback method ke rules

| Rule                 | Explanation                                                                   |
| -------------------- | ----------------------------------------------------------------------------- |
| **Return type same** | `CompletableFuture<ProductDTO>`                                               |
| **Parameters**       | Original ke arguments + last me exception (`Throwable` ya `TimeoutException`) |
| **Return kaise**     | `CompletableFuture.completedFuture(value)`                                    |

### Step 4: Controller

Time Limiter wala method `CompletableFuture` return karta hai, toh controller bhi `CompletableFuture` return kar sakta hai. Spring MVC isse apne aap handle karta hai.

```java
@GetMapping("/check/{id}")
public CompletableFuture<ProductDTO> check(@PathVariable Long id) {
    return inventoryService.getProduct(id);
}
```

Ya agar seedha value chahiye toh `.join()` ya `.get()` laga sakte ho:

```java
return inventoryService.getProduct(id).join();
```

### Thread pool ka dhyan

`CompletableFuture.supplyAsync(...)` bina executor ke **common ForkJoinPool** use karta hai, jo poori JVM me shared hota hai aur chhota hota hai. Real projects me **apna thread pool (executor)** dete hain:

```java
@Bean
public Executor inventoryExecutor() {
    return Executors.newFixedThreadPool(10);
}

// use
CompletableFuture.supplyAsync(() -> ..., inventoryExecutor);
```

Isse ek slow service ke calls baaki kaam ke threads nahi khaate. _(Ye idea Bulkhead pattern se judta hai, jo aage ke lecture me aayega.)_

### HTTP client timeout bhi lagao (recommended)

RestClient me read timeout request factory se set hota hai:

```java
@Bean
public RestClient restClient(RestClient.Builder builder) {
    SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
    factory.setConnectTimeout(Duration.ofSeconds(1));
    factory.setReadTimeout(Duration.ofSeconds(3));

    return builder
            .baseUrl("http://localhost:8082")
            .requestFactory(factory)
            .build();
}
```

Feign me `connectTimeout` aur `readTimeout` Feign config se lagte hain (jo humne Feign Advanced me dekha).

### Time Limiter + Circuit Breaker saath me

```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "fallback")
@TimeLimiter(name = "inventoryService")
public CompletableFuture<ProductDTO> getProduct(Long id) { ... }
```

```
Slow Inventory
    ↓
Time Limiter: 2 sec me timeout → TimeoutException
    ↓
Circuit Breaker is exception ko FAILURE ginta hai
    ↓
Failure rate zyada hui → Circuit OPEN
    ↓
Aage ki calls turant fallback (Inventory ko call hi nahi)
```

Yahi wajah hai ki Time Limiter, Circuit Breaker ke saath achha kaam karta hai. Timeout ke bina slow service circuit ko trip hi nahi karwati (kyunki wo fail nahi, sirf slow hoti hai).

### Common galtiyan

| Problem                                         | Wajah / Fix                                                                     |
| ----------------------------------------------- | ------------------------------------------------------------------------------- |
| Time Limiter kaam nahi karta                    | Method `CompletableFuture` return nahi karta. Return type badlo                 |
| Config apply nahi hui                           | `@TimeLimiter(name=...)` ka naam config instance se match nahi karta            |
| Timeout ke baad bhi downstream call chalti rahi | `cancel-running-future` interrupt kar paaya nahi, HTTP client timeout bhi lagao |
| Fallback nahi chala                             | Return type `CompletableFuture<...>` nahi, ya parameters match nahi             |
| Default 1 sec me hi timeout aa raha hai         | `timeout-duration` set nahi kiya (default 1 second hai)                         |
| Retry hota rehta hai timeout par                | Retry ka config dekho (timeout par retry karna hai ya nahi)                     |
| Annotation chal hi nahi raha                    | AOP dependency missing, ya self-invocation (usi class ke andar se call)         |

---

## 7. Demo

### Setup

```
Order Service (8081)  ──►  Inventory Service (8082)
 (Time Limiter yahan)         (jaan-boojh ke slow banayi)
```

### Step 1: Inventory Service ko slow banana

Humein Inventory Service ko **jab chahein slow** karwana hai.

```java
@RestController
@RequestMapping("/inventory")
public class InventoryController {

    private long delayMillis = 0;

    @GetMapping("/{id}")
    public ProductDTO getProduct(@PathVariable Long id) throws InterruptedException {
        if (delayMillis > 0) {
            System.out.println("Inventory sleeping for " + delayMillis + " ms");
            Thread.sleep(delayMillis);
        }
        return new ProductDTO(id, "Laptop", 10);
    }

    // delay set karne ke liye
    @PostMapping("/delay/{ms}")
    public String setDelay(@PathVariable long ms) {
        this.delayMillis = ms;
        return "delay = " + ms + " ms";
    }
}
```

### Step 2: Order Service me Time Limiter

Section 6 ka code use karo, config:

```yaml
resilience4j:
  timelimiter:
    instances:
      inventoryService:
        timeout-duration: 2s
        cancel-running-future: true
```

### Step 3: Demo ke steps

**Phase A: Inventory normal (koi delay nahi)**

```
GET localhost:8081/orders/check/1
```

```
Response: {"id":1,"name":"Laptop","stock":10}     (turant, real response)
```

**Phase B: Inventory ko slow karo (5 second)**

```
POST localhost:8082/inventory/delay/5000
```

Ab Order Service se call karo:

```
GET localhost:8081/orders/check/1
```

**Bina Time Limiter ke** user 5 second wait karta. **Time Limiter ke saath:**

```
Response (2 second me): {"id":1,"name":"Inventory slow, try later","stock":0}
Console:   Fallback: TimeoutException
```

Inventory Service ke console me "sleeping for 5000 ms" dikhega, par Order Service ne **2 second baad hi haar maan li** aur fallback de diya.

**Phase C: Delay time limit ke andar rakho**

```
POST localhost:8082/inventory/delay/1000
```

```
GET localhost:8081/orders/check/1   →  1 second me real response (2 sec limit ke andar)
```

**Phase D: Time limit badal ke dekho**

`timeout-duration: 6s` karke restart karo aur delay 5000 rakho. Ab response **5 second baad real data** ke saath aayega, kyunki limit (6s) se kam hai.

### Demo me kya observe karna hai

| Cheez                 | Kya dekhna hai                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------- |
| **Response time**     | 5 sec delay ke bawajood user ko ~2 sec me jawab (fallback)                                  |
| **Exception**         | Fallback me `TimeoutException`                                                              |
| **Limit ke andar**    | Delay 1s aur limit 2s hone par real response                                                |
| **Default value**     | `timeout-duration` na dene par sirf 1 second ki limit                                       |
| **Inventory ke logs** | Order ke timeout ke baad bhi Inventory apna kaam poora kar sakti hai (cancel ki limitation) |

### Circuit Breaker ke saath (optional demo)

1. Circuit Breaker config me `sliding-window-size: 5`, `minimum-number-of-calls: 5` rakho.
2. Inventory ko 5 sec delay do.
3. Order Service ko 5-6 baar hit karo.
4. Pehle har call 2 second le ke timeout (fallback) degi.
5. Fir circuit **OPEN** ho jaayega, aur aage ki calls **turant** fallback dengi (2 second ka wait bhi nahi).

Is tarah Time Limiter slow service ko pehchaanta hai aur Circuit Breaker use ke baad band kar deta hai.

---

## Quick Revision (ek line me)

| Topic                        | Ek line me                                                                                           |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| Problem                      | Slow service ki wajah se request atakti hai, threads fas jaate hain, system slow ya down             |
| Slow vs down                 | Slow zyada khatarnak: threads ruke rehte hain                                                        |
| Time Limiter                 | Ek operation ko max time dena, cross hone par timeout aur fallback                                   |
| Real life                    | Exam ka time limit, 3 ghante baad copy le li jaati hai                                               |
| Kyu chahiye                  | Threads bachana, fail fast, cascading failure rokna, predictable response time                       |
| Return type                  | Method ko `CompletableFuture<T>` return karna padta hai                                              |
| Flow                         | Future me chalao → max time wait → result mila: return, nahi: cancel + `TimeoutException` → fallback |
| `timeout-duration`           | Max wait (default **1 second**)                                                                      |
| `cancel-running-future`      | Timeout par running task cancel karna (default true)                                                 |
| Exception                    | `TimeoutException`                                                                                   |
| Cancel ki limitation         | Running thread/HTTP call rukna zaruri nahi, isliye HTTP client timeout bhi lagao                     |
| HTTP timeout vs Time Limiter | HTTP: ek network operation (connect/read). Time Limiter: poora operation upar se                     |
| Dono saath                   | HTTP client timeout (inner) + Time Limiter (outer)                                                   |
| Circuit Breaker ke saath     | Timeout failure ginta hai, slow service par circuit OPEN ho sakta hai                                |
| Order                        | Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead → method                               |
| Thread pool                  | `supplyAsync` me apna executor do, common pool mat use karo                                          |
| Limitation                   | AOP proxy: public method, self-invocation bypass                                                     |

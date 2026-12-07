# Retry Pattern In Spring Boot: Notes

**Topics covered:**

1. What Is Retry?
2. Retry In Spring Boot
3. Demo
4. How Retry Works Internally

---

## 1. What Is Retry?

### Pehle failure ke do prakar yaad karo

Resilience wale lecture me hum ne dekha tha ki failure do tarah ke hote hain:

| Prakar                    | Matlab                                                 | Example                                                                     |
| ------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------- |
| **Transient (temporary)** | Kuch der ke liye hota hai, apne aap theek ho jaata hai | Network glitch, service ek second ke liye busy, database connection timeout |
| **Permanent**             | Theek nahi hota jab tak koi fix na kare                | Code bug, galat URL, service band                                           |

**Retry pattern transient failure ke liye hai.**

### Retry kya hai?

**Retry** ka matlab hai: ek operation fail ho jaaye, toh **kuch der baad usse dobara try karna**, kyunki ho sakta hai problem temporary thi aur ab theek ho gayi ho.

### Real life example

**Phone call:** Tumne kisi ko call kiya aur line busy aayi. Tum ek-do minute baad **dobara call** karte ho. Ho sakta hai ab line mil jaaye. Ye retry hai.

### Retry ke bina vs retry ke saath

```
Bina retry:
  Order Service ──► Inventory Service  ❌ (ek second ka glitch)
  → Order fail, user ko error

Retry ke saath:
  Order Service ──► Inventory Service  ❌ (glitch)
  (thoda wait)
  Order Service ──► Inventory Service  ✅ (ab chal gaya)
  → Order success, user ko pata bhi nahi chala
```

### Retry ke important concepts

| Concept                    | Matlab                                              |
| -------------------------- | --------------------------------------------------- |
| **Max attempts**           | Kul kitni baar try karna hai (pehli call milake)    |
| **Wait / backoff**         | Har try ke beech kitna wait karna hai               |
| **Kis exception pe retry** | Sirf wahi errors jo temporary ho sakte hain         |
| **Recovery (fallback)**    | Saari koshish ke baad bhi fail ho toh kya karna hai |

### Backoff strategies

Retry ke beech wait karna zaruri hai, warna turant dobara call karne se bimaar service pe aur load padta hai.

| Strategy                          | Matlab                                 | Example (delay 1 sec) |
| --------------------------------- | -------------------------------------- | --------------------- |
| **Fixed backoff**                 | Har baar same wait                     | 1s, 1s, 1s            |
| **Exponential backoff**           | Har baar wait double (ya multiply)     | 1s, 2s, 4s            |
| **Exponential + jitter (random)** | Exponential me thoda random time jodna | 1.2s, 2.7s, 3.9s      |

**Jitter kyu?** Agar 100 clients ek saath fail hue aur sab exactly 1 sec baad retry karein, toh sabki requests ek saath aayengi aur service phir gir jaayegi. Thoda random wait se requests failti hain (spread hoti hain).

### Retry kab sahi hai, kab nahi

| Sahi hai                                                    | Galat hai                                                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Temporary network glitch                                    | Permanent errors (400 Bad Request, 404 Not Found)                                           |
| Timeout, connection reset, 503                              | Business error (insufficient balance, validation fail)                                      |
| **Idempotent** operations (GET, jaisa har baar same result) | **Non-idempotent** (POST jo paisa kaatta hai), jab tak duplicate se bachne ka tareeka na ho |

**Bada khatra:** Agar payment ka POST retry hua aur pehli request actually succeed ho chuki thi (bas response nahi aaya), toh **do baar paisa kat sakta hai.**

### Retry storm

Agar service bimaar hai aur **har client 3 baar retry** kare, toh us par load **3 guna** ho jaata hai. Wo theek hone ki jagah aur gir jaati hai. Isse **retry storm** kehte hain. Isliye retry ke saath **backoff, limit aur circuit breaker** zaruri hain.

### Retry ke faayde aur nuksaan

| Faayda                                    | Nuksaan                                           |
| ----------------------------------------- | ------------------------------------------------- |
| Temporary failure user se chhup jaati hai | Response time badh jaata hai (wait + dobara call) |
| Simple aur effective                      | Bimaar service pe extra load                      |
| Success rate badhta hai                   | Non-idempotent operations me duplicate ka khatra  |

---

## 2. Retry In Spring Boot

Spring Boot me retry **Spring Retry** library se lagaya jaata hai.

### Version ka dhyan rakho

|                                  | Detail                                                                                              |
| -------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Spring Retry library**         | Alag library (`spring-retry`), `@EnableRetry`, `@Retryable`, `@Recover`. **Is lecture me yahi hai** |
| **Naye Spring Framework (7) me** | Retry ka apna core support bhi aa gaya hai, jisme alag annotations/classes ho sakte hain            |

Neeche ka note **Spring Retry library** ke hisaab se hai. Tumhare project ke version me annotations ka package ya naam alag ho sakta hai, toh lecture me jo teacher ne likha hai wahi use karo.

### Step 1: Dependencies

```xml
<dependency>
    <groupId>org.springframework.retry</groupId>
    <artifactId>spring-retry</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

| Dependency     | Kyu                                                                          |
| -------------- | ---------------------------------------------------------------------------- |
| `spring-retry` | Retry ki library                                                             |
| AOP starter    | Retry **AOP (proxy)** pe chalta hai (jo humne AOP wale lecture me padha tha) |

_(Naye Spring Boot versions me dono ki version/artifact ka naam alag ho sakta hai. Initializr ya docs se check kar lena.)_

### Step 2: `@EnableRetry`

Main class ya kisi configuration class pe lagao:

```java
@SpringBootApplication
@EnableRetry
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

**`@EnableRetry`** Spring ko batata hai: _"`@Retryable` wale methods ke liye retry ka proxy banao."_ Iske bina `@Retryable` kaam nahi karta.

### Step 3: `@Retryable` method pe lagana

```java
@Service
public class InventoryService {

    @Retryable(
        retryFor = { RuntimeException.class },
        maxAttempts = 3,
        backoff = @Backoff(delay = 2000)
    )
    public ProductDTO getProduct(Long id) {
        // yahan doosri service ko call (jo fail ho sakti hai)
        return inventoryClient.getProduct(id);
    }
}
```

### `@Retryable` ke attributes

| Attribute     | Matlab                                                                          |
| ------------- | ------------------------------------------------------------------------------- |
| `retryFor`    | **Kis exceptions pe retry karna hai.** (Purane version me `value` ya `include`) |
| `noRetryFor`  | Kis exceptions pe **retry nahi** karna                                          |
| `maxAttempts` | Kul kitni baar try karna hai. **Default 3. Isme pehli call bhi gini jaati hai** |
| `backoff`     | Har try ke beech wait (`@Backoff`)                                              |

**Dhyan:** `maxAttempts = 3` ka matlab **1 original call + 2 retries**, kul 3 baar. 3 retries nahi.

### `@Backoff` ke attributes

| Attribute    | Matlab                                       |
| ------------ | -------------------------------------------- |
| `delay`      | Pehla wait (milliseconds)                    |
| `multiplier` | Har baar wait kitne guna badhe (exponential) |
| `maxDelay`   | Wait kabhi isse zyada nahi                   |
| `random`     | `true` karne par jitter (random) judta hai   |

```java
// Fixed: har baar 2 second
backoff = @Backoff(delay = 2000)

// Exponential: 1s, 2s, 4s
backoff = @Backoff(delay = 1000, multiplier = 2)

// Exponential with cap
backoff = @Backoff(delay = 1000, multiplier = 2, maxDelay = 5000)
```

Agar `@Backoff` na do, toh default me **1 second fixed** wait hota hai.

### Step 4: `@Recover` (saari koshish ke baad)

Agar saari attempts fail ho jaayein, toh exception seedha caller ko jaati hai. Usse bachne ke liye ek **recovery method** de sakte hain:

```java
@Service
public class InventoryService {

    @Retryable(retryFor = RuntimeException.class, maxAttempts = 3,
               backoff = @Backoff(delay = 2000))
    public ProductDTO getProduct(Long id) {
        return inventoryClient.getProduct(id);
    }

    @Recover
    public ProductDTO recover(RuntimeException ex, Long id) {
        // saari attempts fail hone ke baad yahan aata hai
        return new ProductDTO(id, "Unavailable", 0);   // default response
    }
}
```

### `@Recover` ke rules (important)

| Rule                          | Explanation                                        |
| ----------------------------- | -------------------------------------------------- |
| **Return type same**          | Jo `@Retryable` method return karta hai, wahi      |
| **Pehla parameter exception** | Jis exception pe retry hua (`RuntimeException ex`) |
| **Baaki parameters same**     | Original method ke arguments (`Long id`)           |
| **Same class me**             | `@Retryable` wale class me hi hona chahiye         |

Agar `@Recover` nahi hai aur saari attempts fail hui, toh exception caller ko jaati hai (ya `ExhaustedRetryException`).

### Kisi specific exception pe retry nahi

```java
@Retryable(
    retryFor = { ResourceAccessException.class },     // network problem pe retry
    noRetryFor = { IllegalArgumentException.class },  // galat input pe nahi
    maxAttempts = 3
)
```

### Programmatic tareeka: `RetryTemplate` (annotation ke bina)

Agar annotation ki jagah code se control chahiye:

```java
RetryTemplate retryTemplate = RetryTemplate.builder()
        .maxAttempts(3)
        .fixedBackoff(1000)
        .retryOn(RuntimeException.class)
        .build();

ProductDTO product = retryTemplate.execute(context -> inventoryClient.getProduct(1L));
```

Annotation wala tareeka zyada common aur simple hai. `RetryTemplate` tab kaam aata hai jab retry ko ek hi jagah ke andar manually control karna ho.

---

## 3. Demo

### Setup

Do services:

```
Order Service (8081)  ──►  Inventory Service (8082)
   (retry yahan)              (fail simulate karegi)
```

### Step 1: Inventory Service me failure simulate karna

Retry dekhne ke liye humein ek aisi service chahiye jo **kuch baar fail ho aur phir chal jaaye.**

```java
@RestController
@RequestMapping("/inventory")
public class InventoryController {

    private int attempt = 0;

    @GetMapping("/{id}")
    public ProductDTO getProduct(@PathVariable Long id) {
        attempt++;
        System.out.println("Inventory call number: " + attempt);

        if (attempt % 3 != 0) {     // 1 aur 2 pe fail, 3 pe success
            throw new RuntimeException("Temporary failure");
        }
        return new ProductDTO(id, "Laptop", 10);
    }
}
```

Isme har 3rd call pe success milta hai, pehle do fail hote hain (500 error).

### Step 2: Order Service me retry lagana

```java
@Service
public class InventoryService {

    private final RestClient restClient;

    public InventoryService(RestClient restClient) {
        this.restClient = restClient;
    }

    @Retryable(retryFor = RuntimeException.class, maxAttempts = 3,
               backoff = @Backoff(delay = 2000))
    public ProductDTO getProduct(Long id) {
        System.out.println("Calling Inventory Service...");
        return restClient.get()
                .uri("/inventory/{id}", id)
                .retrieve()
                .body(ProductDTO.class);
    }

    @Recover
    public ProductDTO recover(RuntimeException ex, Long id) {
        System.out.println("All retries failed. Returning default.");
        return new ProductDTO(id, "Unavailable", 0);
    }
}
```

_(RestClient ka 5xx error `HttpServerErrorException` throw karta hai, jo `RuntimeException` ka hi subclass hai, isliye `retryFor = RuntimeException.class` pe pakda jaata hai.)_

### Step 3: Controller

```java
@GetMapping("/check/{id}")
public ProductDTO check(@PathVariable Long id) {
    return inventoryService.getProduct(id);
}
```

### Step 4: Test karo

Postman: `GET http://localhost:8081/orders/check/1`

**Order Service ke logs (success wala case, 3rd attempt pe):**

```
Calling Inventory Service...        ← attempt 1, fail
(2 second wait)
Calling Inventory Service...        ← attempt 2, fail
(2 second wait)
Calling Inventory Service...        ← attempt 3, SUCCESS
```

User ko response mila (~4 second baad). Use pata bhi nahi chala ki 2 baar fail hua.

### Failure wala case dekhna

Inventory Service me condition badal do taaki hamesha fail ho (`throw` hamesha), phir call karo:

```
Calling Inventory Service...   ← attempt 1, fail
Calling Inventory Service...   ← attempt 2, fail
Calling Inventory Service...   ← attempt 3, fail
All retries failed. Returning default.     ← @Recover chala
```

Response: `{"id":1, "name":"Unavailable", "stock":0}` (default).

### Demo me kya observe karna hai

| Cheez                 | Kya dekhna hai                                        |
| --------------------- | ----------------------------------------------------- |
| **Attempts ki ginti** | `maxAttempts = 3` pe kul 3 baar call (1 + 2 retries)  |
| **Wait**              | Har attempt ke beech `delay` jitna wait               |
| **Total time**        | 2 sec x 2 waits = ~4 sec extra                        |
| **`@Recover`**        | Sab fail hone ke baad hi chalta hai                   |
| **Exponential**       | `multiplier = 2` karke dekho, wait 2s, 4s ban jaayega |

### Common errors / galtiyan

| Problem                                                          | Wajah / Fix                                                                                                         |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Retry kaam hi nahi kar raha**                                  | `@EnableRetry` lagana bhool gaye, ya AOP dependency missing                                                         |
| **Retry nahi hua jab method ko usi class ke andar se call kiya** | **Self-invocation problem.** Proxy bypass ho jaata hai (AOP ka wahi gotcha). Method ko **doosre bean** se call karo |
| `@Recover` nahi chala                                            | Return type ya parameters match nahi kar rahe (pehla parameter exception, baaki original ke same)                   |
| Retry hua par `@Recover` ne exception di                         | Recover ka exception type retry wale exception se match nahi kar raha                                               |
| Retry galat jagah hua                                            | `retryFor` bahut broad hai (jaise `Exception.class`). Sirf temporary exceptions rakho                               |
| Method private hai                                               | `@Retryable` sirf **public** methods pe (proxy ki wajah se)                                                         |

---

## 4. How Retry Works Internally

Retry ka internal mechanism **AOP (proxy)** pe chalta hai, wahi jo hum ne AOP aur `@Transactional` ke saath padha tha.

### Step 1: Startup pe kya hota hai

```
@EnableRetry
     ↓
Spring ek Retry advisor (AOP) register karta hai
     ↓
Jin beans me @Retryable methods hain, unke liye PROXY banta hai
     ↓
Container me asli bean ki jagah ye proxy hota hai
```

Jab tum `InventoryService` inject karte ho, toh tumhe **asli object nahi, uska proxy** milta hai.

### Step 2: Method call hone par kya hota hai

```
Controller
   │  inventoryService.getProduct(1)
   ▼
PROXY (retry interceptor)
   │
   ▼
RetryTemplate.execute(...)
   │
   ┌───────────────────────────────────────────┐
   │  Loop:                                    │
   │   1. Retry allowed hai? (policy check)    │
   │   2. Asli method call karo                │
   │   3. Success? → result return, khatam     │
   │   4. Exception aaya?                      │
   │       - Retry ke layak exception hai?     │
   │       - Attempts bache hain?              │
   │       - Haan → backoff (wait) → loop      │
   └───────────────────────────────────────────┘
   │
   ▼
Attempts khatam?
   ├── @Recover hai → recover method chalao
   └── nahi hai     → exception throw karo
```

### Flow ka dusra roop (step by step)

```
Attempt 1  →  method call  →  Exception
                  ↓
        Policy: retry karna hai? (haan)
                  ↓
        Backoff: 2 sec wait
                  ↓
Attempt 2  →  method call  →  Exception
                  ↓
        Policy: retry karna hai? (haan)
                  ↓
        Backoff: 2 sec wait
                  ↓
Attempt 3  →  method call  →  Exception
                  ↓
        Policy: attempts khatam
                  ↓
        @Recover chalao  (ya exception throw)
```

### Internal components

| Component            | Kaam                                                                           |
| -------------------- | ------------------------------------------------------------------------------ |
| **Proxy (AOP)**      | `@Retryable` wale bean ko wrap karta hai, call ko beech me pakadta hai         |
| **RetryInterceptor** | Proxy ke andar ka hissa, jo `@Retryable` ke attributes padhta hai              |
| **RetryTemplate**    | Asli retry ka loop chalane wala engine                                         |
| **RetryPolicy**      | Decide karta hai ki retry karna hai ya nahi (kitni attempts, kaunsa exception) |
| **BackOffPolicy**    | Retry ke beech wait kitna ho (fixed, exponential)                              |
| **RetryContext**     | Current retry ki state (ab tak kitni attempts hui, last exception)             |
| **RecoveryCallback** | Saari attempts ke baad chalne wala code (`@Recover` method)                    |

### Annotation se component ka mapping

| Annotation attribute                    | Kaunsa internal component banta hai |
| --------------------------------------- | ----------------------------------- |
| `maxAttempts`, `retryFor`, `noRetryFor` | **RetryPolicy**                     |
| `@Backoff(delay, multiplier, maxDelay)` | **BackOffPolicy**                   |
| `@Recover`                              | **RecoveryCallback**                |

### Proxy ki wajah se limitations

Retry AOP proxy pe chalta hai, isliye wahi limitations lagu hoti hain jo `@Transactional` me thi:

| Limitation           | Explanation                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| **Self-invocation**  | Ek hi class ka method `this.method()` se call karoge toh proxy bypass hoga, retry nahi chalega    |
| **Public methods**   | Sirf public methods pe kaam karta hai                                                             |
| **Bean hona zaruri** | Class Spring bean (`@Service`, `@Component`) honi chahiye. `new` se banaya object proxy nahi hota |

### Retry aur baaki cheezein

| Cheez                         | Dhyan rakhne ki baat                                                                                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`@Transactional` ke saath** | Agar retry aur transaction dono hain, toh order ka dhyan rakho. Retry transaction ke **bahar** hona chahiye, taaki har attempt ka naya transaction bane |
| **Feign ka `Retryer`**        | Feign ka apna alag retry system hai. Dono saath laga diye toh retries **multiply** ho jaate hain (3 x 3 = 9 calls). Ek hi jagah rakho                   |
| **Circuit Breaker**           | Retry akela lambe downtime me kaam nahi aata. Retry + Circuit Breaker saath me use hote hain (aage ke lecture me)                                       |
| **Timeout**                   | Retry se pehle timeout zaruri hai, warna har attempt atakta rahega                                                                                      |

### Retry ki limitation

Retry sirf **temporary** failure me madad karta hai. Agar service **lambe time** tak down hai, toh retry se bas load badhta hai aur user ko zyada der wait karna padta hai. Iske liye **Circuit Breaker** chahiye, jo agle lectures me aayega.

---

## Quick Revision (ek line me)

| Topic                  | Ek line me                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Retry                  | Fail hone par kuch der baad dobara try karna, **temporary** failure ke liye          |
| Transient vs permanent | Temporary me retry kaam karta hai, permanent me nahi                                 |
| Backoff                | Retry ke beech wait: fixed, exponential, ya exponential + jitter                     |
| Jitter                 | Random wait, taaki sab clients ek saath retry na karein                              |
| Retry storm            | Sab clients retry karke bimaar service pe load badha dete hain                       |
| Retry kab nahi         | 4xx errors, business errors, non-idempotent POST (bina protection ke)                |
| Spring Retry           | `spring-retry` + AOP dependency                                                      |
| `@EnableRetry`         | Retry on karta hai (iske bina `@Retryable` kaam nahi karta)                          |
| `@Retryable`           | Method pe lagta hai: `retryFor`, `maxAttempts`, `backoff`                            |
| `maxAttempts`          | Kul attempts (pehli call milake), default 3                                          |
| `@Backoff`             | `delay`, `multiplier`, `maxDelay`, `random`                                          |
| `@Recover`             | Saari attempts fail hone ke baad chalta hai. Return type same, pehla param exception |
| `RetryTemplate`        | Code se retry control karne ka tareeka (annotation ke bina)                          |
| Internal working       | AOP proxy → RetryTemplate loop → RetryPolicy + BackOffPolicy → RecoveryCallback      |
| Limitations            | Self-invocation, public methods, Spring bean hona zaruri                             |
| Feign Retryer ke saath | Dono lagaye toh retries multiply, ek hi jagah rakho                                  |

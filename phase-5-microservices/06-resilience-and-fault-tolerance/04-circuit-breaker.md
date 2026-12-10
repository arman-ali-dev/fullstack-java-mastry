# Circuit Breaker In Spring Boot Microservices Using Resilience4j: Notes

**Topics covered:**

1. The Problem
2. What Is Circuit Breaker?
3. Why Do We Need Circuit Breaker?
4. Circuit Breaker States
5. Implementation & Configuration
6. Demo

---

## 1. The Problem

Order Service, Inventory Service ko call karti hai. Ab **Inventory Service down hai ya bahut slow hai.**

```
Order Service ──► Inventory Service  ❌ (down / slow)
```

### Bina kisi protection ke kya hota hai

Har naya request Inventory Service ko call karta hai, aur har baar wahi hota hai:

```
Request 1  → Inventory ko call → jawab nahi → timeout ke baad fail (3 sec wait)
Request 2  → Inventory ko call → jawab nahi → timeout ke baad fail (3 sec wait)
Request 3  → Inventory ko call → jawab nahi → timeout ke baad fail (3 sec wait)
... hazaron requests ...
```

| Problem                                | Explanation                                                                                                     |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Har request atkti hai**              | Ye pehle se pata hai ki service down hai, phir bhi har request wahi call karke wait karti hai                   |
| **Threads fas jaate hain**             | Har atki request ek thread rokti hai. Threads khatam hone par Order Service khud naye requests nahi le paati    |
| **Response slow**                      | User ko har baar timeout tak wait karna padta hai                                                               |
| **Cascading failure**                  | Order Service bhi gir jaati hai, phir usse call karne wali services bhi (jo hum ne resilience lecture me dekha) |
| **Bimaar service theek nahi ho paati** | Retry aur lagatar requests se Inventory Service pe aur load padta hai, aur wo recover hi nahi kar pati          |

### Retry se ye problem solve kyu nahi hoti

Retry **temporary** failure ke liye hai. Agar service **kuch der tak lagatar down** hai, toh retry se:

- Har request 3 baar call karti hai (load 3 guna)
- User ko aur zyada wait karna padta hai
- Bimaar service pe aur bojh

**Zarurat:** Ek aisa system jo **pehchaan le ki service bimaar hai**, aur kuch der ke liye **uska call hi band kar de** (turant fail ya fallback de de), taaki:

1. Hum bekar wait na karein
2. Bimaar service ko theek hone ka time mile

**Ye kaam Circuit Breaker karta hai.**

---

## 2. What Is Circuit Breaker?

**Circuit Breaker** ek pattern hai jo **doosri service ke calls ko monitor** karta hai. Agar failures bahut zyada ho jaayein, toh wo **circuit ko "open" kar deta hai**, matlab kuch der ke liye **us service ko call hi nahi bhejta**, seedha error ya fallback deta hai.

### Real life example

**Ghar ka MCB / fuse:** Agar bijli me bahut zyada load aa jaaye ya short circuit ho, toh MCB **khud trip (band) ho jaata hai**, taaki wiring jalne se bach jaaye. Problem theek karke tum use wapas on karte ho.

Waise hi Circuit Breaker, failure zyada hone par **calls band** kar deta hai, taaki system bache.

### Definition

> A Circuit Breaker monitors calls to a remote service. If the failure rate crosses a threshold, it stops further calls for some time (fails fast), and later checks whether the service has recovered.

### Circuit Breaker ke bina vs saath me

```
Bina Circuit Breaker:
  Request → call Inventory → wait... → fail
  Request → call Inventory → wait... → fail     (har baar slow fail)
  Request → call Inventory → wait... → fail

Circuit Breaker ke saath:
  Request → call → fail
  Request → call → fail
  Request → call → fail      (failures zyada hui, CIRCUIT OPEN ho gaya)
  Request → TURANT fail / fallback   (Inventory ko call hi nahi gayi)
  Request → TURANT fail / fallback
  ... kuch der baad ...
  Request → thodi calls bhejke check: service theek hui?
```

### Circuit Breaker ke kaam

| Kaam              | Matlab                                                               |
| ----------------- | -------------------------------------------------------------------- |
| **Monitor**       | Calls ka success aur failure track karna                             |
| **Trip (open)**   | Failure rate zyada hone par calls band                               |
| **Fail fast**     | Open hone par turant error/fallback, wait nahi                       |
| **Recover check** | Kuch der baad thodi calls bhejke dekhna ki service theek hui ya nahi |
| **Close**         | Service theek ho gayi toh normal calls shuru                         |

---

## 3. Why Do We Need Circuit Breaker?

| Karan                                    | Explanation                                                                    |
| ---------------------------------------- | ------------------------------------------------------------------------------ |
| **Cascading failure rokna**              | Ek service ki failure aage nahi phailti                                        |
| **Fail fast**                            | Bekar wait nahi, user ko turant jawab (error ya fallback)                      |
| **Resources bachana**                    | Threads aur connections atakte nahi                                            |
| **Bimaar service ko recover karne dena** | Us par load kam hota hai, toh wo theek ho sakti hai                            |
| **Better user experience**               | Lambe timeouts ki jagah turant fallback (jaise cached ya default data)         |
| **Apne aap recover**                     | Service theek hote hi circuit khud wapas normal ho jaata hai, manual kuch nahi |
| **System ki stability**                  | Ek hissa fail ho toh baaki system chalta rahe                                  |

### Retry vs Circuit Breaker

|                         | Retry                                                                                              | Circuit Breaker           |
| ----------------------- | -------------------------------------------------------------------------------------------------- | ------------------------- |
| Kab kaam aata hai       | **Temporary** glitch (ek do second ka)                                                             | **Lambe time** ki failure |
| Kya karta hai           | Dobara try karta hai                                                                               | Calls band kar deta hai   |
| Failure lambi chale toh | Load badhata hai (retry storm)                                                                     | Load kam karta hai        |
| Saath me use            | Haan, dono saath me use hote hain: Retry choti glitch sambhalta hai, Circuit Breaker lambi failure |

---

## 4. Circuit Breaker States

Circuit Breaker ki **teen main states** hoti hain.

```
              failure rate threshold cross
   ┌─────────────────────────────────────────┐
   │                                         ▼
┌──┴─────┐                              ┌────────┐
│ CLOSED │                              │  OPEN  │
└──▲─────┘                              └───┬────┘
   │                                        │
   │ test calls me                          │ wait duration
   │ failure kam                            │ khatam hui
   │                                        ▼
   │                                  ┌────────────┐
   └──────────────────────────────────┤ HALF-OPEN  │
                                      └─────┬──────┘
                                            │ test calls me failure zyada
                                            └──────► wapas OPEN
```

### 1. CLOSED (normal state)

| Point           | Detail                                                                       |
| --------------- | ---------------------------------------------------------------------------- |
| Matlab          | Circuit **band** hai (bijli ki tarah, current beh raha hai), sab kuch normal |
| Calls           | **Saari calls jaati hain**                                                   |
| Kya hota hai    | Circuit Breaker har call ka result (success/fail) **ginta rehta hai**        |
| Kab badalta hai | Failure rate **threshold se zyada** ho gayi toh **OPEN**                     |

Ye naam shuru me ulta lagta hai: electrical circuit **closed** = bijli chal rahi hai = sab normal.

### 2. OPEN (calls band)

| Point           | Detail                                                   |
| --------------- | -------------------------------------------------------- |
| Matlab          | Circuit **trip** ho gaya, current band                   |
| Calls           | **Koi call doosri service ko nahi jaati.** Turant reject |
| Kya milta hai   | `CallNotPermittedException` (ya fallback ka response)    |
| Kitni der       | Ek tay **wait duration** tak (jaise 10 second)           |
| Kab badalta hai | Wait duration khatam hone par **HALF-OPEN**              |

Is state me **bekar wait nahi** hota, jawab turant milta hai, aur bimaar service ko aaram milta hai.

### 3. HALF-OPEN (test state)

| Point                          | Detail                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| Matlab                         | "Dekhte hain service theek hui ya nahi"                      |
| Calls                          | Sirf **kuch limited calls (test calls)** jaane di jaati hain |
| Kya hota hai                   | In test calls ke result dekhe jaate hain                     |
| Agar test calls **successful** | Circuit **CLOSED** (sab normal)                              |
| Agar test calls **fail**       | Circuit wapas **OPEN** (phir wait)                           |

### Teeno states ek table me

| State         | Calls jaati hain?        | Kya hota hai                     | Agla step                         |
| ------------- | ------------------------ | -------------------------------- | --------------------------------- |
| **CLOSED**    | Haan, saari              | Results gine jaate hain          | Failure rate zyada → OPEN         |
| **OPEN**      | **Nahi** (turant reject) | Fail fast / fallback             | Wait duration ke baad → HALF-OPEN |
| **HALF-OPEN** | Sirf kuch test calls     | Service theek hai ya nahi, check | Success → CLOSED, Fail → OPEN     |

### Ek example se samjho

```
Config: window = 10 calls, failure threshold = 50%, open wait = 10 sec

CLOSED:    10 calls me se 6 fail  (60% > 50%)  →  OPEN
OPEN:      Agle 10 sec tak saari calls turant reject
           10 sec khatam            →  HALF-OPEN
HALF-OPEN: 3 test calls bheji
             - 3 me se 3 success    →  CLOSED   (service theek)
             - ya zyada fail        →  OPEN     (abhi bhi bimaar, phir wait)
```

### Do aur special states (naam ke liye)

| State         | Matlab                                                                  |
| ------------- | ----------------------------------------------------------------------- |
| `DISABLED`    | Circuit Breaker band hai, kuch track nahi karta, saari calls jaati hain |
| `FORCED_OPEN` | Manually hamesha OPEN rakha gaya (testing/maintenance ke liye)          |

### Circuit Breaker kaise decide karta hai ki service bimaar hai

Wo **sliding window** me calls ka record rakhta hai:

| Sliding window type | Matlab                                                 |
| ------------------- | ------------------------------------------------------ |
| **COUNT_BASED**     | **Aakhri N calls** ko dekhta hai (jaise last 10 calls) |
| **TIME_BASED**      | **Aakhri N seconds** ki calls dekhta hai               |

Is window me se **failure rate (%)** nikalta hai. Agar wo threshold se zyada hai, toh OPEN.

**Slow calls bhi count hote hain:** Agar call fail nahi hui par bahut **slow** thi (tay time se zyada), toh use **slow call** maante hain, aur slow call rate zyada ho toh bhi circuit OPEN ho sakta hai.

---

## 5. Implementation & Configuration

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

| Dependency                  | Kyu                                                  |
| --------------------------- | ---------------------------------------------------- |
| `resilience4j-spring-boot3` | Resilience4j ka Spring Boot integration              |
| AOP starter                 | `@CircuitBreaker` annotation AOP proxy pe chalta hai |
| Actuator                    | Circuit Breaker ki state dekhne ke liye              |

_(Version ke hisaab se artifact ka naam alag ho sakta hai. Rate Limiter wale lecture me jo use kiya, wahi yahan bhi.)_

### Step 2: Method pe `@CircuitBreaker`

```java
@Service
public class InventoryService {

    private final RestClient restClient;

    public InventoryService(RestClient restClient) {
        this.restClient = restClient;
    }

    @CircuitBreaker(name = "inventoryService", fallbackMethod = "getProductFallback")
    public ProductDTO getProduct(Long id) {
        return restClient.get()
                .uri("/inventory/{id}", id)
                .retrieve()
                .body(ProductDTO.class);
    }

    public ProductDTO getProductFallback(Long id, Throwable ex) {
        System.out.println("Fallback: " + ex.getClass().getSimpleName());
        return new ProductDTO(id, "Inventory unavailable", 0);
    }
}
```

| Part                        | Matlab                                             |
| --------------------------- | -------------------------------------------------- |
| `@CircuitBreaker`           | Is method pe circuit breaker lagao                 |
| `name = "inventoryService"` | Config me jo instance ka naam diya hai, wahi       |
| `fallbackMethod`            | Failure ya circuit open hone par jo method chalegi |

### Fallback method ke rules

| Rule                                          | Explanation                                                                                                      |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Return type same**                          | Jo original method return karta hai                                                                              |
| **Parameters same**                           | Original ke arguments, aur last me exception (`Throwable` ya specific type)                                      |
| **Same class me**                             | Original method ke saath                                                                                         |
| **Exception type ke hisaab se alag fallback** | Alag-alag exception ke liye alag fallback methods bana sakte ho (jaise `CallNotPermittedException` ke liye alag) |

Fallback tab bhi chalta hai jab method khud fail ho (exception aaye), aur tab bhi jab circuit **OPEN** ho (call hi nahi gayi).

### Step 3: Configuration (`application.yml`)

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
        register-health-indicator: true
```

### Har property ka matlab

| Property                                              | Matlab                                                              | Default          |
| ----------------------------------------------------- | ------------------------------------------------------------------- | ---------------- |
| `sliding-window-type`                                 | `COUNT_BASED` (last N calls) ya `TIME_BASED` (last N seconds)       | COUNT_BASED      |
| `sliding-window-size`                                 | Window kitni badi (calls ya seconds me)                             | 100              |
| `minimum-number-of-calls`                             | Itni calls hone ke **baad hi** failure rate calculate hogi          | 100              |
| `failure-rate-threshold`                              | Failure % isse zyada hua toh **OPEN**                               | 50 (%)           |
| `wait-duration-in-open-state`                         | OPEN me kitni der rukna hai, phir HALF-OPEN                         | 60 sec           |
| `permitted-number-of-calls-in-half-open-state`        | HALF-OPEN me kitni test calls jaane dena                            | 10               |
| `slow-call-duration-threshold`                        | Itne time se zyada lagne wali call "slow" maani jaayegi             | 60 sec           |
| `slow-call-rate-threshold`                            | Slow calls % isse zyada hua toh bhi **OPEN**                        | 100 (%)          |
| `automatic-transition-from-open-to-half-open-enabled` | Wait ke baad apne aap HALF-OPEN (nahi toh agli call aane par)       | false            |
| `record-exceptions`                                   | Kaun se exceptions ko **failure** ginna hai                         | Saare exceptions |
| `ignore-exceptions`                                   | Kaun se exceptions ko **ignore** karna hai (na success, na failure) | Koi nahi         |
| `register-health-indicator`                           | Actuator health me circuit breaker dikhao                           | false            |

### Dhyan dene wali baatein (config)

**1. `minimum-number-of-calls` kyu zaruri hai**

Agar sirf 1 call hui aur wo fail hui, toh failure rate 100% ho jaayega, par ye bharosemand nahi. Isliye jab tak minimum calls nahi hoti, circuit OPEN nahi hota.

```
sliding-window-size: 10
minimum-number-of-calls: 5
→ Kam se kam 5 calls hone ke baad hi failure rate dekha jaayega
```

**2. Defaults bahut bade hain**

Default me window 100 aur minimum calls 100 hain, matlab circuit tab trip hoga jab 100 calls ho jaayein. Testing ke liye chhote values (5-10) rakhte hain.

**3. Business exceptions ko failure mat ginna**

Agar Inventory Service `404 Product Not Found` de, toh wo service ki failure nahi, normal business result hai. Usse circuit nahi tootna chahiye.

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        record-exceptions:
          - java.io.IOException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - com.coderarmy.exception.ProductNotFoundException
```

|                     | Matlab                                                |
| ------------------- | ----------------------------------------------------- |
| `record-exceptions` | Sirf ye exceptions **failure** ginengi (network, 5xx) |
| `ignore-exceptions` | Ye exceptions circuit ke hisab me **aayengi hi nahi** |

**4. Failure rate ka formula**

```
Failure rate = (failed calls / total calls in window) x 100

Example: window me 10 calls, 6 fail  →  60%  →  threshold 50% cross  →  OPEN
```

### Config instances ke liye alag aur default

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
    instances:
      inventoryService:
        base-config: default
      paymentService:
        base-config: default
        failure-rate-threshold: 30
```

`configs.default` me common values rakho, aur `base-config` se reuse karo.

### Actuator se state dekhna

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, circuitbreakers, circuitbreakerevents
  health:
    circuitbreakers:
      enabled: true
```

| Endpoint                         | Kya dikhata hai                               |
| -------------------------------- | --------------------------------------------- |
| `/actuator/circuitbreakers`      | Saare circuit breakers aur unki current state |
| `/actuator/circuitbreakerevents` | Events (success, error, state change)         |
| `/actuator/health`               | Health me circuit breaker ki state            |

### Retry aur Circuit Breaker saath me

Dono ek hi method pe lag sakte hain:

```java
@Retry(name = "inventoryService")
@CircuitBreaker(name = "inventoryService", fallbackMethod = "fallback")
public ProductDTO getProduct(Long id) { ... }
```

Resilience4j me default order me **Retry bahar** hota hai aur **Circuit Breaker uske andar**. Matlab har retry attempt Circuit Breaker se guzarti hai, aur har attempt ka result circuit me **ginta** hai.

| Dhyan                                        | Explanation                                                                               |
| -------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Retry ke attempts circuit me count hote hain | 3 attempts fail hui toh 3 failures gine jaate hain                                        |
| Circuit OPEN ho toh                          | `CallNotPermittedException` aata hai. Isko retry mat karao (`ignore-exceptions` me daalo) |

### Common errors / galtiyan

| Problem                               | Wajah / Fix                                                                                               |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Circuit kabhi OPEN nahi hota          | `minimum-number-of-calls` ya `sliding-window-size` bahut bade (default 100). Testing ke liye chhote rakho |
| Circuit Breaker kaam hi nahi kar raha | AOP dependency missing, ya method ko usi class ke andar se call kiya (self-invocation)                    |
| Config apply nahi hui                 | `@CircuitBreaker(name=...)` ka naam config ke instance se match nahi karta                                |
| Fallback nahi chala                   | Return type ya parameters match nahi (last param exception hona chahiye)                                  |
| 404 jaise errors se circuit khul gaya | `ignore-exceptions` set nahi kiya, business exceptions bhi failure ginay gaye                             |
| Actuator me nahi dikh raha            | `register-health-indicator` aur actuator exposure config check karo                                       |

---

## 6. Demo

### Setup

```
Order Service (8081)  ──►  Inventory Service (8082)
 (Circuit Breaker yahan)     (fail simulate karegi)
```

### Step 1: Inventory Service me failure ka switch banana

Circuit Breaker dekhne ke liye humein Inventory Service ko **jab chahein fail** karwana hai.

```java
@RestController
@RequestMapping("/inventory")
public class InventoryController {

    private boolean shouldFail = false;

    @GetMapping("/{id}")
    public ProductDTO getProduct(@PathVariable Long id) {
        if (shouldFail) {
            throw new RuntimeException("Inventory is down");
        }
        return new ProductDTO(id, "Laptop", 10);
    }

    // failure ko on/off karne ke liye
    @PostMapping("/fail/{value}")
    public String setFail(@PathVariable boolean value) {
        this.shouldFail = value;
        return "shouldFail = " + value;
    }
}
```

### Step 2: Order Service me Circuit Breaker lagana

Section 5 ka code use karo, aur config me demo ke liye chhote values:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 5
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 2
        register-health-indicator: true
```

### Step 3: Controller

```java
@GetMapping("/check/{id}")
public ProductDTO check(@PathVariable Long id) {
    return inventoryService.getProduct(id);
}
```

### Step 4: Demo ke steps

**Phase A: CLOSED (sab normal)**

```
GET /orders/check/1   →  { "name": "Laptop", ... }   (real response)
GET /orders/check/1   →  { "name": "Laptop", ... }
```

`/actuator/circuitbreakers` me state: **CLOSED**.

**Phase B: Inventory ko fail karwao**

```
POST localhost:8082/inventory/fail/true
```

Ab Order Service se baar baar hit karo (kam se kam 5 baar):

```
GET /orders/check/1   →  fallback ("Inventory unavailable")   [Inventory ko call gayi, fail hui]
GET /orders/check/1   →  fallback
GET /orders/check/1   →  fallback
GET /orders/check/1   →  fallback
GET /orders/check/1   →  fallback   [5 calls, 100% failure > 50%]  → circuit OPEN
```

**Phase C: OPEN state**

```
GET /orders/check/1   →  fallback TURANT   (Inventory ko call hi nahi gayi)
GET /orders/check/1   →  fallback TURANT
```

Console me ab `CallNotPermittedException` dikhega fallback me. Inventory Service ke logs me **koi request nahi aayegi**, kyunki circuit ne rok di. Actuator me state: **OPEN**.

**Phase D: Inventory ko theek karo**

```
POST localhost:8082/inventory/fail/false
```

Par abhi bhi OPEN hai, jab tak 10 second ka wait duration khatam nahi hota. Is beech ki calls turant fallback hi dengi.

**Phase E: HALF-OPEN aur CLOSED**

10 second baad agli request pe state **HALF-OPEN** ho jaati hai:

```
GET /orders/check/1   →  real response (Inventory ko test call gayi, success)
GET /orders/check/1   →  real response (2 test calls successful)
```

2 test calls (`permitted-number-of-calls-in-half-open-state: 2`) successful hui, toh circuit wapas **CLOSED**.

### Poora timeline

```
Time →
CLOSED ─────────► (5 calls, zyada failures) ─────► OPEN ──(10 sec)──► HALF-OPEN ──(test calls success)──► CLOSED
 calls jaati hain                                  calls band           kuch test calls                    normal
```

### Demo me kya observe karna hai

| Cheez              | Kya dekhna hai                                                    |
| ------------------ | ----------------------------------------------------------------- |
| **State change**   | `/actuator/circuitbreakers` pe CLOSED → OPEN → HALF_OPEN → CLOSED |
| **Response time**  | OPEN me response **turant** aata hai (timeout ka wait nahi)       |
| **Inventory logs** | OPEN me Inventory Service ko koi request nahi aati                |
| **Exception**      | OPEN me `CallNotPermittedException`                               |
| **Recovery**       | Service theek hone par circuit apne aap wapas CLOSED hota hai     |

### Dono failure types ko try karo (optional)

| Test             | Kaise                                                                                | Kya dekhna hai                                         |
| ---------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| **Fail karwana** | `fail/true`                                                                          | Failure rate se circuit OPEN                           |
| **Slow karwana** | Inventory me `Thread.sleep(5000)` daalo aur `slow-call-duration-threshold: 2s` rakho | Slow call rate se bhi circuit OPEN                     |
| **Failure kam**  | Kuch calls fail, kuch success (jaise 2 me se 1)                                      | Threshold (50%) se kam ho toh circuit CLOSED rehta hai |

---

## Quick Revision (ek line me)

| Topic                                          | Ek line me                                                                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Problem                                        | Doosri service down hai phir bhi har request usse call karke atakti hai, threads fas jaate hain, cascading failure |
| Circuit Breaker                                | Failure zyada hone par calls band kar deta hai (MCB / fuse jaisa)                                                  |
| Retry se fark                                  | Retry temporary glitch ke liye, Circuit Breaker lambi failure ke liye                                              |
| Kyu chahiye                                    | Cascading failure rokna, fail fast, resources bachana, bimaar service ko recover karne dena                        |
| CLOSED                                         | Normal, saari calls jaati hain, results gine jaate hain                                                            |
| OPEN                                           | Calls band, turant reject / fallback, wait duration tak                                                            |
| HALF-OPEN                                      | Kuch test calls, success toh CLOSED, fail toh wapas OPEN                                                           |
| Sliding window                                 | COUNT_BASED (last N calls) ya TIME_BASED (last N seconds)                                                          |
| `failure-rate-threshold`                       | Failure % isse zyada hua toh OPEN (default 50)                                                                     |
| `minimum-number-of-calls`                      | Itni calls ke baad hi failure rate dekhi jaayegi                                                                   |
| `wait-duration-in-open-state`                  | OPEN me kitni der, phir HALF-OPEN                                                                                  |
| `permitted-number-of-calls-in-half-open-state` | HALF-OPEN me kitni test calls                                                                                      |
| Slow calls                                     | `slow-call-duration-threshold` aur `slow-call-rate-threshold`                                                      |
| `record-exceptions` / `ignore-exceptions`      | Kaun se exceptions failure ginne, kaun se ignore                                                                   |
| `@CircuitBreaker`                              | Method pe, `name` aur `fallbackMethod` ke saath                                                                    |
| OPEN me exception                              | `CallNotPermittedException`                                                                                        |
| Fallback                                       | Same return type aur parameters + last me exception                                                                |
| Actuator                                       | `/actuator/circuitbreakers` se state dekho                                                                         |
| Retry ke saath                                 | Retry bahar, Circuit Breaker andar. Har attempt circuit me count                                                   |
| Limitation                                     | AOP proxy: public method, self-invocation bypass                                                                   |

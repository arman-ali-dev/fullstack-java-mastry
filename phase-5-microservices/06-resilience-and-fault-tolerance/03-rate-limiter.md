# Rate Limiter In Spring Boot Using Resilience4j: Notes

**Topics covered:**

1. The Problem With Too Many Requests
2. What Is Rate Limiting?
3. Why Do We Need Rate Limiting?
4. Where Does Rate Limiter Sit In Microservices?
5. Implement Rate Limiter
6. Rate Limiter Configurations
7. Fallbacks & Error Handling

---

## 1. The Problem With Too Many Requests

Ek service **limited capacity** rakhti hai: limited CPU, memory, threads aur database connections. Agar ek saath **bahut zyada requests** aa jaayein, toh problem hoti hai.

### Zyada requests kaha se aati hain

| Source                       | Example                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------- |
| **Ek hi user/client**        | Koi script ya bug ki wajah se loop me API hit kar raha hai                      |
| **Bot ya attacker**          | Login API pe lakhon password try karna (brute force), ya DoS attack             |
| **Achanak traffic spike**    | Sale, viral post, festival                                                      |
| **Doosri service ki galti**  | Retry storm: Order Service retry karke Inventory Service pe load badha deti hai |
| **Third-party API ki limit** | Kisi external API ne bola "1 minute me sirf 60 calls"                           |

### Kya hota hai agar kuch na kiya jaaye

```
Bahut zyada requests
      ↓
Service ke threads, memory, DB connections khatam
      ↓
Response slow ho jaata hai
      ↓
Sab users ko slow ya error (sirf us ek abusive client ko nahi)
      ↓
Cascading failure (jo humne Resilience wale lecture me padha)
```

**Ek client ki zyadati se baaki sab users ka nuksaan** hota hai. Ye problem rate limiting solve karti hai.

---

## 2. What Is Rate Limiting?

**Rate limiting** ka matlab hai: ek **fixed time me kitni requests allow karni hain, uski limit lagana.** Limit cross hui toh extra requests **reject** (ya wait) kar di jaati hain.

### Real life example

**Cinema ka gate:** Ek time pe sirf utne log andar jaa sakte hain jitni seats hain. Baaki ko bahar rukna padta hai ya mana kar diya jaata hai.

Ya **ATM:** Ek din me sirf ₹X nikal sakte ho.

### Definition

> Rate limiting controls how many requests a client or service can make in a given time period. Requests above the limit are rejected or delayed.

### Example

```
Limit: 5 requests per 10 seconds

Request 1  ✅
Request 2  ✅
Request 3  ✅
Request 4  ✅
Request 5  ✅
Request 6  ❌ (limit cross, reject: 429 Too Many Requests)
Request 7  ❌
... 10 sec ke baad counter reset ...
Request 8  ✅ (naya period)
```

### Limit cross hone par kya hota hai

| Tareeka          | Matlab                                                         |
| ---------------- | -------------------------------------------------------------- |
| **Reject**       | Turant error do. HTTP **429 Too Many Requests**                |
| **Wait (queue)** | Kuch der wait karo, permission mile toh chalo, nahi toh reject |
| **Fallback**     | Default ya cached response do                                  |

### Rate limiting ke algorithms (naam yaad rakho)

| Algorithm          | Idea                                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **Fixed window**   | Fixed time window (jaise har 10 sec) me counter, window khatam hote hi reset                                      |
| **Sliding window** | Window time ke saath aage khisakti hai, zyada smooth                                                              |
| **Token bucket**   | Bucket me tokens hote hain, har request ek token leti hai, tokens dheere dheere bharte hain. Burst allow hota hai |
| **Leaky bucket**   | Requests bucket me aati hain aur ek fixed speed se bahar nikalti hain                                             |

Resilience4j ka RateLimiter **time ko cycles (periods) me baant ke**, har cycle me fixed permissions deta hai. Har period ke start me permissions wapas refresh ho jaati hain.

### Rate limiting vs kuch milte-julte concepts

| Concept                   | Kya karta hai                                                   |
| ------------------------- | --------------------------------------------------------------- |
| **Rate Limiter**          | Ek time period me **kitni requests**                            |
| **Bulkhead**              | Ek saath **kitni concurrent requests** (alag lecture me aayega) |
| **Circuit Breaker**       | Failure zyada ho toh calls **band** kar dena                    |
| **Timeout / TimeLimiter** | Ek call kitni der tak wait kare                                 |

---

## 3. Why Do We Need Rate Limiting?

| Karan                               | Explanation                                                                                         |
| ----------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Service ko overload se bachana**  | Zyada requests se service gir na jaaye                                                              |
| **Fair use**                        | Ek client saare resources na kha jaaye, sabko barabar mauka mile                                    |
| **Security (abuse rokna)**          | Brute-force login, scraping, DoS attacks ko rokna                                                   |
| **Cascading failure se bachna**     | Ek service pe load kam rakhne se poora system bacha rehta hai                                       |
| **Third-party limits follow karna** | Kisi external API ki "60 calls/min" limit cross na ho (warna block ho jaaoge ya extra paisa lagega) |
| **Cost control**                    | Cloud me zyada requests = zyada bill                                                                |
| **Predictable performance**         | Load ek limit ke andar rehta hai, toh response time stable                                          |
| **Paid plans**                      | Free users ko kam limit, paid ko zyada (jaise API plans)                                            |

### Example: login API

```
Bina rate limit:  attacker 1 second me 1000 passwords try kar sakta hai
Rate limit ke saath (5 per minute): brute force lagbhag impractical
```

---

## 4. Where Does Rate Limiter Sit In Microservices?

Rate limiter alag-alag jagah lag sakta hai. Har jagah ka apna fayda hai.

### Option 1: API Gateway pe (sabse common)

```
Client ──► [API Gateway + Rate Limiter] ──► Services
```

|           |                                                                                               |
| --------- | --------------------------------------------------------------------------------------------- |
| **Kyu**   | Saari requests yahin se guzarti hain, toh ek jagah se saare clients ko control kar sakte hain |
| **Fayda** | Bekaar requests services tak pahunchti hi nahi. Per-user ya per-IP limit lagana aasan         |
| **Kaise** | Spring Cloud Gateway ka built-in RequestRateLimiter (aam taur pe Redis ke saath)              |

### Option 2: Har service ke andar (server side)

```
Client ──► Gateway ──► [Order Service + Rate Limiter]
```

|           |                                                                                   |
| --------- | --------------------------------------------------------------------------------- |
| **Kyu**   | Har service apni limit khud decide kare (kisi ko zyada capacity hai, kisi ko kam) |
| **Fayda** | Gateway bypass ho jaaye (service direct call ho) tab bhi protection               |
| **Kaise** | Resilience4j `@RateLimiter`                                                       |

### Option 3: Calling service me (client side)

```
[Order Service + Rate Limiter] ──► Third-party / Inventory Service
```

|           |                                                                                    |
| --------- | ---------------------------------------------------------------------------------- |
| **Kyu**   | Hum doosri service ya external API ko **zyada calls bhejne se khud ko rokte hain** |
| **Fayda** | Third-party ki limit cross nahi hoti, doosri service pe load kam                   |
| **Kaise** | Resilience4j `@RateLimiter` us method pe jahan doosri service ko call hoti hai     |

### Teeno ek nazar me

| Jagah                | Kisko rokta hai                    | Tool (aam)                              |
| -------------------- | ---------------------------------- | --------------------------------------- |
| **API Gateway**      | Bahar ke clients ko                | Spring Cloud Gateway RequestRateLimiter |
| **Service ke andar** | Aane wali requests ko              | Resilience4j `@RateLimiter`             |
| **Calling side**     | Hamari apni bahar jaane wali calls | Resilience4j `@RateLimiter`             |

### Ek bahut important baat: Resilience4j ka rate limiter local hai

Resilience4j ka RateLimiter **ek instance ke andar (in-memory)** chalta hai.

```
Limit = 10 requests per second

Inventory Service ki 3 copies chal rahi hain:
   Copy A: 10/sec
   Copy B: 10/sec
   Copy C: 10/sec
   → Kul milake 30/sec chal sakti hain, 10 nahi
```

| Cheez                      | Matlab                                                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Limit **per instance** hai | Har copy ki apni ginti hai, copies me shared nahi                                                                              |
| **Global limit** chahiye   | Gateway pe Redis-based rate limiter use karo (jo sab instances ke liye ek counter rakhta hai)                                  |
| **Per-user limit**         | Resilience4j ka named instance ek method ke liye hota hai, user ke hisaab se alag nahi. Per-user/IP ke liye Gateway better hai |

Isliye Resilience4j rate limiter zyada tar **ek service ko apne aap ko overload se bachane** ya **bahar ki API calls control karne** ke liye use hota hai.

---

## 5. Implement Rate Limiter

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

| Dependency                  | Kyu                                                                   |
| --------------------------- | --------------------------------------------------------------------- |
| `resilience4j-spring-boot3` | Resilience4j ka Spring Boot integration (annotations aur auto-config) |
| AOP starter                 | `@RateLimiter` annotation AOP proxy pe chalta hai                     |
| Actuator                    | (Optional) Rate limiter ki state dekhne ke liye                       |

_(Spring Boot ke version ke hisaab se Resilience4j ka artifact alag ho sakta hai, jaise Boot 2 ke liye `resilience4j-spring-boot2`. Lecture ya docs me jo version hai wahi use karo.)_

### Step 2: `application.yml` me configuration

```yaml
resilience4j:
  ratelimiter:
    instances:
      inventoryService:
        limit-for-period: 5
        limit-refresh-period: 10s
        timeout-duration: 0
```

Is config ka matlab: **`inventoryService` naam ka rate limiter, 10 second me maximum 5 requests allow karega, aur limit cross hone par wait nahi karega (turant reject).** Ye configurations ki detail section 6 me hai.

### Step 3: Method pe `@RateLimiter` lagana

```java
@Service
public class InventoryService {

    private final RestClient restClient;

    public InventoryService(RestClient restClient) {
        this.restClient = restClient;
    }

    @RateLimiter(name = "inventoryService")
    public ProductDTO getProduct(Long id) {
        return restClient.get()
                .uri("/inventory/{id}", id)
                .retrieve()
                .body(ProductDTO.class);
    }
}
```

| Part                        | Matlab                                                        |
| --------------------------- | ------------------------------------------------------------- |
| `@RateLimiter`              | Is method pe rate limiting lagao                              |
| `name = "inventoryService"` | Config me jo naam diya hai, wahi. Isse config attach hoti hai |

### Step 4: Controller

```java
@GetMapping("/check/{id}")
public ProductDTO check(@PathVariable Long id) {
    return inventoryService.getProduct(id);
}
```

### Step 5: Test karo

Postman se `GET http://localhost:8081/orders/check/1` ko **jaldi jaldi 6-7 baar** hit karo.

```
Request 1  → 200 OK
Request 2  → 200 OK
Request 3  → 200 OK
Request 4  → 200 OK
Request 5  → 200 OK
Request 6  → ERROR (RequestNotPermitted)   ← limit cross
...
10 sec baad → phir 200 OK
```

Limit cross hone par Resilience4j **`RequestNotPermitted`** exception throw karta hai. Isko handle karna agle section me hai.

### Kaise kaam karta hai (andar se, chhota idea)

```
Method call
    ↓
@RateLimiter proxy (AOP)
    ↓
"Is period me permission bachi hai?"
    ├── Haan  → permission ghata ke method chalao
    └── Nahi  → timeout-duration tak wait karo
                   ├── Permission mili → method chalao
                   └── Nahi mili → RequestNotPermitted throw
```

Ye bhi AOP proxy pe chalta hai, toh wahi limitations hain: method **public** ho, aur **doosre bean se call** ho (self-invocation me proxy bypass hota hai).

---

## 6. Rate Limiter Configurations

### Teen main settings

```yaml
resilience4j:
  ratelimiter:
    instances:
      inventoryService:
        limit-for-period: 5
        limit-refresh-period: 10s
        timeout-duration: 0
```

| Property               | Matlab                                                                           | Default         |
| ---------------------- | -------------------------------------------------------------------------------- | --------------- |
| `limit-for-period`     | Ek period me **kitni calls** allow                                               | 50              |
| `limit-refresh-period` | Period kitna lamba hai. Is time ke baad permissions **wapas refresh**            | 500 nanoseconds |
| `timeout-duration`     | Permission na mile toh **kitna wait** karna hai, uske baad `RequestNotPermitted` | 5 seconds       |

### Har ek ko samjho

**`limit-for-period`**

Ek period me kitni calls ki permission hai.

```
limit-for-period: 5   →   har period me 5 calls
```

**`limit-refresh-period`**

Kitne time baad permissions wapas pooree ho jaati hain.

```
limit-refresh-period: 10s   →   har 10 second me 5 naye permissions
```

Dono milke **rate** banate hain:

```
limit-for-period: 5  +  limit-refresh-period: 10s   =   5 requests per 10 seconds
```

**`timeout-duration`**

Jab permissions khatam ho gayi, toh naya request kitna wait kare?

| Value        | Matlab                                                                                        |
| ------------ | --------------------------------------------------------------------------------------------- |
| `0`          | **Wait nahi.** Turant reject. API ke liye aksar yahi sahi (user ko jaldi 429 mile)            |
| `2s`         | 2 second tak wait karo. Is beech agla period shuru hua toh permission mil jaaye, warna reject |
| Default `5s` | 5 second tak wait                                                                             |

**Dhyan:** Agar timeout lamba hai, toh requests wait me atki rehti hain aur **threads ruke rehte hain**. High traffic me ye khud problem ban sakti hai, isliye API ke liye `0` ya bahut chhota rakhte hain.

### Rate kaise decide karte hain (examples)

| Requirement             | Config                                               |
| ----------------------- | ---------------------------------------------------- |
| 10 requests per second  | `limit-for-period: 10`, `limit-refresh-period: 1s`   |
| 100 requests per minute | `limit-for-period: 100`, `limit-refresh-period: 60s` |
| Login API, 5 per minute | `limit-for-period: 5`, `limit-refresh-period: 60s`   |

### Alag-alag methods ke liye alag limits

Har method/service ke liye alag instance bana sakte ho:

```yaml
resilience4j:
  ratelimiter:
    instances:
      inventoryService:
        limit-for-period: 5
        limit-refresh-period: 10s
        timeout-duration: 0
      paymentService:
        limit-for-period: 2
        limit-refresh-period: 10s
        timeout-duration: 0
```

```java
@RateLimiter(name = "inventoryService")
public ProductDTO getProduct(Long id) { ... }

@RateLimiter(name = "paymentService")
public PaymentDTO pay(PaymentRequest req) { ... }
```

### Default config sab ke liye

```yaml
resilience4j:
  ratelimiter:
    configs:
      default:
        limit-for-period: 10
        limit-refresh-period: 1s
        timeout-duration: 0
    instances:
      inventoryService:
        base-config: default
```

`configs.default` me common settings rakho, aur `base-config` se instances me reuse karo.

### Java code se config (alternative)

```java
RateLimiterConfig config = RateLimiterConfig.custom()
        .limitForPeriod(5)
        .limitRefreshPeriod(Duration.ofSeconds(10))
        .timeoutDuration(Duration.ZERO)
        .build();
```

Zyada tar projects me **YAML** use hota hai.

### Actuator se state dekhna (optional)

```yaml
management:
  endpoints:
    web:
      exposure:
        include: ratelimiters, health
```

Isse rate limiter ki current state (kitni permissions bachi hain) dekh sakte ho.

---

## 7. Fallbacks & Error Handling

Limit cross hone par Resilience4j `RequestNotPermitted` exception throw karta hai. Agar use handle nahi kiya, toh user ko **500 Internal Server Error** milega, jo galat hai. Hume **429 Too Many Requests** dena chahiye ya ek fallback response.

### Tareeka 1: Fallback method

`@RateLimiter` ke saath `fallbackMethod` de sakte hain:

```java
@RateLimiter(name = "inventoryService", fallbackMethod = "getProductFallback")
public ProductDTO getProduct(Long id) {
    return restClient.get()
            .uri("/inventory/{id}", id)
            .retrieve()
            .body(ProductDTO.class);
}

public ProductDTO getProductFallback(Long id, RequestNotPermitted ex) {
    System.out.println("Rate limit exceeded");
    return new ProductDTO(id, "Please try again later", 0);
}
```

### Fallback method ke rules

| Rule                         | Explanation                                     |
| ---------------------------- | ----------------------------------------------- |
| **Return type same**         | Jo original method return karta hai             |
| **Parameters same**          | Original ke arguments ke saath                  |
| **Last parameter exception** | `RequestNotPermitted` ya `Throwable` (optional) |
| **Same class me**            | Original method ke saath                        |

Fallback ka maksad: error ke bajaye **user ko ek saaf aur defaults wala jawab** dena.

### Tareeka 2: Global exception handler se 429 dena (zyada common)

Fallback me data dene ke bajaye, rate limit cross hone par **HTTP 429** return karna zyada sahi hota hai, kyunki client ko pata chalna chahiye ki use rok diya gaya hai. Iske liye humara pehle wala `@RestControllerAdvice` kaam aata hai:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(RequestNotPermitted.class)
    public ResponseEntity<ErrorResponse> handleRateLimit(RequestNotPermitted ex) {
        ErrorResponse error = new ErrorResponse(
                HttpStatus.TOO_MANY_REQUESTS.value(),
                "Too many requests. Please try again later.",
                LocalDateTime.now()
        );
        return ResponseEntity
                .status(HttpStatus.TOO_MANY_REQUESTS)
                .header("Retry-After", "10")
                .body(error);
    }
}
```

| Part                        | Matlab                                                |
| --------------------------- | ----------------------------------------------------- |
| `RequestNotPermitted.class` | Rate limit cross hone ki exception                    |
| `429 TOO_MANY_REQUESTS`     | Standard status code is situation ke liye             |
| `Retry-After` header        | Client ko bataya ki kitne second baad dobara try kare |

### Fallback vs global handler

|                            | Fallback method                                                            | Global exception handler                                       |
| -------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Kya deta hai               | Ek default/cached **response** (200)                                       | **429 error**                                                  |
| Kab use karo               | Bahar ki service call (calling side) pe, jahan default data chal sakta hai | Aane wali requests pe (server side), jahan client ko rokna hai |
| Client ko pata chalta hai? | Nahi (normal jawab dikhta hai)                                             | Haan (429, aur retry kab)                                      |

### Client ko kya batana chahiye

```
HTTP/1.1 429 Too Many Requests
Retry-After: 10
Content-Type: application/json

{
  "status": 429,
  "message": "Too many requests. Please try again later.",
  "timestamp": "..."
}
```

### Rate limiter aur baaki patterns ek saath

| Combination                  | Dhyan rakho                                                                                                                                                       |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Retry ke saath**           | `RequestNotPermitted` pe **retry mat karo**. Limit ki wajah se reject hua hai, retry se aur load badhega. Retry me `noRetryFor = RequestNotPermitted.class` rakho |
| **Circuit Breaker ke saath** | Rate limit reject ko failure ki tarah gina jaaye ya nahi, ye circuit breaker config me decide hota hai                                                            |
| **Aspect order**             | Resilience4j ke annotations ek fixed order me lagte hain (Retry sabse bahar, Bulkhead sabse andar), jisme RateLimiter beech me aata hai                           |

### Common errors

| Problem                            | Wajah / Fix                                                                              |
| ---------------------------------- | ---------------------------------------------------------------------------------------- |
| Rate limiter kaam nahi kar raha    | AOP dependency missing, ya method ko usi class ke andar se call kiya (self-invocation)   |
| Config apply nahi hui              | `@RateLimiter(name = ...)` ka naam config ke instance ke naam se match nahi karta        |
| Limit kabhi cross hi nahi hui      | `limit-for-period` bahut zyada, ya test slow tareeke se kiya. Jaldi jaldi requests bhejo |
| User ko 500 mila, 429 nahi         | `RequestNotPermitted` ke liye handler ya fallback nahi hai                               |
| Fallback chala hi nahi             | Return type ya parameters original se match nahi kar rahe                                |
| Kai instances pe limit zyada nikli | Resilience4j limit per instance hai. Global ke liye Gateway + Redis                      |

---

## Quick Revision (ek line me)

| Topic                   | Ek line me                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| Problem                 | Zyada requests se service overload hoti hai, aur ek client ki wajah se sab users ko nuksaan |
| Rate limiting           | Ek time me kitni requests allow, utna hi. Cross hone par reject (429)                       |
| Kyu chahiye             | Overload se bachav, fair use, security (brute force), third-party limits, cost              |
| Algorithms              | Fixed window, sliding window, token bucket, leaky bucket                                    |
| Kahan lagta hai         | API Gateway (bahar ke clients), service ke andar, calling side (bahar ki calls)             |
| Gateway vs Resilience4j | Gateway: global/per-user (Redis). Resilience4j: per instance, in-memory                     |
| Dependency              | `resilience4j-spring-boot3` + AOP starter                                                   |
| `@RateLimiter`          | Method pe lagta hai, `name` config ke instance se match                                     |
| `limit-for-period`      | Ek period me kitni calls                                                                    |
| `limit-refresh-period`  | Kitne time baad permissions wapas                                                           |
| `timeout-duration`      | Permission na mile toh kitna wait (`0` = turant reject)                                     |
| Exception               | `RequestNotPermitted`                                                                       |
| Fallback                | `fallbackMethod`, same return type aur parameters + exception                               |
| 429 dena                | `@RestControllerAdvice` me `RequestNotPermitted` handle, `Retry-After` header               |
| Retry ke saath          | `RequestNotPermitted` pe retry mat karo                                                     |
| Limitation              | AOP proxy: public method, self-invocation bypass                                            |

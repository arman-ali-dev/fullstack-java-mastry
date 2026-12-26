# Topic 5: Combining Resilience Patterns (Resilience4j)

**Versions:** Java 21, Spring Boot **4.2.x**, Resilience4j **2.4.0**, Maven, Windows
**Verify status:** Aspect order aur setup docs se check kiye hain (December 2026). Demo code run karke test nahi kiya hai.

---

## 5.1 Problem

Tum saare patterns alag alag padh chuke ho. Par asli project me **ek hi call** par kai dikkatein aa sakti hain:

```text
Order Service → Inventory Service
```

| Dikkat                              | Kaunsa pattern        |
| ----------------------------------- | --------------------- |
| Jawab hi nahi aa raha               | Timeout / TimeLimiter |
| Ek chhoti si network galti          | Retry                 |
| Inventory lagataar fail             | Circuit Breaker       |
| Ek slow call saare threads kha rahi | Bulkhead              |
| Zarurat se zyada calls              | Rate Limiter          |
| Sab fail ho gaya, user ko kya dein  | Fallback              |

Inhe **saath** lagana hota hai. Sawaal ye hai: **kaun pehle chalega?** Order galat hua toh pattern ulta asar karte hain.

---

## 5.2 Order: kaun kiske bahar hai

Resilience4j ka **default order**:

```text
Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( tumhara method ) ) ) ) )
```

Bahar se andar padho:

```text
Request
  |
[ Retry ]            fail hua? dobara andar bhejo
  [ CircuitBreaker ]   OPEN hai? yahin se wapas
    [ RateLimiter ]      limit khatam? wapas
      [ TimeLimiter ]      zyada der? timeout
        [ Bulkhead ]         jagah hai? tabhi andar
          Inventory call
```

**Ek annotation upar likhne ya neeche likhne se order nahi badalta.**

### Is order ke 3 nateeje (bahut zaruri)

**1. Har retry, Circuit Breaker me alag call gini jati hai.**
User ki 1 request + 3 attempts = Breaker ke liye 3 calls.

**2. Har retry, Rate Limiter ki ek permit kharch karta hai.** (Permit = ek call karne ki ijazat.)

**3. Fallback `@Retry` par lagao.**

```text
GALAT:  Fallback CircuitBreaker par
        → andar hi fail ko "success" bana diya
        → Retry ko exception dikha hi nahi → retry kabhi nahi hoga

SAHI:   Fallback Retry par (sabse bahar)
        → pehle saare retry, phir Fallback
```

Pichle notes me Fallback `@CircuitBreaker` par tha, kyunki wahan Retry nahi tha. Retry jodte hi use `@Retry` par le jao.

### Order badalna ho toh?

`circuit-breaker-aspect-order` aur `retry-aspect-order` properties se badal sakte ho. Shuru me **default hi rakho**.

---

## 5.3 Implementation (Order Service)

Dependencies wahi hain jo Fallback me lagayi thi: `resilience4j-spring-boot4`, `spring-boot-starter-aspectj`, `spring-boot-starter-actuator`, `webmvc`, `restclient`.

### `application.yml`

```yaml
server:
  port: 8080

spring:
  application:
    name: order-service
  http:
    clients:
      connect-timeout: 2s
      read-timeout: 2s

resilience4j:
  retry:
    instances:
      inventory:
        max-attempts: 3
        wait-duration: 500ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - org.springframework.web.client.ResourceAccessException
          - org.springframework.web.client.HttpServerErrorException

  circuitbreaker:
    instances:
      inventory:
        sliding-window-size: 5
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 2
        ignore-exceptions:
          - org.springframework.web.client.HttpClientErrorException
          - io.github.resilience4j.ratelimiter.RequestNotPermitted
          - io.github.resilience4j.bulkhead.BulkheadFullException

  ratelimiter:
    instances:
      inventory:
        limit-for-period: 10
        limit-refresh-period: 10s
        timeout-duration: 0

  bulkhead:
    instances:
      inventory:
        max-concurrent-calls: 2
        max-wait-duration: 0

management:
  endpoints:
    web:
      exposure:
        include: health,circuitbreakers,retries,ratelimiters,bulkheads
```

| Setting                   | Matlab                                             |
| ------------------------- | -------------------------------------------------- |
| `max-attempts: 3`         | Kul 3 koshish (pehli milake)                       |
| Exponential backoff       | Wait badhta jata hai: 500ms, phir 1s               |
| `retry-exceptions`        | Sirf network/timeout aur 5xx par retry             |
| CB `ignore-exceptions`    | Hamari apni rok-tok ko Inventory ki galti mat gino |
| `limit-for-period: 10`    | 10 second me 10 calls                              |
| `max-concurrent-calls: 2` | Ek saath sirf 2 calls (demo ke liye chhota)        |

**Worst case time:** 3 × 2s timeout + 0.5s + 1s = **lagbhag 7.5 second**. Retry lagate waqt ye jodna mat bhoolo.

### `InventoryClient.java`

```java
import io.github.resilience4j.bulkhead.annotation.Bulkhead;
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.ratelimiter.annotation.RateLimiter;
import io.github.resilience4j.retry.annotation.Retry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class InventoryClient {

    private static final Logger log = LoggerFactory.getLogger(InventoryClient.class);

    private final RestClient restClient;

    public InventoryClient(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("http://localhost:8081").build();
    }

    @Retry(name = "inventory", fallbackMethod = "stockFallback")
    @CircuitBreaker(name = "inventory")
    @RateLimiter(name = "inventory")
    @Bulkhead(name = "inventory")
    public String checkStock(int id) {
        log.info("Inventory call, id={}", id);
        return restClient.get()
                .uri("/stock/{id}", id)
                .retrieve()
                .body(String.class);
    }

    private String stockFallback(int id, Throwable ex) {
        String reason = ex.getClass().getSimpleName();
        log.warn("Fallback chala: {}", reason);
        return "Stock abhi confirm nahi ho pa raha (" + reason + ")";
    }
}
```

`reason` response me sirf **seekhne ke liye** hai. Real project me user ko exception ka naam mat dikhao.

`OrderController` wahi rahega jo Fallback wale notes me tha. Wahan wala 404 Fallback chahiye toh use bhi rakh sakte ho.

### TimeLimiter kahan gaya?

Upar wale code me time ki limit `read-timeout` laga raha hai. `@TimeLimiter` sirf **async** method (jo `CompletableFuture` lautata hai, yaani jawab baad me deta hai) par kaam karta hai. Blocking `RestClient` ke liye HTTP timeout hi seedha raasta hai.

Async chahiye toh:

```java
@TimeLimiter(name = "inventory")
public CompletableFuture<String> checkStockAsync(int id) {
    return CompletableFuture.supplyAsync(() -> restClient.get()
            .uri("/stock/{id}", id)
            .retrieve()
            .body(String.class));
}
```

```yaml
resilience4j:
  timelimiter:
    instances:
      inventory:
        timeout-duration: 2s
```

Do baatein: timeout ke baad bhi peeche wali HTTP call chalti reh sakti hai, isliye `read-timeout` phir bhi rakho. Aur naye thread me trace ID nahi jati jab tak executor set na karo (Distributed Tracing wala async point).

---

## 5.4 Demo

`StockController` (Inventory Service) me slow wala case jodo:

```java
@GetMapping("/stock/{id}")
public String stock(@PathVariable("id") int id) throws InterruptedException {
    if (id == 5) {
        Thread.sleep(1000);
    }
    return "In stock";
}
```

Step 2 aur 3 lagataar karo (beech me restart nahi). Step 4 aur 5 se pehle **Order Service restart** karo, taaki purana hisaab saaf ho.

### Step 1: Sab theek

```powershell
curl.exe http://localhost:8080/orders/check/1
```

(Mac/Linux me `curl`.)

**Expected:** `In stock`

### Step 2: Retry dekho

Inventory **band** karo, wahi request bhejo.

**Expected:** lagbhag 1.5 second ya zyada baad `... (ResourceAccessException)`. Log me `Inventory call` **3 baar**.

### Step 3: Circuit Breaker dekho

Turant dobara wahi request bhejo.

**Expected:** `... (CallNotPermittedException)`. Is request me log me `Inventory call` sirf **2 baar**.

**Kyu?** Pehli request ke 3 + is request ke 2 = 5 failures. Breaker **OPEN** ho gaya, teesra attempt andar gaya hi nahi.

### Step 4: Rate Limiter dekho

Inventory chalu karo, Order restart karo.

```powershell
# Windows (PowerShell)
1..15 | ForEach-Object { curl.exe -s http://localhost:8080/orders/check/1; "" }
```

```bash
# Mac / Linux
for i in {1..15}; do curl -s http://localhost:8080/orders/check/1; echo; done
```

**Expected:** pehle 10 `In stock`, baaki `(RequestNotPermitted)`.

### Step 5: Bulkhead dekho

Order restart karo. Ek saath 5 requests bhejo (`-Z` matlab parallel):

```powershell
curl.exe -s -Z http://localhost:8080/orders/check/5 http://localhost:8080/orders/check/5 http://localhost:8080/orders/check/5 http://localhost:8080/orders/check/5 http://localhost:8080/orders/check/5
```

**Expected:** 2 `In stock`, 3 `(BulkheadFullException)`. Output aapas me chipka hua dikh sakta hai.

**Na dikhe toh:** `spring-boot-starter-aspectj` aur YAML me instance ka naam `inventory` check karo.

---

## 5.5 Dhyan rakhne wali baatein

| Baat                              | Explanation                                                                  |
| --------------------------------- | ---------------------------------------------------------------------------- |
| **Sab jagah sab mat lagao**       | Jis dikkat ka darr ho, wahi pattern                                          |
| **Retry sirf safe calls par**     | GET theek hai. Payment ya order create do baar ho sakta hai                  |
| **Idempotency**                   | Wahi request do baar aaye toh bhi asar ek baar. Retry wale POST me ye zaruri |
| **Retry kai layer par mat lagao** | Gateway 3 × service 3 = 9 calls                                              |
| **Numbers andaze se mat rakho**   | Metrics dekh kar set karo                                                    |
| **Rate Limiter ki jagah**         | Users ko rokna ho toh Gateway ya incoming API par lagao                      |

---

## Common errors / dikkatein

| Error / dikkat                   | Wajah                                     | Fix                                     |
| -------------------------------- | ----------------------------------------- | --------------------------------------- |
| Retry ho hi nahi raha            | Fallback `@CircuitBreaker` par hai        | Fallback `@Retry` par lagao             |
| Retry ho hi nahi raha            | Exception `retry-exceptions` me nahi      | List check karo                         |
| Breaker jaldi OPEN               | Har retry gina jata hai                   | Window aur attempts saath me socho      |
| `RequestNotPermitted` retries me | Retry bhi permit kharch karta hai         | Limit badhao ya attempts kam karo       |
| Breaker apni hi rok se OPEN      | Bulkhead/RateLimiter errors gine ja rahe  | `ignore-exceptions` me jodo             |
| `@TimeLimiter` par error         | Return type `String` hai                  | `CompletableFuture` lautao              |
| Koi pattern kaam nahi            | Usi class se method call, ya aspectj nahi | Doosri class se call karo, starter jodo |

---

## Quick Revision

| Concept              | Ek line                                                       |
| -------------------- | ------------------------------------------------------------- |
| Default order        | Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead |
| Fallback             | Retry ke saath sabse bahar wale `@Retry` par                  |
| Retry + Breaker      | Har attempt alag gina jata hai                                |
| Retry + Rate Limiter | Har attempt ek permit leta hai                                |
| Timeout              | Har attempt ke liye alag lagta hai                            |
| `ignore-exceptions`  | Jo breaker ko nahi ginna                                      |
| Idempotency          | Do baar chale toh bhi asar ek baar                            |

---

## Agla step

`max-attempts` ko `5` karo. Pehle likho ki Step 2 me log me kitni baar `Inventory call` dikhega, phir chala kar dekho.

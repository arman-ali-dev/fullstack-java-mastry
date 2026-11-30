# Feign Client: Advanced Features: Notes

**Topics covered:**

1. Custom Feign Configuration
2. Per-Client Configuration
3. Logging Feign Requests & Responses
4. Timeouts & Retry Handling
5. Request Interceptors (Headers, Auth)
6. Custom Error Handling (ErrorDecoder)
7. Custom Encoder & Decoder
8. Real-World Production Use Cases

---

## 0. Ye sab kyu chahiye?

Basic Feign client me default settings hoti hain. Real project me hume aksar ye sab badalna padta hai:

- Doosri service slow ho toh kitna wait karein? (timeout)
- Request fail ho toh dobara try karein? (retry)
- Har request me token ya header lagana hai (interceptor)
- Error aaye toh apni exception throw karni hai (ErrorDecoder)
- Debug ke liye request/response dekhna hai (logging)

Ye sab **Feign ki configuration** se hota hai.

---

## 1. Custom Feign Configuration

### Kya hai?

Feign ke andar jo cheezein hoti hain (logger, timeout, retryer, interceptor, error decoder, encoder, decoder), unhe hum apni **configuration class** me **bean** banake badal sakte hain.

```java
public class FeignConfig {

    @Bean
    public Logger.Level feignLoggerLevel() {
        return Logger.Level.FULL;
    }
}
```

### Feign me kaun kaun si cheezein customize hoti hain

| Bean type            | Kaam                                    |
| -------------------- | --------------------------------------- |
| `Logger.Level`       | Kitna detail log karna hai              |
| `Request.Options`    | Connect aur read timeout                |
| `Retryer`            | Fail hone par retry ka rule             |
| `RequestInterceptor` | Har request me header/token lagana      |
| `ErrorDecoder`       | Error response ko exception me badalna  |
| `Encoder`            | Java object ko request body me badalna  |
| `Decoder`            | Response body ko Java object me badalna |

### Do tareeke se config kar sakte hain

**1. Java config (beans):** upar wala example.

**2. Properties (`application.properties`):** simple cheezein (timeout, log level) ke liye.

```properties
spring.cloud.openfeign.client.config.default.connectTimeout=3000
spring.cloud.openfeign.client.config.default.readTimeout=5000
spring.cloud.openfeign.client.config.default.loggerLevel=full
```

`default` ka matlab: **saare Feign clients ke liye**.

_(Purane versions me prefix `feign.client.config...` hota tha. Apne version ke hisaab se check kar lena.)_

### Important point: `@Configuration` lagana ya nahi?

| Agar config class pe                                         | Asar                                                                 |
| ------------------------------------------------------------ | -------------------------------------------------------------------- |
| `@Configuration` **lagaya** (aur component scan me aati hai) | Ye config **saare Feign clients pe** lag jaati hai (global)          |
| `@Configuration` **nahi lagaya**                             | Sirf unhi clients pe lagti hai jo is class ko explicitly batate hain |

Isliye jab sirf ek client ke liye alag config chahiye, toh config class pe `@Configuration` **mat lagao**. Ye agla topic hai.

---

## 2. Per-Client Configuration

### Kya hai?

Har Feign client ke liye **alag config** de sakte hain. Jaise Inventory Service fast hai (timeout 2 sec), aur Payment Service slow hai (timeout 10 sec).

### Java config se

```java
// FeignConfig pe @Configuration NAHI lagana
public class InventoryFeignConfig {

    @Bean
    public Request.Options options() {
        return new Request.Options(2, TimeUnit.SECONDS, 3, TimeUnit.SECONDS, true);
    }
}
```

```java
@FeignClient(
    name = "inventory-service",
    url = "http://localhost:8082",
    configuration = InventoryFeignConfig.class
)
public interface InventoryClient { ... }
```

`configuration = ...` batata hai: _"Ye config sirf is client ke liye hai."_

### Properties se (client ke naam se)

```properties
# sirf inventory-service ke liye
spring.cloud.openfeign.client.config.inventory-service.readTimeout=2000

# sirf payment-service ke liye
spring.cloud.openfeign.client.config.payment-service.readTimeout=10000
```

Yahan `inventory-service` wahi naam hai jo `@FeignClient(name = "...")` me diya hai.

### Global vs Per-client

|             | Global (`default`)           | Per-client                                                  |
| ----------- | ---------------------------- | ----------------------------------------------------------- |
| Kab         | Saare clients ka common rule | Ek client ka alag rule                                      |
| Properties  | `...config.default.xyz`      | `...config.<client-name>.xyz`                               |
| Java config | `@Configuration` ke saath    | `@FeignClient(configuration=...)`, bina `@Configuration` ke |

---

## 3. Logging Feign Requests & Responses

### Kya hai?

Debugging ke liye hume dekhna padta hai ki Feign ne **kaunsi request bheji** aur **kya response aaya**.

### Do cheezein chahiye

**1. Feign ka logger level set karo (config me):**

```java
@Bean
public Logger.Level feignLoggerLevel() {
    return Logger.Level.FULL;
}
```

**2. Us interface ka log level DEBUG karo (`application.properties`):**

```properties
logging.level.com.coderarmy.order.client.InventoryClient=DEBUG
```

Feign apne logs **DEBUG** level pe likhta hai, aur logger ka naam Feign client interface ka poora naam hota hai. Ye step bhoolne par kuch log nahi dikhta.

### Logger levels

| Level     | Kya log hota hai                           |
| --------- | ------------------------------------------ |
| `NONE`    | Kuch nahi (default)                        |
| `BASIC`   | Request method, URL, response status, time |
| `HEADERS` | BASIC + request aur response ke headers    |
| `FULL`    | Headers + body + metadata, sab kuch        |

### Dhyan rakho

- **Development me** `FULL` theek hai.
- **Production me** `FULL` mat rakho. Body aur headers me **passwords, tokens, personal data** ho sakta hai, jo log me leak ho jaata hai. Production me `BASIC` ya `NONE`.

---

## 4. Timeouts & Retry Handling

### Timeouts

Synchronous call me agar doosri service slow hai ya atak gayi, toh caller **hamesha wait** karta rahega aur uske threads bhi ruke rahenge. Isliye timeout zaruri hai.

| Timeout             | Matlab                                                         |
| ------------------- | -------------------------------------------------------------- |
| **Connect timeout** | Connection banane me kitna wait karein (service tak pahunchna) |
| **Read timeout**    | Connection ban gaya, ab response aane ka kitna wait karein     |

```properties
spring.cloud.openfeign.client.config.default.connectTimeout=3000
spring.cloud.openfeign.client.config.default.readTimeout=5000
```

Values **milliseconds** me hain (3000 = 3 second).

Ya Java config me:

```java
@Bean
public Request.Options requestOptions() {
    return new Request.Options(3, TimeUnit.SECONDS, 5, TimeUnit.SECONDS, true);
}
```

**Timeout hone par:** request fail ho jaati hai aur exception aati hai (`RetryableException` / `FeignException`).

**Dhyan:** Default timeouts kaafi lambe hote hain (connect lagbhag 10 sec, read lagbhag 60 sec). Production me khud chhote set karne chahiye, nahi toh slow service poore system ko slow kar degi.

### Retry

**Retry** = request fail ho jaaye toh **dobara koshish** karna.

Feign me `Retryer` ye decide karta hai. Spring Cloud me by default **retry band** hota hai (`Retryer.NEVER_RETRY`).

```java
@Bean
public Retryer retryer() {
    // 100ms wait se shuru, max 1 sec tak, kul 3 attempts
    return new Retryer.Default(100, 1000, 3);
}
```

| Parameter          | Matlab                                                 |
| ------------------ | ------------------------------------------------------ |
| `period` (100)     | Pehli retry se pehle kitna wait (ms)                   |
| `maxPeriod` (1000) | Wait kitna bhi badhe, isse zyada nahi (ms)             |
| `maxAttempts` (3)  | Kul kitni baar try karna hai (pehli request ko milake) |

Har retry ke beech wait badhta jaata hai (backoff).

### Retry kab sahi hai, kab nahi

| Sahi                                                               | Galat                                             |
| ------------------------------------------------------------------ | ------------------------------------------------- |
| Temporary problem (network glitch, service ek second ke liye busy) | Permanent error (404, 400)                        |
| **GET** jaisi requests (har baar same result)                      | **POST** jaisi requests (duplicate ban sakta hai) |

**Bada khatra:** Agar POST retry hui aur pehli request actually server pe succeed ho chuki thi (bas response nahi aaya), toh **duplicate order ya duplicate payment** ban sakta hai. Isliye non-idempotent requests me retry soch samajh ke lagao.

### Retry vs Circuit Breaker

Retry sirf "dobara try karo" hai. Agar service **lambe time** tak down hai, toh retry se bas load badhta hai. Iske liye **Circuit Breaker (Resilience4j)** chahiye, jo aage ke lecture me aayega.

---

## 5. Request Interceptors (Headers, Auth)

### Kya hai?

**RequestInterceptor** wo cheez hai jo **har Feign request ke bhejne se pehle** chalti hai, aur request me kuch bhi add ya badal sakti hai (headers, token, etc).

### Kyu chahiye?

Agar har method me manually header lagana pade:

```java
@GetMapping("/inventory/{id}")
ProductDTO getProduct(@PathVariable Long id, @RequestHeader("Authorization") String token);
// har call me token pass karna... repeat code
```

Interceptor se ye **ek jagah** ho jaata hai.

### Example: har request me auth token lagana

```java
@Component
public class AuthInterceptor implements RequestInterceptor {

    @Override
    public void apply(RequestTemplate template) {
        template.header("Authorization", "Bearer my-token");
    }
}
```

`@Component` lagane se ye **saare Feign clients** pe lagta hai. Sirf ek client ke liye chahiye toh per-client config me bean banao.

### Common use cases

| Use case                          | Example                                                                    |
| --------------------------------- | -------------------------------------------------------------------------- |
| **Auth token**                    | Har request me `Authorization: Bearer <token>`                             |
| **Incoming token ko aage bhejna** | User ki request ka token Order Service se Inventory Service tak pass karna |
| **Correlation / Trace ID**        | Ek request ko saari services me track karne ke liye same ID bhejna         |
| **Common headers**                | `X-Client-Name`, API key, etc.                                             |

### Interceptor kahan chalta hai

```
Method call → Interceptor (headers add) → Encoder → HTTP request bhejo
```

_(Ye Filter/Interceptor ke concept jaisa hi hai, bas yahan outgoing request ke liye hai.)_

---

## 6. Custom Error Handling (ErrorDecoder)

### Problem

Agar server 4xx ya 5xx bheje, toh Feign by default **`FeignException`** throw karta hai. Ye generic hai. Hume pata nahi chalta ki 404 matlab "product nahi mila" hai ya kuch aur.

### Solution: ErrorDecoder

`ErrorDecoder` Feign ka wo hissa hai jo **error response ko apni custom exception me badalta hai.**

```java
public class CustomErrorDecoder implements ErrorDecoder {

    @Override
    public Exception decode(String methodKey, Response response) {
        switch (response.status()) {
            case 404:
                return new ProductNotFoundException("Product not found");
            case 400:
                return new BadRequestException("Invalid request");
            case 503:
                return new ServiceUnavailableException("Inventory service is down");
            default:
                return new Exception("Something went wrong");
        }
    }
}
```

Register karo (config class me):

```java
@Bean
public ErrorDecoder errorDecoder() {
    return new CustomErrorDecoder();
}
```

### Parameters

| Parameter   | Matlab                                                                  |
| ----------- | ----------------------------------------------------------------------- |
| `methodKey` | Kaunsa Feign method fail hua (jaise `InventoryClient#getProduct(Long)`) |
| `response`  | Poora error response (status, headers, body)                            |

### Fayda: Global Exception Handler ke saath

```
Inventory Service → 404
        ↓
ErrorDecoder → ProductNotFoundException
        ↓
@RestControllerAdvice (Order Service) → client ko clean JSON error
```

Matlab Feign ki exception se hum apni **business exception** bana lete hain, jise Order Service ka global exception handler (jo pehle padha tha) clean response me badal deta hai.

### Retry ke saath

ErrorDecoder se `RetryableException` throw karke kisi particular status (jaise 503) par retry bhi karwa sakte hain.

---

## 7. Custom Encoder & Decoder

### Kya hain?

| Component   | Kaam                                                                 |
| ----------- | -------------------------------------------------------------------- |
| **Encoder** | Java object ko **request body** me badalta hai (jaise object → JSON) |
| **Decoder** | **Response body** ko Java object me badalta hai (JSON → object)      |

```
Request:   Java Object ──Encoder──► JSON body ──► Server
Response:  Server ──► JSON body ──Decoder──► Java Object
```

### Default kya hota hai?

Spring Boot me Feign **Jackson** (aur Spring ke message converters) use karta hai, isliye JSON ke liye kuch karna nahi padta. Ye apne aap chalta hai.

### Kab custom banate hain?

| Situation               | Example                                        |
| ----------------------- | ---------------------------------------------- |
| Different format        | Server **XML** ya koi custom format bhejta hai |
| Custom Jackson settings | Date format, unknown fields ignore karna       |
| Special body structure  | Response ko wrap/unwrap karna                  |

### Syntax (sirf idea ke liye)

```java
public class CustomEncoder implements Encoder {
    @Override
    public void encode(Object object, Type bodyType, RequestTemplate template) {
        // object ko apne format me convert karke template.body(...) me daalo
    }
}

public class CustomDecoder implements Decoder {
    @Override
    public Object decode(Response response, Type type) throws IOException {
        // response body padho aur type ka object banao
        return null;
    }
}
```

**Practical baat:** JSON APIs ke saath ye **kam hi** banana padta hai. Bas pata ho ki ye hote hain, aur kab kaam aate hain.

---

## 8. Real-World Production Use Cases

Real project me Feign aise settings ke saath chalta hai:

| Use case                       | Kya karte hain                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------------------- |
| **Timeouts lagana**            | Har client ke liye chhote, sahi timeouts, taaki slow service poore system ko na rokein          |
| **Safe retry**                 | Sirf GET jaisi idempotent requests pe retry, POST pe soch samajh ke                             |
| **Token propagation**          | User ki request ka token interceptor se aage ki services tak bhejna                             |
| **Trace / correlation ID**     | Ek request ko saari services me track karna (debugging aur monitoring)                          |
| **Custom errors**              | ErrorDecoder se saaf business exceptions, aur global handler se clean response                  |
| **Logging control**            | Dev me `FULL`, production me `BASIC` ya `NONE` (sensitive data leak se bachne ke liye)          |
| **Per-client settings**        | Fast aur slow services ke liye alag timeouts                                                    |
| **Environment config**         | Timeouts aur URLs ko properties me rakhna, taaki dev/prod me bina code badle alag ho (profiles) |
| **Circuit breaker + fallback** | Service down ho toh default response dena (aage Resilience4j me)                                |

### Ek poora production-jaisa example

```properties
# Sab clients ka default
spring.cloud.openfeign.client.config.default.connectTimeout=3000
spring.cloud.openfeign.client.config.default.readTimeout=5000
spring.cloud.openfeign.client.config.default.loggerLevel=basic

# Slow payment service ke liye alag
spring.cloud.openfeign.client.config.payment-service.readTimeout=10000

logging.level.com.coderarmy.order.client=DEBUG
```

---

## Quick Revision (ek line me)

| Topic                      | Ek line me                                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------------- |
| Custom Feign Configuration | Logger, timeout, retryer, interceptor, error decoder jaisi cheezein bean ya properties se badalna |
| `@Configuration` ka asar   | Lagaya toh config **global**, nahi lagaya toh sirf jahan batao wahan                              |
| Per-Client Configuration   | `@FeignClient(configuration=...)` ya `...config.<client-name>.xyz`                                |
| Logging                    | Logger level (`NONE/BASIC/HEADERS/FULL`) + interface pe `DEBUG` log level                         |
| Production logging         | `FULL` me sensitive data leak hota hai, isliye `BASIC`                                            |
| Connect timeout            | Connection banane ka wait                                                                         |
| Read timeout               | Response aane ka wait                                                                             |
| Retry                      | Fail hone par dobara try (default band). POST pe duplicate ka khatra                              |
| Retry ki limit             | Lambe downtime me kaam nahi, circuit breaker chahiye                                              |
| RequestInterceptor         | Har request se pehle header/token add karna                                                       |
| ErrorDecoder               | HTTP error ko apni custom exception me badalna                                                    |
| Encoder / Decoder          | Object ↔ body conversion. JSON me default Jackson, kam hi customize hota hai                      |

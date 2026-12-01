# RestTemplate vs RestClient vs FeignClient: Notes

**Topics covered:**

1. Microservice Communication (recap)
2. Overview
3. Code Comparison
4. Feature Comparison
5. When To Use Which

---

## 1. Microservice Communication (recap)

Microservices alag-alag applications hain, toh unhe ek dusre se **network ke through** baat karni padti hai.

Iske do tareeke hain:

| Type             | Ek line me                                               |
| ---------------- | -------------------------------------------------------- |
| **Synchronous**  | Request bhejo aur response aane tak wait karo            |
| **Asynchronous** | Message bhejo, wait mat karo (message broker ke through) |

Ye teeno clients (**RestTemplate, RestClient, FeignClient**) **synchronous** communication ke liye hain. Teeno me caller tab tak wait karta hai jab tak response nahi aata.

```
Order Service  ---- HTTP call ---->  Inventory Service
(client)       <--- response -----   (server)

Is call ko karne ke 3 tareeke:
   1. RestTemplate
   2. RestClient
   3. FeignClient
```

_(Async ke liye alag cheezein hain, jaise Kafka aur RabbitMQ.)_

---

## 2. Overview

### RestTemplate

| Point      | Detail                                                                   |
| ---------- | ------------------------------------------------------------------------ |
| Kya hai    | Spring ka purana synchronous HTTP client                                 |
| Kab se     | Bahut purane Spring versions se                                          |
| Status     | Maintenance mode (naye features nahi), naye projects me recommended nahi |
| Style      | Template methods (`getForObject`, `postForObject`, `exchange`...)        |
| Dependency | `spring-boot-starter-web`                                                |

### RestClient

| Point      | Detail                                          |
| ---------- | ----------------------------------------------- |
| Kya hai    | RestTemplate ka modern replacement, synchronous |
| Kab se     | Spring Framework 6.1 / Spring Boot 3.2          |
| Status     | Naya aur recommended                            |
| Style      | **Fluent API** (method chaining)                |
| Dependency | `spring-boot-starter-web` (alag kuch nahi)      |

### FeignClient

| Point      | Detail                                                                |
| ---------- | --------------------------------------------------------------------- |
| Kya hai    | **Declarative** HTTP client, sirf interface likhna hota hai           |
| Kahan se   | Spring Cloud OpenFeign                                                |
| Style      | **Declarative** (interface + annotations)                             |
| Dependency | `spring-cloud-starter-openfeign` + `@EnableFeignClients`              |
| Internal   | Runtime pe proxy banta hai jo annotations padh ke HTTP call karta hai |

### Teeno ko ek line me

| Client       | Style                                                               |
| ------------ | ------------------------------------------------------------------- |
| RestTemplate | "Ye lo URL aur class, call kar do" (template style)                 |
| RestClient   | "Step by step batata hu: method, URI, response" (fluent style)      |
| FeignClient  | "Bas method declare karta hu, call tum bana lo" (declarative style) |

---

## 3. Code Comparison

**Scenario:** Order Service ko Inventory Service se product ki details leni hain (`GET /inventory/{id}`).

### RestTemplate

```java
// Bean banana padta hai
@Bean
public RestTemplate restTemplate() {
    return new RestTemplate();
}

// Call
String url = "http://localhost:8082/inventory/" + id;
ProductDTO product = restTemplate.getForObject(url, ProductDTO.class);
```

### RestClient

```java
// Bean banana padta hai (base URL ke saath)
@Bean
public RestClient restClient(RestClient.Builder builder) {
    return builder.baseUrl("http://localhost:8082").build();
}

// Call
ProductDTO product = restClient.get()
        .uri("/inventory/{id}", id)
        .retrieve()
        .body(ProductDTO.class);
```

### FeignClient

```java
// Interface (implementation nahi likhni)
@FeignClient(name = "inventory-service", url = "http://localhost:8082")
public interface InventoryClient {

    @GetMapping("/inventory/{id}")
    ProductDTO getProduct(@PathVariable("id") Long id);
}

// Call (bas method call)
ProductDTO product = inventoryClient.getProduct(id);
```

### POST ka comparison

```java
// RestTemplate
ProductDTO saved = restTemplate.postForObject(
        "http://localhost:8082/inventory", product, ProductDTO.class);

// RestClient
ProductDTO saved = restClient.post()
        .uri("/inventory")
        .contentType(MediaType.APPLICATION_JSON)
        .body(product)
        .retrieve()
        .body(ProductDTO.class);

// FeignClient (interface me declare)
@PostMapping("/inventory")
ProductDTO addProduct(@RequestBody ProductDTO product);

// Call
ProductDTO saved = inventoryClient.addProduct(product);
```

### Error handling ka comparison

```java
// RestTemplate: exceptions aati hain (HttpClientErrorException, etc.)
//               ya custom ResponseErrorHandler

// RestClient: chain me hi onStatus()
restClient.get().uri("/inventory/{id}", id)
        .retrieve()
        .onStatus(HttpStatusCode::is4xxClientError, (req, res) -> {
            throw new RuntimeException("Product not found");
        })
        .body(ProductDTO.class);

// FeignClient: FeignException, ya custom ErrorDecoder bean
```

### Code comparison ka nichod

| Point                            | RestTemplate     | RestClient                      | FeignClient                         |
| -------------------------------- | ---------------- | ------------------------------- | ----------------------------------- |
| Lines of code (har call ke liye) | Kam-medium       | Medium                          | **Sabse kam** (sirf declare)        |
| URL banana                       | String jodna     | `uri()` + placeholders          | Annotation me path                  |
| Readability                      | Kam              | Achhi                           | **Sabse achhi** (method call jaisa) |
| Har call ka code kahan           | Service class me | Service class me                | Interface me (sirf declare)         |
| Control                          | Medium           | **Zyada** (har step dikhta hai) | Kam (framework chalata hai)         |

---

## 4. Feature Comparison

| Feature                                | RestTemplate                          | RestClient                        | FeignClient                                  |
| -------------------------------------- | ------------------------------------- | --------------------------------- | -------------------------------------------- |
| **Status**                             | Maintenance mode                      | Active, recommended               | Active (Spring Cloud)                        |
| **Style**                              | Template methods                      | Fluent API                        | Declarative interface                        |
| **Sync / Async**                       | Synchronous                           | Synchronous                       | Synchronous                                  |
| **Boilerplate**                        | Zyada                                 | Kam                               | **Sabse kam**                                |
| **Readability**                        | Kam                                   | Achhi                             | Bahut achhi                                  |
| **Base URL**                           | Har baar poori URL                    | `baseUrl()` ek baar               | Annotation me (`url` ya service naam)        |
| **Dependency**                         | `spring-web`                          | `spring-web`                      | Spring Cloud OpenFeign (alag)                |
| **Extra setup**                        | Bean                                  | Bean                              | `@EnableFeignClients` + interface            |
| **Error handling**                     | `ResponseErrorHandler`                | `onStatus()`                      | `ErrorDecoder`                               |
| **Request interceptor**                | `ClientHttpRequestInterceptor`        | Interceptor builder me            | `RequestInterceptor`                         |
| **Timeouts**                           | Request factory se set karte hain     | Request factory se set karte hain | Feign config / properties (connect, read)    |
| **Retry**                              | Khud banana (ya Spring Retry)         | Khud banana (ya Spring Retry)     | `Retryer` built-in (default band)            |
| **Logging**                            | Interceptor se khud                   | Interceptor se khud               | **Built-in logger levels** (`BASIC`, `FULL`) |
| **Service discovery / Load balancing** | Extra setup chahiye (`@LoadBalanced`) | Load-balanced builder se          | **Eureka/Spring Cloud ke saath natural fit** |
| **Testing / mocking**                  | Mock karna thoda mushkil              | Mock karna thoda mushkil          | **Interface hai, mock karna aasan**          |
| **Control**                            | Medium                                | **Zyada**                         | Kam                                          |
| **Learning curve**                     | Aasan                                 | Aasan                             | Thoda zyada (config aur proxy samajhna)      |

### Teeno me kya common hai

- Teeno **synchronous / blocking** hain.
- Teeno ke saath **timeout, error handling aur resilience** (retry, circuit breaker) khud sochna padta hai.
- Teeno network call hi karte hain. Fail ho sakti hai, slow ho sakti hai.

### Ek aur option jo naam me aata hai

**WebClient** non-blocking (reactive) client hai, async ya streaming ke liye. Ye is comparison me nahi hai, kyunki ye teeno synchronous hain aur WebClient ka use case alag hai.

---

## 5. When To Use Which

### RestTemplate kab

| Situation                                                      | Kyu                              |
| -------------------------------------------------------------- | -------------------------------- |
| **Purana project** jisme pehle se RestTemplate use ho raha hai | Rewrite ka kharcha na ho         |
| Chhote legacy changes                                          | Naya client lane ki zarurat nahi |

**Naye project me RestTemplate mat chuno.** Ye maintenance mode me hai.

### RestClient kab

| Situation                                                 | Kyu                                  |
| --------------------------------------------------------- | ------------------------------------ |
| **Naya Spring Boot project** (Spring 6.1+ / Boot 3.2+)    | Modern aur recommended               |
| Kuch hi external calls hain                               | Feign setup ka overhead nahi chahiye |
| Spring Cloud use nahi kar rahe                            | Sirf `spring-boot-starter-web` kaafi |
| **Har step pe control** chahiye (headers, error handling) | Fluent API me sab dikhta hai         |
| Third-party / external APIs call karni hain               | Simple aur flexible                  |

### FeignClient kab

| Situation                                                            | Kyu                                                                     |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Microservices project jisme bahut saari inter-service calls** hain | Har call ka code nahi likhna padta                                      |
| **Spring Cloud + Eureka** use ho raha hai                            | Service name se call, discovery aur load balancing ke saath natural fit |
| Clean, readable code chahiye                                         | Method call jaisa lagta hai                                             |
| Testing aasan chahiye                                                | Interface ko mock kar sakte hain                                        |
| Retry, logging, interceptors ek jagah config karne hain              | Feign ka built-in config system                                         |

### Decision ek nazar me

```
Naya project hai?
   │
   ├── Haan
   │     │
   │     ├── Microservices, bahut saari service-to-service calls,
   │     │   Spring Cloud/Eureka use ho raha hai?
   │     │         └── FeignClient
   │     │
   │     └── Kuch hi calls ya external API, simple chahiye?
   │               └── RestClient
   │
   └── Nahi (purana project, pehle se RestTemplate)
              └── RestTemplate chalne do, dheere dheere RestClient pe move karo
```

### Ek important baat

Feign ke baare me: Spring ab apna **HTTP Interface** (`@HttpExchange`) bhi deta hai, jo isi declarative idea ka Spring ka apna version hai. Feign abhi bhi bahut projects me use hota hai, par naye Spring versions ke documentation me ye option bhi dekh lena.

---

## Quick Revision (ek line me)

| Client           | Ek line me                                                                      |
| ---------------- | ------------------------------------------------------------------------------- |
| **RestTemplate** | Purana, template style, maintenance mode. Sirf legacy projects ke liye          |
| **RestClient**   | Naya, fluent API, synchronous. Naye projects aur kam calls ke liye              |
| **FeignClient**  | Declarative interface. Bahut saari inter-service calls aur Spring Cloud ke liye |

| Fark ka point | RestTemplate | RestClient               | FeignClient                |
| ------------- | ------------ | ------------------------ | -------------------------- |
| Style         | Template     | Fluent                   | Declarative                |
| Code          | Zyada        | Medium                   | Sabse kam                  |
| Control       | Medium       | Zyada                    | Kam                        |
| Status        | Purana       | Naya                     | Active (Spring Cloud)      |
| Best for      | Legacy       | Naye projects, kam calls | Microservices, zyada calls |

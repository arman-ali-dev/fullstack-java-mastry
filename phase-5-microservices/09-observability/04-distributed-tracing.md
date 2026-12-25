# Topic 2: Distributed Tracing (Micrometer / OpenTelemetry, Zipkin / Jaeger)

**Versions:** Java 21, Spring Boot **4.x**, Maven, MySQL 8.x, Docker Desktop, Windows
**Verify status:** Setup official docs se check kiya hai (December 2026). Demo code run karke test nahi kiya hai.

---

## 2.1 Problem

User ne bola: **"Mera order place hone me bahut time laga."**

Ek order kai services se guzarta hai:

```text
Client → Gateway → Order Service → Inventory Service → Payment Service → Database
```

Metrics se dikhta hai ki "Order Service ka response time badh gaya." (Metrics = app ke numbers, jaise request count aur average time.) Par:

| Sawaal                              | Metrics/Logs se jawab                                                     |
| ----------------------------------- | ------------------------------------------------------------------------- |
| Time **kaunse step** me laga?       | Nahi pata. Metrics kai requests ka total dikhate hain, ek request ka nahi |
| Kaunsi service slow thi?            | Har service ke logs alag kholne padenge aur time match karna padega       |
| Ek hi request ke logs kaise jodein? | Koi common ID nahi                                                        |

Humein **ek request ka poora safar** dekhna hai, har step ke time ke saath.

---

## 2.2 Distributed Tracing kya hai

**Trace** = ek request ka shuru se end tak ka safar. **Distributed Tracing** ka matlab hai ye safar **kai services ke beech** record karna.

> **Distributed Tracing** ek request ko uski **poori chain (kai services)** me follow karta hai, aur har step ka time record karta hai.

### Zaruri shabd

| Shabd                   | Matlab                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **Trace**               | Ek request ka **poora safar** (saari services milake)                                             |
| **Span**                | Trace ka **ek step** (service ka kaam, DB call, HTTP call). Iska start, end aur duration hota hai |
| **Trace ID**            | Ek request ki unique ID. **Saari services me same**                                               |
| **Span ID**             | Har span ki apni ID                                                                               |
| **Parent span**         | Jis span ne agla span shuru kiya                                                                  |
| **Context propagation** | Trace ID ko ek service se doosri tak **bhejna**                                                   |
| **Sampling**            | Kitni % requests ko record karna hai                                                              |

### Ek trace kaisa dikhta hai

```text
Trace ID: 6f3a9c8d2b1e4f60a1b2c3d4e5f60718       Total: 520 ms

[ Gateway ]            ████████████████████████████████████  520 ms
  [ Order Service ]     ██████████████████████████████████   500 ms
    [ Inventory call ]  ███████████████████████████████      470 ms  ← sabse zyada
      [ MySQL query ]    █████████████████████████████       450 ms  ← asli wajah
    [ Payment call ]                                   █      20 ms
```

Ek nazar me pata chal gaya ki **MySQL query slow hai.**

> Dhyan do: DB query ka alag span **apne aap nahi banta**. Uske liye extra JDBC instrumentation library chahiye hoti hai. Upar ka diagram samjhane ke liye hai. Aaj ke demo me sirf HTTP wale spans dikhenge.

### Context propagation: Trace ID aage kaise jaati hai

Ek service jab doosri ko HTTP call karti hai, toh request ke saath ek **header** jaata hai (header = request ke saath jane wali extra jaankari). Agli service use padhke **wahi Trace ID** use karti hai aur apna naya span banati hai.

```text
Gateway                Order Service              Inventory Service
  |  traceId=abc            |                            |
  |--- traceparent -------->|                            |
  |                         | wahi traceId, naya span    |
  |                         |--- traceparent ----------->|
  |                         |                            | wahi traceId, naya span
```

Ye header W3C standard ka **`traceparent`** hota hai:

```text
traceparent: 00-<trace id, 32 chars>-<span id, 16 chars>-01
```

Ise tumhe khud nahi likhna padta. Library apne aap lagati hai.

---

## 2.3 Tools: kaun sa kaam kaun karta hai

Teen kaam hote hain:

```text
Kaam 1:  Trace BANANA    →  app ke andar span aur trace ID banana
Kaam 2:  Trace BHEJNA    →  spans ko bahar bhejna
Kaam 3:  Trace DIKHANA   →  jama karke screen par dikhana
```

| Kaam        | Tool                     | Seedhi baat                               |
| ----------- | ------------------------ | ----------------------------------------- |
| **Banana**  | **Micrometer Tracing**   | Spring Boot ka tracing wala hissa         |
| **Bhejna**  | **Exporter**             | Spans ko ek format me bahar bhejta hai    |
| **Dikhana** | **Zipkin** ya **Jaeger** | Traces jama karke screen par dikhate hain |

**OpenTelemetry (OTel)** tracing ka ek common standard hai. Uska bhejne ka format **OTLP** kehlata hai. Jo tool OTLP samajhta hai, use spans bhej sakte ho.

Micrometer Tracing khud span nahi banata, peeche ek library se banwata hai. Us library ko **tracer** kehte hain. Do options hain: **Brave** aur **OpenTelemetry**.

### Spring Boot 4 me kya badla (bahut zaruri)

Boot 3 wale tutorials me raasta hota tha: `Micrometer → OTel tracer → Zipkin exporter → Zipkin`.

OpenTelemetry ne apna Zipkin support **deprecated** kar diya hai (deprecated = ab use mat karo, hatne wala hai). Spring Boot **4.2** me uska auto-configuration hata diya gaya hai. Isliye Boot 4+ me ye do saaf raaste use karo:

```text
Raasta A (pehle ye):   Micrometer → Brave → Zipkin
Raasta B:              Micrometer → OpenTelemetry → OTLP → Jaeger
```

Tumhara business code dono me **same** rehta hai. Sirf dependency aur config badalti hai.

| Kya               | Spring Boot 3 (purana)               | Spring Boot 4+ (tumhare liye)                           |
| ----------------- | ------------------------------------ | ------------------------------------------------------- |
| Zipkin dependency | bridge + exporter alag alag          | `spring-boot-starter-zipkin`                            |
| Zipkin property   | `management.zipkin.tracing.endpoint` | `management.tracing.export.zipkin.endpoint`             |
| OTel dependency   | bridge + OTLP exporter               | `spring-boot-starter-opentelemetry`                     |
| OTLP property     | `management.otlp.tracing.endpoint`   | `management.opentelemetry.tracing.export.otlp.endpoint` |
| Web starter       | `spring-boot-starter-web`            | `spring-boot-starter-webmvc`                            |

### Zipkin vs Jaeger

|                 | Zipkin       | Jaeger         |
| --------------- | ------------ | -------------- |
| Setup           | Ek container | Ek container   |
| UI              | Simple       | Zyada features |
| Seekhne ke liye | **Ye pehle** | Baad me        |

---

## 2.4 Implementation (Zipkin ke saath)

### Step 1: Zipkin chalao

`docker-compose.yml`:

```yaml
services:
  zipkin:
    image: openzipkin/zipkin
    ports:
      - "9411:9411"
```

(Agar file me `services:` pehle se hai, toh sirf `zipkin:` wala hissa uske andar jodo.)

```bash
docker compose up -d
```

**Dikhna chahiye:** `http://localhost:9411` par Zipkin ki screen.
**Na dikhe toh:** `docker compose ps` aur `docker compose logs zipkin` dekho.

### Step 2: Dependencies

Har us service me, jise trace karna hai (Order, Inventory, aur Gateway agar hai):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-zipkin</artifactId>
</dependency>
```

Demo services me web ke liye:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

Jo service **doosri service ko call karti hai** (Order), usme ye bhi:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient</artifactId>
</dependency>
```

**Agar Feign use kar rahe ho**, ye bhi (version Spring Cloud sambhalta hai):

```xml
<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-micrometer</artifactId>
</dependency>
```

> **Spring Cloud version match karo:** Boot 4.0 / 4.1 ke saath Spring Cloud **2025.1.x**, aur Boot 4.2 ke saath **2026.0.x**. Galat jodi par app start hi nahi hoti.

### Step 3: `application.yml`

```yaml
server:
  port: 8080

spring:
  application:
    name: order-service

management:
  tracing:
    sampling:
      probability: 1.0
    export:
      zipkin:
        endpoint: http://localhost:9411/api/v2/spans
```

Inventory Service me `port: 8082` aur `name: inventory-service`, baaki same.

| Property                    | Matlab                                                                           |
| --------------------------- | -------------------------------------------------------------------------------- |
| `spring.application.name`   | Zipkin me service isi naam se dikhegi                                            |
| `sampling.probability: 1.0` | **100%** requests record. Default **0.1 (10%)** hai, isliye demo me `1.0` zaruri |
| `export.zipkin.endpoint`    | Spans kahan bhejne hain                                                          |

**Production me** sampling kam (jaise 0.1) rakhte hain, kyunki har request record karna mehnga hai.

### Step 4: HTTP client Spring ke builder se banao

Trace header tabhi lagta hai jab client **Spring Boot ke diye builder** se bana ho.

```java
// SAHI
@Bean
public RestClient restClient(RestClient.Builder builder) {
    return builder.baseUrl("http://localhost:8082").build();
}

// GALAT (trace toot jaayega)
@Bean
public RestClient restClient() {
    return RestClient.create("http://localhost:8082");
}
```

Galat tareeke me Inventory ka **alag trace** banega, Order wale se judega nahi.

### Step 5: Demo ka code

**Order Service:** `OrderServiceApplication.java` (apni `package` line rehne do)

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestClient;

@SpringBootApplication
public class OrderServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }

    @Bean
    RestClient restClient(RestClient.Builder builder) {
        return builder.baseUrl("http://localhost:8082").build();
    }
}

@RestController
class OrderController {

    private static final Logger log = LoggerFactory.getLogger(OrderController.class);

    private final RestClient restClient;

    OrderController(RestClient restClient) {
        this.restClient = restClient;
    }

    @GetMapping("/orders/check/{id}")
    public String check(@PathVariable("id") int id) {
        log.info("Order check: {}", id);
        return restClient.get()
                .uri("/inventory/{id}", id)
                .retrieve()
                .body(String.class);
    }
}
```

**Inventory Service:** `InventoryServiceApplication.java`

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
public class InventoryServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(InventoryServiceApplication.class, args);
    }
}

@RestController
class InventoryController {

    private static final Logger log = LoggerFactory.getLogger(InventoryController.class);

    private volatile long delayMs = 0;

    @PostMapping("/inventory/delay/{ms}")
    public String delay(@PathVariable("ms") long ms) {
        delayMs = ms;
        return "Delay set: " + ms + " ms";
    }

    @GetMapping("/inventory/{id}")
    public String stock(@PathVariable("id") int id) throws InterruptedException {
        log.info("Stock check: {}", id);
        Thread.sleep(delayMs);
        if (id == 99) {
            throw new IllegalStateException("Stock data kharab hai");
        }
        return "In stock";
    }
}
```

### Step 6: Logs me trace ID

Tracing lagte hi log ki line me `[traceId-spanId]` apne aap aa jata hai:

```text
INFO ... [order-service] [...] [6f3a9c8d2b1e4f60a1b2c3d4e5f60718-a1b2c3d4e5f60718] OrderController : Order check: 1
INFO ... [inventory-service] [...] [6f3a9c8d2b1e4f60a1b2c3d4e5f60718-b2c3d4e5f6071829] InventoryController : Stock check: 1
```

Dono me **Trace ID same**, **Span ID alag**. Isi se logs aur traces judte hain.

---

## 2.5 Demo

**Step 1:** Zipkin, Inventory Service aur Order Service chalao.

**Step 2:** Request bhejo.

```powershell
# Windows (PowerShell)
curl.exe http://localhost:8080/orders/check/1
```

```bash
# Mac / Linux
curl http://localhost:8080/orders/check/1
```

**Expected:** `In stock`

**Step 3:** `http://localhost:9411` kholo aur **Run Query** dabao.

| Kya dikhega          | Matlab                                                          |
| -------------------- | --------------------------------------------------------------- |
| Traces ki list       | Har request ek trace, uska total time                           |
| Trace par click      | 3 spans (Order ki request, Order ki call, Inventory ki request) |
| Har span ka duration | Kaunsa step kitna time leta hai                                 |
| Span ke tags         | URL, HTTP method, status                                        |
| **Dependencies tab** | Kaun si service kisko call karti hai                            |

**Na dikhe toh:** kuch second ruk kar dobara Run Query karo, phir sampling aur endpoint check karo.

**Step 4: Slow service dhundho**

```powershell
# Windows
curl.exe -X POST http://localhost:8082/inventory/delay/3000
curl.exe http://localhost:8080/orders/check/1
```

```bash
# Mac / Linux
curl -X POST http://localhost:8082/inventory/delay/3000
curl http://localhost:8080/orders/check/1
```

Zipkin me naya trace kholo. **Inventory ka span lagbhag 3 second** ka dikhega.

**Step 5: Error wala trace**

`/orders/check/99` hit karo (Windows me `curl.exe`).

**Expected:** response me 500 error, aur Zipkin me span **laal**, error ki jaankari ke saath.

**Step 6: Logs se jodo**

Zipkin se **Trace ID copy** karo aur dono consoles me (ya Grafana/Loki me) search karo. Us ek request ke saare logs mil jayenge.

---

## 2.6 Jaeger ke saath (OpenTelemetry wala raasta)

**Step 1:** Jaeger chalao.

```yaml
services:
  jaeger:
    image: cr.jaegertracing.io/jaegertracing/jaeger:2.23.0
    ports:
      - "16686:16686" # screen
      - "4318:4318" # OTLP (HTTP)
```

```bash
docker compose up -d
```

> Purana `jaegertracing/all-in-one` image Jaeger v1 ka hai, jiska support December 2025 me khatam ho gaya. v2 wala image use karo.

**Step 2:** `spring-boot-starter-zipkin` **hatao** aur ye lagao:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

**Step 3:** `management` wala hissa aise badlo:

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://localhost:4318/v1/traces
  otlp:
    metrics:
      export:
        enabled: false # ye starter metrics bhi bhejta hai, Jaeger sirf traces leta hai
```

**Step 4:** Dono services restart karo, request bhejo, `http://localhost:16686` kholo, service `order-service` chuno aur **Find Traces** dabao.

**Java code me kuch nahi badla.** Yahi fayda hai.

---

## 2.7 Dhyan rakhne wali baatein

| Baat                            | Explanation                                                      |
| ------------------------------- | ---------------------------------------------------------------- |
| **Har service me lagao**        | Ek me nahi lagi toh trace wahan toot jata hai                    |
| **Spring ke builders use karo** | `RestClient.Builder`, `RestTemplateBuilder`, `WebClient.Builder` |
| **Sampling**                    | Demo me 1.0, production me kam                                   |
| **Async code**                  | Naye thread me trace context apne aap nahi jata (neeche fix hai) |
| **Overhead**                    | Thoda latency aur data badhta hai                                |
| **Traces "kahan" batate hain**  | "Kyu" ke liye logs dekho                                         |
| **Secrets**                     | Password ya card details span/log me mat daalo                   |

### Async code ka fix

`@Async` use karte ho toh ye bean jodo (aur `@EnableAsync` on hona chahiye):

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.task.support.ContextPropagatingTaskDecorator;

@Configuration
class TracingAsyncConfig {

    @Bean
    ContextPropagatingTaskDecorator contextPropagatingTaskDecorator() {
        return new ContextPropagatingTaskDecorator();
    }
}
```

`CompletableFuture.supplyAsync(...)` me Spring ka executor do, warna context nahi jayega.

---

## Common errors / dikkatein

| Error / dikkat                                  | Wajah                                                       | Fix                                     |
| ----------------------------------------------- | ----------------------------------------------------------- | --------------------------------------- |
| Zipkin me koi trace nahi                        | Sampling 10% hai, ya endpoint galat                         | `probability: 1.0`, endpoint check karo |
| Purani property ka asar nahi                    | Boot 3 wala naam likha hai                                  | 2.3 ki table dekho                      |
| `No qualifying bean of type RestClient$Builder` | restclient starter nahi hai                                 | `spring-boot-starter-restclient` jodo   |
| Alag alag traces ban rahe                       | `RestClient.create()` ya `new RestTemplate()`               | Spring ka builder use karo              |
| Feign call par trace toot raha                  | `feign-micrometer` nahi hai                                 | Dependency jodo                         |
| `CompatibilityNotMetException`                  | Spring Cloud aur Boot version match nahi                    | Step 2 ka note dekho                    |
| Logs me trace ID nahi                           | Tracing starter nahi laga, ya Maven reload/restart nahi hua | Dependency check karke restart karo     |
| Jaeger me kuch nahi                             | 4318 port band ya endpoint me `/v1/traces` nahi             | Compose aur endpoint check karo         |

---

## Quick Revision

| Concept               | Ek line                                    |
| --------------------- | ------------------------------------------ |
| Distributed Tracing   | Ek request ko sab services me follow karna |
| Trace                 | Poora safar                                |
| Span                  | Ek timed step                              |
| Trace ID              | Poori request me same                      |
| Span ID               | Har span ka alag                           |
| Context propagation   | ID ko agli service tak bhejna              |
| `traceparent`         | ID le jane wala header                     |
| Sampling              | Kitni % requests record hongi              |
| Micrometer Tracing    | Spring Boot ka tracing hissa               |
| Brave / OpenTelemetry | Peeche wale tracer                         |
| OTLP                  | OpenTelemetry ka bhejne ka format          |
| Zipkin / Jaeger       | Traces dikhane wale tools                  |

---

## Agla step

Inventory ka delay `5000` karo. Pehle socho Zipkin me kaunse spans lambe honge, phir chala kar dekho.

# API Gateway: The Implementation: Notes

**Topics covered:**

1. Quick Recap
2. Setup Spring Cloud Gateway
3. Static Routing
4. Dynamic Routing With Eureka
5. Demo

---

## 1. Quick Recap

Pichle lecture me hum ne API Gateway ka **concept** padha tha.

| Point              | Ek line me                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| API Gateway        | Saari microservices ke aage ek **single entry point**                                            |
| Kaam               | Request ko sahi service tak bhejna (routing), aur auth, logging, rate limiting jaise common kaam |
| Client ko kya pata | Sirf Gateway ka address, services ke address nahi                                                |
| Route              | Ek rule: kaunsa path kis service ko jaayega                                                      |
| Predicate          | Route ki **shart** (jaise path match)                                                            |
| Filter             | Request/response pe kaam (header add, auth, logging)                                             |

Is lecture me hum **Spring Cloud Gateway** se isko banayenge.

```
Client ──► API Gateway (port 8080) ──► Inventory Service (8082)
                                  └──► Order Service (8081)
```

---

## 2. Setup Spring Cloud Gateway

**Spring Cloud Gateway** Spring ka apna API Gateway hai. Ye ek **alag Spring Boot project** hota hai, jo sirf Gateway ka kaam karta hai.

### Step 1: Naya Spring Boot project

Spring Initializr se naya project banao (`api-gateway`) aur ye dependencies lo:

| Dependency                  | Kyu                                                                 |
| --------------------------- | ------------------------------------------------------------------- |
| **Gateway**                 | Spring Cloud Gateway ke liye                                        |
| **Eureka Discovery Client** | Gateway ko Eureka se jodne ke liye (dynamic routing me kaam aayega) |

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

### Version ka dhyan rakho (important)

Spring Cloud ke naye versions (2025.0 aur uske baad) me Gateway ke naam badle hain. Tumhare project ke version ke hisaab se dono me se ek hoga:

|                   | Purane versions                | Naye versions (Spring Cloud 2025.0+)          |
| ----------------- | ------------------------------ | --------------------------------------------- |
| Starter           | `spring-cloud-starter-gateway` | `spring-cloud-starter-gateway-server-webflux` |
| Properties prefix | `spring.cloud.gateway.*`       | `spring.cloud.gateway.server.webflux.*`       |

Spring Initializr se dependency add karoge toh sahi starter apne aap aa jaata hai. **Properties ka prefix apne version ke hisaab se likhna**, ya lecture me jo teacher ne likha hai wahi use karo.

_(Is note ke examples me neeche purana prefix `spring.cloud.gateway` likha hai. Naye version me iski jagah `spring.cloud.gateway.server.webflux` lagana.)_

### Ek important point: `spring-boot-starter-web` mat lagana

Spring Cloud Gateway **reactive (WebFlux, Netty)** pe bana hai. Agar is project me `spring-boot-starter-web` (normal Spring MVC, Tomcat) bhi daal diya toh dono conflict karte hain aur application start nahi hoti. Gateway project me sirf upar ki do dependencies kaafi hain.

### Step 2: Main class

Koi special annotation nahi chahiye. Normal Spring Boot class:

```java
@SpringBootApplication
public class ApiGatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }
}
```

Eureka client dependency hone par ye apne aap Eureka se register ho jaata hai.

### Step 3: Basic `application.yml`

Gateway me routes likhne ke liye `application.yml` zyada readable hota hai (properties file me bhi ho sakta hai).

```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway
```

| Property                  | Matlab                                                             |
| ------------------------- | ------------------------------------------------------------------ |
| `server.port: 8080`       | Gateway is port pe chalega. **Client isi port pe request bhejega** |
| `spring.application.name` | Gateway ka naam (Eureka me isi naam se dikhega)                    |

### Gateway ke routes kaise likhte hain

Har route me 4 cheezein hoti hain:

| Field        | Matlab                                              |
| ------------ | --------------------------------------------------- |
| `id`         | Route ka unique naam                                |
| `uri`        | Request kahan bhejni hai (destination)              |
| `predicates` | Route tab lagega jab ye shart match ho (jaise path) |
| `filters`    | (Optional) request/response pe kaam                 |

Ye route likhne ka basic format:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: <route-ka-naam>
          uri: <destination>
          predicates:
            - Path=<path-pattern>
```

---

## 3. Static Routing

**Static routing** me hum route ki `uri` me **seedha fixed address** (`http://localhost:8082`) likhte hain.

### Example

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: inventory-route
          uri: http://localhost:8082
          predicates:
            - Path=/inventory/**

        - id: order-route
          uri: http://localhost:8081
          predicates:
            - Path=/orders/**
```

### Isko padho aise

| Part                         | Matlab                                                                                    |
| ---------------------------- | ----------------------------------------------------------------------------------------- |
| `id: inventory-route`        | Is route ka naam                                                                          |
| `uri: http://localhost:8082` | Request **yahan** forward hogi (fixed address)                                            |
| `Path=/inventory/**`         | Jab path `/inventory/` se shuru ho, tab ye route lagao. `**` ka matlab uske aage kuch bhi |

### Request ka flow

```
Client: GET http://localhost:8080/inventory/1
            │
            ▼
        API Gateway (8080)
            │  Path "/inventory/1" match hua "/inventory/**" se
            │  → inventory-route
            ▼
        http://localhost:8082/inventory/1
            │
            ▼
        Inventory Service
```

Gateway path ko **jaisa ka taisa** aage bhejta hai. Client ne `/inventory/1` bheja toh service ko bhi `/inventory/1` hi milta hai.

### Alag port ya path ka case (StripPrefix)

Agar client ke liye URL `/api/inventory/1` rakhna hai par service sirf `/inventory/1` samajhti hai, toh prefix hatana padta hai:

```yaml
- id: inventory-route
  uri: http://localhost:8082
  predicates:
    - Path=/api/inventory/**
  filters:
    - StripPrefix=1
```

`StripPrefix=1` path ke pehle 1 hisse (`/api`) ko hata deta hai. _(Filters ki detail aage ke lectures me aayegi.)_

### Java code se routes (alternative)

YAML ke bajaye Java me bhi routes likh sakte hain:

```java
@Configuration
public class GatewayConfig {

    @Bean
    public RouteLocator routes(RouteLocatorBuilder builder) {
        return builder.routes()
                .route("inventory-route", r -> r.path("/inventory/**")
                        .uri("http://localhost:8082"))
                .build();
    }
}
```

Dono tareeke same kaam karte hain. Zyada tar projects me YAML use hota hai.

### Static routing ki problem

Ye wahi purani problem hai jo hum ne Eureka se solve ki thi:

| Problem                                     | Explanation                                                           |
| ------------------------------------------- | --------------------------------------------------------------------- |
| **Hardcoded address**                       | `http://localhost:8082` code/config me likha hai                      |
| **Address badla toh config badalna padega** | Aur Gateway ko redeploy/restart karna padega                          |
| **Load balancing nahi**                     | Service ki kai copies hain, par Gateway sirf ek address ko bhejta hai |
| **Dead instance ko bhi request**            | Wo instance down ho toh bhi request wahin jaati hai                   |

Isliye real projects me static routing ki jagah **dynamic routing** use hoti hai.

---

## 4. Dynamic Routing With Eureka

**Dynamic routing** me hum `uri` me **fixed address ki jagah service ka naam** likhte hain. Gateway **Eureka se** us naam ka asli address leta hai.

### Kaise kaam karta hai

```
Gateway: "inventory-service ka address kya hai?"
      │
      ▼
Eureka (registry): [8082, 8083] (dono zinda)
      │
      ▼
Gateway: load balancing se ek chuna → request bheji
```

Ye wahi mechanism hai jo Feign ke saath padha tha (Eureka client ki local cache + Spring Cloud LoadBalancer).

### Zaruri cheezein

1. Gateway project me **Eureka Client dependency** (upar add ki).
2. Gateway ko Eureka ke baare me batana:

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

3. Baaki services (Inventory, Order) pehle se Eureka me registered hon.

### Tareeka 1: Route me `lb://` use karna (explicit)

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: inventory-route
          uri: lb://inventory-service
          predicates:
            - Path=/inventory/**

        - id: order-route
          uri: lb://order-service
          predicates:
            - Path=/orders/**
```

| Part                | Matlab                                                                     |
| ------------------- | -------------------------------------------------------------------------- |
| `lb://`             | **Load Balanced**. Is naam ko Eureka se resolve karo aur load balance karo |
| `inventory-service` | Wahi naam jo us service ke `spring.application.name` me hai                |

**Static vs Dynamic, bas ek line ka fark:**

```yaml
uri: http://localhost:8082        # static (fixed address)
uri: lb://inventory-service       # dynamic (naam se, Eureka ke through)
```

### Tareeka 2: Discovery Locator (automatic routes)

Har service ke liye alag route likhne ki jagah, Gateway Eureka me jitni services hain unke liye **apne aap routes bana sakta hai**:

```yaml
spring:
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true
          lower-case-service-id: true
```

Ab URL ka format ban jaata hai:

```
http://localhost:8080/<service-name>/<path>
```

Example: `http://localhost:8080/inventory-service/inventory/1`

|              | Explicit routes (`lb://`)            | Discovery locator               |
| ------------ | ------------------------------------ | ------------------------------- |
| Control      | Zyada (path aur filters khud decide) | Kam (service ke naam se auto)   |
| URL          | Clean (`/inventory/1`)               | Service ka naam URL me aata hai |
| Kab use karo | Real projects                        | Quick testing, demo             |

Real projects me aksar **explicit routes** (`lb://`) use hote hain, kyunki URL clean rehta hai aur control milta hai.

### Load balancing apne aap

Agar Inventory Service ki **2 copies** (8082, 8083) chal rahi hain, toh Gateway ki har request baari baari dono pe jaati hai (default round-robin).

```
Call 1 → Inventory 8082
Call 2 → Inventory 8083
Call 3 → Inventory 8082
```

### Static vs Dynamic routing

| Point                | Static Routing                      | Dynamic Routing (Eureka)     |
| -------------------- | ----------------------------------- | ---------------------------- |
| `uri`                | `http://localhost:8082`             | `lb://inventory-service`     |
| Address kahan se     | Config me fixed                     | Eureka se, runtime pe        |
| Address badla toh    | Config badalna padega               | Kuch nahi badalna            |
| Load balancing       | Nahi                                | Haan                         |
| Instance down ho toh | Request fail hoti hai               | Eureka list se hata deta hai |
| Eureka chahiye?      | Nahi                                | Haan                         |
| Kab use karo         | Chhota demo, external fixed service | Real microservices           |

---

## 5. Demo

### Demo ke steps

**Step 1: Eureka Server chalao**

- Port `8761`, dashboard `http://localhost:8761`

**Step 2: Inventory aur Order Service chalao**

- `inventory-service` (8082) aur `order-service` (8081)
- Dono Eureka dashboard me dikhni chahiye

**Step 3: API Gateway chalao**

- Port `8080`
- Dashboard me **API-GATEWAY** bhi dikhega

**Step 4: Static routing test karo**

- `uri: http://localhost:8082` wale route ke saath
- Postman: `GET http://localhost:8080/inventory/1`
- Response aaya, matlab Gateway ne request Inventory Service tak pahunchayi

**Step 5: Dynamic routing pe jao**

- `uri` ko `lb://inventory-service` kar do
- Gateway restart karo
- Wahi `GET http://localhost:8080/inventory/1` call karo. Ab bhi response aayega, par ab address Eureka se aa raha hai

**Step 6: Load balancing dekho (optional)**

- Inventory Service ki doosri copy alag port (8083) pe chalao
- Dashboard me INVENTORY-SERVICE ke saamne 2 instances dikhenge
- Baar baar call karo, aur logs me dekho ki request dono pe ja rahi hai

**Step 7: Static ki problem dekho (optional)**

- Static route me Inventory Service ka port badal do (jaise 9000)
- Static route toot jaayega (error aayega), jabki dynamic route me kuch nahi badalna padta

### Ab client ke liye kya badla

```
Pehle:  Client ──► localhost:8082/inventory/1     (service ka direct address)
                   localhost:8081/orders/1

Ab:     Client ──► localhost:8080/inventory/1     (sirf Gateway ka address)
                   localhost:8080/orders/1
```

Client ko ab sirf **ek address (8080)** pata hona chahiye.

### Common errors

| Error                                                   | Wajah / Fix                                                                                                                               |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Application start nahi hoti                             | Gateway project me `spring-boot-starter-web` hai. Hata do (Gateway WebFlux pe chalta hai)                                                 |
| **404 Not Found**                                       | Path predicate match nahi hua, ya service me wo path hai hi nahi. `Path=/inventory/**` check karo                                         |
| **503 Service Unavailable** (`Unable to find instance`) | Service ka naam galat hai, ya wo Eureka me register nahi hui, ya abhi registry cache update nahi hui. Thoda wait karo aur naam check karo |
| `lb://` kaam nahi karta                                 | Eureka client dependency (aur load balancer) missing hai                                                                                  |
| Route lagta hi nahi                                     | Properties ka prefix galat hai (purana `spring.cloud.gateway` vs naya `spring.cloud.gateway.server.webflux`)                              |
| Dashboard me Gateway nahi dikhta                        | Eureka client dependency ya `defaultZone` setting check karo                                                                              |

### Kuch dhyan rakhne wali baatein

| Baat                                    | Explanation                                                                     |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| **Order yaad rakho**                    | Pehle Eureka, phir services, phir Gateway                                       |
| **Service ka naam same**                | `lb://` me wahi naam jo `spring.application.name` me hai                        |
| **Gateway Eureka se register hota hai** | Par client Gateway ko seedha port se hi call karta hai                          |
| **Registration me time**                | Service start hone ke baad Gateway ko pata chalne me kuch second lag sakte hain |

### Ab hum kahan hain

```
Client ──► API Gateway ──► (Eureka se address) ──► Services
```

Ab ek hi entry point hai aur services ke address hardcoded nahi hain. Filters (auth, logging, rate limiting) aur resilience (circuit breaker) aage ke lectures me aayenge.

---

## Quick Revision (ek line me)

| Topic                     | Ek line me                                                                   |
| ------------------------- | ---------------------------------------------------------------------------- |
| Spring Cloud Gateway      | Spring ka API Gateway, alag Spring Boot project, WebFlux (Netty) pe bana hai |
| Dependency                | Gateway starter + Eureka client (naye versions me starter ka naam alag)      |
| `spring-boot-starter-web` | Gateway project me **mat** lagana (conflict)                                 |
| Route ke 4 hisse          | `id`, `uri`, `predicates`, `filters`                                         |
| Predicate                 | Route ki shart, jaise `Path=/inventory/**`                                   |
| Static routing            | `uri: http://localhost:8082`, fixed address                                  |
| Static ki problem         | Address hardcoded, load balancing nahi, address badla toh config badlo       |
| Dynamic routing           | `uri: lb://inventory-service`, naam se, Eureka ke through                    |
| `lb://`                   | Load balanced, naam ko Eureka se resolve karta hai                           |
| Discovery locator         | Eureka ki saari services ke liye auto routes (testing ke liye)               |
| `StripPrefix`             | Path ka pehla hissa hata ke aage bhejna                                      |
| Client ke liye            | Ab sirf Gateway ka ek address (8080)                                         |
| Order                     | Eureka → services → Gateway                                                  |

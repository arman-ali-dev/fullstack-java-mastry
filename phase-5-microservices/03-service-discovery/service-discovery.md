# Service Discovery In Microservices: Notes

**Topics covered:**

1. The Problem With Microservice Communication
2. What Is Service Discovery?
3. Setup Eureka Server
4. Register & Discover Microservices On Eureka
5. Demo

---

## 1. The Problem With Microservice Communication

Pichle lectures me hum ne RestTemplate, RestClient aur Feign se ek service se doosri service ko call kiya. Har jagah ek cheez common thi:

```java
@FeignClient(name = "inventory-service", url = "http://localhost:8082")
```

Ya RestClient me:

```java
builder.baseUrl("http://localhost:8082")
```

**Yahan service ka address (URL) code me hardcode hai.** Ye local testing me chalta hai, par real microservices me ye bahut badi problem hai.

### Problem 1: Address badalta rehta hai

Real environment (cloud, Docker, Kubernetes) me services ka IP aur port **fixed nahi** hota.

- Service restart hui toh naya IP mil sakta hai.
- Naye server pe deploy hui toh address badal gaya.
- Dev, test, prod me address alag-alag.

Har baar address badla toh **code badalna aur redeploy** karna padega.

### Problem 2: Ek service ki kai copies (instances)

Load zyada hone par hum ek service ki **kai copies** chalate hain.

```
Inventory Service  →  Instance 1: 192.168.1.10:8082
                      Instance 2: 192.168.1.11:8082
                      Instance 3: 192.168.1.12:8082
```

Order Service ko kaise pata ki **kaunsi copy** ko call karna hai? Ek hi URL code me likhne se sirf ek copy pe load jaayega, baaki bekaar.

### Problem 3: Instances aate-jaate rehte hain

Auto-scaling me copies **apne aap badhti aur ghat-ti** hain. Koi copy crash ho sakti hai. Hardcoded URL ko ye pata nahi chalta ki kaun si copy abhi zinda hai.

### Problem 4: Manual management mushkil

100 services aur har ek ki kai copies ho toh unke addresses ek file me manually maintain karna **lagbhag namumkin** hai.

### Problems ek table me

| Problem           | Nuksaan                                   |
| ----------------- | ----------------------------------------- |
| Hardcoded URL     | Address badla toh code badalna padega     |
| Kai instances     | Pata nahi kis copy ko call karna hai      |
| Dynamic instances | Mari hui copy ko bhi request ja sakti hai |
| Manual list       | Bade system me manage karna mushkil       |

**Zarurat:** Ek aisa system jo **jaane ki kaun si service kahan chal rahi hai**, apne aap.

---

## 2. What Is Service Discovery?

**Service Discovery** ek mechanism hai jisme services apna address ek **central registry** me **register** karti hain, aur doosri services us registry se **address dhundh** (discover) leti hain.

### Real life example

**Phonebook (ya Google Maps):** Kisi ka number yaad nahi rakhte. Naam se phonebook me dhundhte hain. Agar number badla toh phonebook update ho jaati hai, humara kaam wahi rehta hai.

Waise hi: URL yaad nahi rakhna, **service ka naam** (`inventory-service`) kaafi hai.

### Teen main players

| Player               | Kaam                                                                     |
| -------------------- | ------------------------------------------------------------------------ |
| **Service Registry** | Central jagah jahan saari services ka address likha hota hai (phonebook) |
| **Service Provider** | Wo service jo khud ko registry me register karti hai (Inventory Service) |
| **Service Consumer** | Wo service jo registry se address leke call karti hai (Order Service)    |

### Flow

```
                  ┌────────────────────┐
                  │  Service Registry  │
                  │      (Eureka)      │
                  └──────┬──────▲──────┘
                         │      │
   2. "inventory-service │      │ 1. "Main inventory-service hu,
       kahan hai?"       │      │     mera address ye hai"
                         │      │     (register)
                         ▼      │
┌────────────────┐   3. Address mila   ┌──────────────────────┐
│ Order Service  │ ──────────────────► │  Inventory Service   │
│  (consumer)    │   4. Call bheji     │     (provider)       │
└────────────────┘                     └──────────────────────┘
```

**Steps:**

1. Inventory Service start hoti hai aur registry me **apna naam aur address register** karti hai.
2. Order Service ko Inventory Service chahiye. Wo registry se poochti hai: _"inventory-service kahan hai?"_
3. Registry address deti hai.
4. Order Service us address pe call karti hai.

### Kaun kaun sa pattern hota hai

| Pattern                   | Matlab                                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Client-side discovery** | Client (Order Service) khud registry se poochta hai aur decide karta hai kis copy ko call karna hai. **Eureka isi tarah kaam karta hai** |
| **Server-side discovery** | Beech me ek load balancer hota hai jo registry se poochta hai aur request aage bhejta hai (jaise Kubernetes)                             |

### Service Discovery ke faayde

| Faayda                   | Explanation                                          |
| ------------------------ | ---------------------------------------------------- |
| **Hardcoded URL khatam** | Sirf service ka naam use hota hai                    |
| **Dynamic address**      | Address badla toh registry update, code nahi badalna |
| **Load balancing**       | Kai copies me se request baant sakte hain            |
| **Fault tolerance**      | Jo copy down hai usko list se hata dete hain         |
| **Easy scaling**         | Nayi copy start ki, wo apne aap register ho gayi     |

### Service Discovery ke tools

| Tool       | Detail                                                                        |
| ---------- | ----------------------------------------------------------------------------- |
| **Eureka** | Netflix ka banaya, Spring Cloud ke saath sabse common. **Is lecture me yahi** |
| Consul     | HashiCorp ka                                                                  |
| Zookeeper  | Apache ka                                                                     |
| Kubernetes | Apna built-in service discovery                                               |

---

## 3. Setup Eureka Server

**Eureka Server** hi hamara **service registry** hai. Ye ek **alag Spring Boot project** hota hai (Order aur Inventory Service se alag), jo sirf registry ka kaam karta hai. Isme koi controller ya business logic nahi likhna.

### Step 1: Spring Initializr se naya project banao

Browser me `start.spring.io` kholo aur ye settings bharo:

| Field               | Kya daalna hai                                      |
| ------------------- | --------------------------------------------------- |
| Project             | Maven                                               |
| Language            | Java                                                |
| Spring Boot version | Latest **stable** version (SNAPSHOT ya RC mat lena) |
| Group               | `com.coderarmy` (ya tumhara apna)                   |
| Artifact / Name     | `eureka-server`                                     |
| Packaging           | Jar                                                 |
| Java                | Jo tumhare system me installed hai (jaise 17 ya 21) |

**Dependency add karo:** "ADD DEPENDENCIES" pe click karke search karo **"Eureka Server"** (ye _Spring Cloud Discovery_ ke andar aata hai) aur select karo.

Phir **GENERATE** pe click karo. Ek zip file download hogi.

### Step 2: Project ko IDE me kholo

1. Zip ko extract karo.
2. IntelliJ / Eclipse / VS Code me **Open as Maven project** karo.
3. Maven ko dependencies download karne do (pehli baar thoda time lagta hai).

### Step 3: `pom.xml` check karo

Initializr ne ye apne aap daal diya hoga. Bas dekh lo:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

Aur neeche Spring Cloud ka BOM (version management):

```xml
<properties>
    <spring-cloud.version>...</spring-cloud.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**Ye BOM kyu?** Spring Cloud ka version Spring Boot ke version ke saath compatible hona chahiye. BOM ye version management karta hai. Isse manually mat badalna.

### Step 4: Main class pe `@EnableEurekaServer` lagao

Initializr ne ek main class banayi hogi (`EurekaServerApplication`). Usme sirf ek annotation add karna hai:

```java
package com.coderarmy.eurekaserver;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

**`@EnableEurekaServer`** is application ko Eureka registry bana deta hai. Bas itna hi code is project me likhna hai.

### Step 5: `application.properties` me settings

`src/main/resources/application.properties` kholo aur ye likho:

```properties
spring.application.name=eureka-server
server.port=8761

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

| Property                     | Matlab                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| `spring.application.name`    | Is application ka naam                                                                      |
| `server.port=8761`           | Eureka ka standard (default) port                                                           |
| `register-with-eureka=false` | Eureka server **khud ko register nahi karega** (wo to registry hi hai)                      |
| `fetch-registry=false`       | Eureka server **doosri registry se list nahi layega** (single server setup me zarurat nahi) |

Ye dono `false` isliye, kyunki by default Eureka Server bhi ek "client" ki tarah behave karta hai aur khud ko dhundhne ki koshish karta hai, jisse console me connection errors aate hain.

### Step 6: Eureka Server ko run karo

- **IDE se:** `EurekaServerApplication` ko Run karo.
- **Command line se:** project folder me `mvn spring-boot:run`

Console me ye dikhna chahiye (ya isse milta julta):

```
Tomcat started on port 8761
Started EurekaServerApplication in ... seconds
```

### Step 7: Dashboard dekhna

Browser me kholo:

```
http://localhost:8761
```

Eureka ka **dashboard** dikhega. Abhi **"Instances currently registered with Eureka"** me kuch nahi dikhega (ya "No instances available"), kyunki koi service register nahi hui. **Ye bilkul sahi hai.** Matlab Eureka Server sahi chal raha hai.

### Folder structure (final)

```
eureka-server/
├── pom.xml
└── src/main/
    ├── java/com/coderarmy/eurekaserver/
    │   └── EurekaServerApplication.java     ← @EnableEurekaServer yahan
    └── resources/
        └── application.properties            ← port aur 2 eureka properties
```

### Agar dikkat aaye toh

| Problem                                       | Wajah / Fix                                                                                 |
| --------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Dashboard nahi khul raha (404)                | `@EnableEurekaServer` lagana bhool gaye                                                     |
| `Port 8761 already in use`                    | Pehle se koi aur app us port pe chal rahi hai. Use band karo ya port badlo                  |
| Console me connection refused errors          | `register-with-eureka` aur `fetch-registry` ko `false` nahi kiya                            |
| Application start nahi ho rahi, version error | Spring Cloud aur Spring Boot ka version compatible nahi. Initializr se dobara generate karo |
| Dependencies download nahi ho rahe            | Internet check karo, Maven reload karo                                                      |

**Order yaad rakho:** Hamesha **sabse pehle Eureka Server chalao**, phir baaki services.

---

## 4. Register & Discover Microservices On Eureka

Ab hum Inventory Service aur Order Service ko Eureka se jodte hain.

### Part A: Service ko register karna (Inventory Service)

**Step 1: Dependency (Eureka Discovery Client)**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**Step 2: `application.properties`**

```properties
spring.application.name=inventory-service
server.port=8082

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
```

| Property                                | Matlab                                                                |
| --------------------------------------- | --------------------------------------------------------------------- |
| `spring.application.name`               | **Service ka naam**, jis naam se wo registry me dikhegi. Bahut zaruri |
| `eureka.client.service-url.defaultZone` | Eureka Server ka address, jahan register hona hai                     |

**`@EnableDiscoveryClient`:** Purane versions me main class pe ye annotation lagana padta tha. Naye Spring Cloud versions me dependency hone par ye **apne aap** ho jaata hai, par lagana bhi theek hai.

Bas itna. Service start hote hi **apne aap Eureka me register ho jaati hai.**

### Part B: Registration ke baad kya hota hai

```
Inventory Service start
      │
      ├── Eureka ko apna naam + IP + port bhejti hai (register)
      │
      ├── Har 30 second me "main zinda hu" ka signal bhejti hai (heartbeat)
      │
      └── Band hone par registry se hat jaati hai (ya heartbeat band hone par
          kuch der baad Eureka use hata deta hai)
```

| Concept            | Matlab                                                                               |
| ------------------ | ------------------------------------------------------------------------------------ |
| **Registration**   | Service start hone par apna address registry ko batana                               |
| **Heartbeat**      | Regular signal (default 30 sec) ki "main abhi zinda hu"                              |
| **Eviction**       | Heartbeat na aaye toh Eureka us instance ko list se hata deta hai                    |
| **Registry fetch** | Clients registry ki list ko apne paas cache karte hain aur regular update karte hain |

### Part C: Service ko discover karna (Order Service)

Order Service bhi **Eureka Client** hai. Wahi dependency aur properties lagani hain.

```properties
spring.application.name=order-service
server.port=8081

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
```

Ab Inventory Service ko call karne ka tareeka badal jaata hai. **URL hata do, sirf naam use karo.**

#### Feign ke saath (sabse aasaan)

**Pehle (hardcoded URL):**

```java
@FeignClient(name = "inventory-service", url = "http://localhost:8082")
public interface InventoryClient { ... }
```

**Ab (sirf naam):**

```java
@FeignClient(name = "inventory-service")
public interface InventoryClient {

    @GetMapping("/inventory/{id}")
    ProductDTO getProduct(@PathVariable("id") Long id);
}
```

`url` hata diya. Feign `name` ("inventory-service") ko Eureka me dhundhta hai, address leta hai aur call karta hai.

#### RestClient ke saath

Naam se call karne ke liye RestClient ko **load balanced** banana padta hai:

```java
@Bean
@LoadBalanced
public RestClient.Builder restClientBuilder() {
    return RestClient.builder();
}
```

Phir URL me **service ka naam** likhte hain:

```java
restClient.get()
        .uri("http://inventory-service/inventory/{id}", id)
        .retrieve()
        .body(ProductDTO.class);
```

`inventory-service` yahan host ki jagah **service ka naam** hai. `@LoadBalanced` ise Eureka se asli address me badal deta hai.

#### RestTemplate ke saath (purana)

```java
@Bean
@LoadBalanced
public RestTemplate restTemplate() {
    return new RestTemplate();
}

restTemplate.getForObject("http://inventory-service/inventory/1", ProductDTO.class);
```

#### `DiscoveryClient` (manual tareeka, kam use hota hai)

```java
@Autowired
private DiscoveryClient discoveryClient;

List<ServiceInstance> instances = discoveryClient.getInstances("inventory-service");
```

Isse registry ke saare instances ki list mil jaati hai.

### Load balancing apne aap

Agar Inventory Service ki **kai copies** register hain, toh Order Service ki har call kisi ek copy pe jaati hai. Default me **round-robin** (baari baari) hota hai.

```
Call 1 → Inventory Instance 1 (8082)
Call 2 → Inventory Instance 2 (8083)
Call 3 → Inventory Instance 1 (8082)
...
```

Ye **client-side load balancing** hai, aur Spring Cloud LoadBalancer ye karta hai.

### Discovery ka poora flow

```
Order Service: inventoryClient.getProduct(1)
      │
      ▼
Feign: "inventory-service" ka address kya hai?
      │
      ▼
Eureka (registry): [8082, 8083] dono zinda hain
      │
      ▼
Load balancer: ek chuna (jaise 8083)
      │
      ▼
GET http://localhost:8083/inventory/1
      │
      ▼
Response → Order Service
```

---

## 5. Demo

### Demo me kya hota hai (step by step)

**Step 1: Eureka Server chalao**

- Port `8761`
- Dashboard: `http://localhost:8761`
- Abhi koi instance nahi dikhega.

**Step 2: Inventory Service chalao**

- `spring.application.name=inventory-service`, port `8082`
- Dashboard refresh karo → **INVENTORY-SERVICE** list me dikhegi.

**Step 3: Order Service chalao**

- `spring.application.name=order-service`, port `8081`
- Dashboard me **ORDER-SERVICE** bhi dikhegi.

**Step 4: Order Service se Inventory ko call karo (naam se)**

- Feign client me `url` nahi hai, sirf `name = "inventory-service"`.
- Postman: `GET http://localhost:8081/orders/check/1`
- Response aayega, matlab **naam se address dhundh ke call successful hui.**

**Step 5: Load balancing dekhna (optional)**

- Inventory Service ki **doosri copy** alag port pe chalao (jaise `8083`).
- Dashboard me INVENTORY-SERVICE ke saamne **2 instances** dikhenge.
- Baar baar call karo, aur dekho ki request baari baari dono instances pe ja rahi hai (logs ya response me instance ka port dikha ke).

**Step 6: Failure dekhna (optional)**

- Ek Inventory instance band kar do.
- Thodi der baad Eureka use list se hata dega, aur calls sirf bachi hui copy pe jaayengi.

### Dashboard me kya dikhta hai

| Section                            | Matlab                                                     |
| ---------------------------------- | ---------------------------------------------------------- |
| **Instances currently registered** | Kaun kaun si services (naam, status, port) registered hain |
| **Status UP**                      | Service zinda hai                                          |
| **General info**                   | Eureka server ki jaankari                                  |

### Demo me dhyan rakhne wali baatein

| Baat                                     | Explanation                                                                                                                                  |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pehle Eureka Server chalao**           | Warna services register nahi ho paayengi, aur errors aayenge                                                                                 |
| **Service ka naam same hona chahiye**    | `spring.application.name` aur Feign me `name` match hona chahiye (case-insensitive, par same rakho)                                          |
| **Registration me thoda time lagta hai** | Service start hone ke baad dashboard me aane me kuch second lag sakte hain                                                                   |
| **Pehli call fail ho sakti hai**         | Registry cache update hone me time lagta hai, thodi der baad try karo                                                                        |
| **Dashboard me warning**                 | Local testing me "emergency / self-preservation" jaisa warning aa sakta hai. Ye Eureka ka protection mode hai, demo me ignore kar sakte hain |
| **Alag ports**                           | Ek hi machine pe kai copies chalani hain toh alag ports chahiye                                                                              |

### Is lecture ke baad hum kahan hain

```
Pehle:   Order Service ──(hardcoded URL)──► Inventory Service
Ab:      Order Service ──(sirf naam)──► Eureka se address ──► Inventory Service
```

Hardcoded URL ki problem **solve ho gayi.**

### Ab bhi jo bacha hai

Eureka registry ko batata hai ki service **kahan hai**, par ye nahi batata ki service **slow ya fail** ho toh kya karna hai. Iske liye **Circuit Breaker (Resilience4j)** aayega. Aur saari services ka ek hi entry point chahiye toh **API Gateway** aayega.

---

## Quick Revision (ek line me)

| Topic                              | Ek line me                                                                                           |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Problem                            | Hardcoded URL, address badalta hai, kai instances, dynamic scaling                                   |
| Service Discovery                  | Services apna address registry me register karti hain, doosri services naam se address dhundhti hain |
| Service Registry                   | Central "phonebook" jahan saare addresses hote hain                                                  |
| Provider / Consumer                | Provider khud register karta hai, Consumer registry se address leta hai                              |
| Eureka Server                      | Registry ka kaam karne wala alag Spring Boot app, `@EnableEurekaServer`, port `8761`                 |
| Server ki 2 properties             | `register-with-eureka=false` aur `fetch-registry=false`                                              |
| Eureka Client                      | `spring-cloud-starter-netflix-eureka-client` + `spring.application.name` + `defaultZone`             |
| Registration                       | Service start hote hi apne aap register hoti hai                                                     |
| Heartbeat                          | Har 30 sec me "main zinda hu" ka signal                                                              |
| Feign ke saath                     | `url` hata do, sirf `name` rakho                                                                     |
| RestClient / RestTemplate ke saath | `@LoadBalanced` + URL me service ka naam                                                             |
| Load balancing                     | Kai instances me baari baari request (round-robin)                                                   |
| Dashboard                          | `http://localhost:8761`, registered services dikhata hai                                             |

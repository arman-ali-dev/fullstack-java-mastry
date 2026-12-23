# Metrics and Monitoring: Simple Notes

Pichhli file me humne dekha tha ki **Metrics** wo numbers hain jo batate hain "kitna" (kitni requests, kitne errors, kitna time). Is file me hum ye sikhenge ki apni Spring Boot app ke metrics **nikaalte kaise hain, jama kaise karte hain, aur graph me kaise dekhte hain.**

**Is file me kya hai:**

1. Problem: app chal rahi hai, par andar kaisi hai?
2. Monitoring kya hai
3. Chaar tools, ek ek karke (Actuator, Micrometer, Prometheus, Grafana)
4. Metrics ke types
5. Demo: khud chalake dekho
6. Alerts ka idea
7. Dhyan rakhne wali baatein
8. Quick Revision

---

## 1. Problem: app chal rahi hai, par andar kaisi hai?

Tumne apni Order Service deploy kar di. Wo chal rahi hai. Par tumhe in sawaalon ka jawab nahi pata:

- Abhi kitni requests aa rahi hain?
- Response dene me kitna time lag raha hai? Kal se zyada toh nahi?
- Kitne requests fail ho rahe hain?
- Memory dheere dheere bhar to nahi rahi?
- Database ke connections khatam toh nahi ho rahe?

Jab tak koi user complain nahi karta, tumhe pata hi nahi chalta ki kuch gadbad hai.

### Ek smartwatch ka example

Smartwatch pehen ke dekho. Wo tumhari body ke numbers lagatar naapti rehti hai:

- Heart rate
- Steps
- Neend ke ghante

Ye numbers phone ke app me **graph** ban ke dikhte hain, toh tum ek nazar me dekh lete ho ki pichhle hafte kaisa raha. Aur heart rate bahut badh jaaye toh watch **khud alert** bhejti hai.

Tumhari application ko bhi aisi hi "watch" chahiye, jo uske numbers naapti rahe, unhe graph me dikhaye, aur kuch gadbad ho toh alert bheje.

**Is poore kaam ka naam hai: Monitoring.**

(Smartwatch sirf samjhane ke liye tha. Aage hum sirf "Monitoring" aur "Metrics" bolenge.)

---

## 2. Monitoring kya hai

> **Monitoring** matlab application ke **Metrics** ko lagatar dekhte rehna, graph me dikhana, aur kuch gadbad ho toh alert dena.

Isme teen kaam hote hain:

```
Kaam 1:  Metrics NIKALNA     →  App ke andar se numbers nikalna
Kaam 2:  Metrics JAMA KARNA  →  Un numbers ko time ke saath save karna
Kaam 3:  Metrics DIKHANA     →  Graph banana, aur alert dena
```

Teeno kaam ke liye alag tool hain.

### Ek nazar me poora flow

```
Spring Boot App          Prometheus               Grafana
(metrics nikalti hai)    (metrics jama karta hai) (graph dikhata hai)

      ◄──── har 15 second me metrics le jaata hai ────┐
                                                       │
                         Grafana is jama data se ──────┘ graph banata hai
```

Ab ek ek tool ko samjhte hain.

---

## 3. Chaar tools, ek ek karke

### 3.1 Spring Boot Actuator: app ke andar ke numbers bahar dikhata hai

Pehle sawaal: app ke andar ke numbers (memory, requests) hum bahar kaise dekhenge?

**Actuator** Spring Boot ka ek hissa hai. Isko lagate hi app me kuch **khaas web addresses** ban jaate hain, jahan app apni haalat dikhati hai.

Jaise:

| Address                             | Kya dikhata hai                   |
| ----------------------------------- | --------------------------------- |
| `/actuator/health`                  | App theek hai ya nahi             |
| `/actuator/metrics`                 | Saare metrics ki list             |
| `/actuator/metrics/jvm.memory.used` | Ek metric ki value (yahan memory) |

Ye sirf browser me khol ke dekh sakte ho. Abhi graph nahi hai, bas numbers.

### 3.2 Micrometer: metrics banane wali library

Actuator ke andar ek library hoti hai jiska naam **Micrometer** hai. Ye wahi hai jo app ke andar **metrics banati hai** (memory kitni use hui, kitni requests aayi, kitna time laga).

Tumhe iske baare me bahut kuch nahi karna. Bas itna jaano ki Actuator ke metrics Micrometer se aate hain. Aur ye metrics ko alag alag tools ko dene ka tareeka bhi deti hai (jaise Prometheus ko).

Spring Boot ye **bahut saare metrics apne aap** bana deta hai:

| Metric ka naam                       | Kya batata hai                                 |
| ------------------------------------ | ---------------------------------------------- |
| `http_server_requests_seconds_count` | Kitni requests aayi                            |
| `http_server_requests_seconds_sum`   | In requests me kul kitna time laga             |
| `jvm_memory_used_bytes`              | Java ne kitni memory use ki                    |
| `system_cpu_usage`                   | CPU kitna use ho raha hai                      |
| `process_uptime_seconds`             | App kitni der se chal rahi hai                 |
| `hikaricp_connections_active`        | Database ke kitne connections abhi use me hain |

### 3.3 Prometheus: metrics jama karne wala

Ab problem: Actuator sirf **abhi ka** number dikhata hai. "10 minute pehle kya tha?" ye nahi batata.

**Prometheus** is kaam ke liye hai. Wo **har 15 second me tumhari app se metrics le jaata hai** aur time ke saath save kar leta hai.

```
10:00:00   requests = 100
10:00:15   requests = 108
10:00:30   requests = 120
10:00:45   requests = 125
```

Isse hum baad me dekh sakte hain ki "kal subah 10 baje kya haal tha".

**Ek zaruri baat:** Prometheus khud app ke paas jaake metrics **kheenchta (pull karta)** hai. App ko kuch bhejna nahi padta. Isliye Prometheus ko app ka address batana padta hai (config file me).

Prometheus metrics ko Prometheus ke apne format me padhta hai. Is format ke liye ek chhoti library lagti hai: `micrometer-registry-prometheus`. Usse app me ek naya address banta hai: `/actuator/prometheus`.

### 3.4 Grafana: graph dikhane wala

Prometheus numbers rakhta hai, par uski apni screen bahut simple hai. Achhe graphs aur dashboard ke liye **Grafana** use hota hai.

```
Grafana ──► Prometheus se poochta hai: "pichhle 1 ghante ki requests dikhao"
        ◄── Prometheus numbers deta hai
Grafana  ──► unka graph banata hai
```

**Prometheus aur Grafana ka seedha fark:**

| Tool       | Kaam                                   |
| ---------- | -------------------------------------- |
| Prometheus | Metrics ko **rakhta** hai              |
| Grafana    | Un metrics ko **graph me dikhata** hai |

Jaise Excel ka data aur uska chart. Data kahin aur hai, chart alag se bana hai.

### Ab teeno ko ek saath dekho

```
┌──────────────────────┐
│ Spring Boot App      │
│  Actuator + Micrometer│   metrics banata aur /actuator/prometheus par dikhata hai
└──────────┬───────────┘
           │  har 15 sec me
           ▼
┌──────────────────────┐
│ Prometheus           │   metrics ko jama karta hai
└──────────┬───────────┘
           │  query
           ▼
┌──────────────────────┐
│ Grafana              │   graph aur dashboard
└──────────────────────┘
```

---

## 4. Metrics ke types

Sab metrics ek jaise nahi hote. Teen main type hain.

### Counter: sirf badhta hai

Gaadi ke odometer jaisa. Wo sirf aage badhta hai, kabhi ghat-ta nahi.

Example: kul requests, kul errors.

### Gauge: upar neeche hota hai

Petrol ke meter jaisa. Kabhi badhta hai, kabhi ghat-ta hai.

Example: abhi kitni memory use ho rahi hai, abhi kitne threads chal rahe hain.

### Timer: kaam me kitna time laga

Example: ek request ko poora hone me kitna time laga.

(Odometer aur petrol meter sirf samjhane ke liye the. Aage hum Counter aur Gauge bolenge.)

### Counter ko seedha mat dekho: `rate()` use karo

Counter sirf badhta rehta hai, toh uska raw number (jaise 15,230 requests) kaam ka nahi hota. Hume jaanna hota hai **"abhi per second kitni requests aa rahi hain"**.

Iske liye Prometheus me `rate()` use hota hai:

```
rate(http_server_requests_seconds_count[1m])
```

Matlab: pichhle 1 minute me per second kitni requests aayi.

---

## 5. Demo: khud chalake dekho

Hum 4 chhote parts me karenge. Har part ke baad kuch dikhega, toh pata chalta rahega ki sahi ja rahe ho.

(Maan lo tumhari Spring Boot app `8080` port pe chal rahi hai. Alag ho toh apna port likhna.)

### Part 1: Sirf Actuator lagao

`pom.xml` me:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

`application.yml` me:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics
```

**Dekho:** App chalao aur browser me kholo:

```
http://localhost:8080/actuator/metrics
http://localhost:8080/actuator/metrics/jvm.memory.used
http://localhost:8080/actuator/metrics/http.server.requests
```

Pehle address pe metrics ke naamon ki list dikhegi. Doosre pe memory ka number. Matlab Actuator kaam kar raha hai.

### Part 2: Prometheus ke format me metrics dikhao

`pom.xml` me ek aur dependency:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

`application.yml` ko ye banao:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics, prometheus
  metrics:
    tags:
      application: ${spring.application.name}
```

Do cheezein badli:

- `prometheus` ko expose kiya (ek naya address banega).
- Har metric ke saath app ka naam lagne lagega (`application` tag). Isse baad me Grafana me alag alag services ke metrics alag dikhenge.

(App ke `application.yml` me `spring.application.name` set hona chahiye.)

**Dekho:** App restart karo aur kholo:

```
http://localhost:8080/actuator/prometheus
```

Bahut saari lines ka text dikhega, jaise:

```
http_server_requests_seconds_count{application="order-service",method="GET",status="200",uri="/orders/check/{id}"} 15.0
jvm_memory_used_bytes{application="order-service",area="heap"} 1.2E8
```

Ye wahi metrics hain, bas Prometheus ke padhne ke format me.

### Part 3: Prometheus ko Docker se chalao

Ek folder me `prometheus.yml` naam ki file banao:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "order-service"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["host.docker.internal:8080"]
```

Is file me bas itna bola gaya hai: "Har 15 second me `localhost:8080` ke `/actuator/prometheus` se metrics le aao."

`host.docker.internal` ka matlab: tumhari apni machine (jahan Spring Boot app chal rahi hai). Docker ke andar se tumhari machine ko aise bulate hain. (Linux par compose me `extra_hosts: ["host.docker.internal:host-gateway"]` bhi lagana padta hai.)

Ab usi folder me `docker-compose.yml`:

```yaml
services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
```

Ye Prometheus aur Grafana dono ko ek saath chalayega. Chalao:

```
docker compose up -d
```

**Dekho (1): Prometheus apni app tak pahuncha ya nahi?**

Browser me kholo: `http://localhost:9090/targets`

Tumhari `order-service` ke saamne **UP** likha hona chahiye. Agar **DOWN** hai toh address ya port galat hai.

**Dekho (2): Prometheus me ek query chalao**

`http://localhost:9090` kholo, upar **Graph** tab me ye likhke **Execute** dabao:

| Query                                          | Kya dikhayega                     |
| ---------------------------------------------- | --------------------------------- |
| `up`                                           | 1 matlab app zinda, 0 matlab band |
| `jvm_memory_used_bytes`                        | Memory ki value                   |
| `http_server_requests_seconds_count`           | Kul requests                      |
| `rate(http_server_requests_seconds_count[1m])` | Per second requests               |

Apni app ko browser/Postman se 10-20 baar hit karo, phir `rate(...)` wali query dobara chalao. Number badhta dikhega.

### Part 4: Grafana me graph banao

**Step 1: Grafana kholo**

`http://localhost:3000`. Pehli baar username `admin`, password `admin`. Wo naya password maangega, badal lo.

**Step 2: Prometheus ko data source banao**

1. Left menu me **Connections**, phir **Data sources**.
2. **Add data source**, phir **Prometheus** chuno.
3. URL likho: `http://prometheus:9090`
4. Neeche **Save & test** dabao. "Successfully queried" jaisa message aana chahiye.

(`localhost` nahi, `prometheus` isliye, kyunki Grafana aur Prometheus dono Docker ke andar hain aur ek doosre ko naam se pehchaante hain.)

**Step 3: Ek ready-made dashboard lo (sabse aasan)**

1. Left menu me **Dashboards**, phir **New**, phir **Import**.
2. ID likho: `4701` aur **Load** dabao. (Ye JVM ke metrics ka ready dashboard hai.)
3. Neeche data source me **Prometheus** chuno aur **Import**.

Ek poora dashboard khul jaayega, jisme memory, CPU, threads, requests ke graphs honge. (Agar ID na mile toh Grafana ki dashboard library me "JVM Micrometer" search karo.)

**Step 4: Apna ek graph banao**

1. **Dashboards**, phir **New dashboard**, phir **Add visualization**.
2. Data source: **Prometheus**.
3. Neeche query me likho:
   ```
   rate(http_server_requests_seconds_count[1m])
   ```
4. **Run query** dabao. Ek graph dikhega.
5. Upar title likho: "Requests per second" aur **Save** karo.

**Step 5: Graph ko hilte dekho**

Apni app ko khoob hit karo (Postman ya browser ko baar baar refresh). Grafana me graph upar jaata dikhega. Jab tum ye apni aankhon se dekhoge, tab "Metrics kya hote hain" bilkul samajh aa jaayega.

### Ek aur kaam: apna khud ka Metric banana (optional)

Spring Boot jo metrics deta hai wo sab ke liye hain. Par tumhe "kitne orders place hue" jaisa apna metric chahiye ho toh:

```java
@Service
public class OrderService {

    private final Counter ordersPlaced;

    public OrderService(MeterRegistry registry) {
        this.ordersPlaced = Counter.builder("orders.placed")
                .description("Total orders placed")
                .register(registry);
    }

    public void placeOrder() {
        // order ka kaam
        ordersPlaced.increment();
    }
}
```

Ye ek Counter hai. Har order par `increment()` hota hai. Prometheus me ye `orders_placed_total` naam se dikhega. (Micrometer `.` ko `_` me badal deta hai, aur Counter ke end me `_total` lagata hai.)

### Agar kuch na chale

| Problem                                  | Kya check karo                                                                                       |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `/actuator/prometheus` 404 aa raha hai   | `prometheus` ko `include` me likha? `micrometer-registry-prometheus` dependency hai? App restart ki? |
| Prometheus me target **DOWN**            | `prometheus.yml` me address ya port galat. `host.docker.internal:8080` sahi hai?                     |
| Grafana me "No data"                     | Time range chhoti karo (Last 15 minutes), aur app ko kuch requests do                                |
| Grafana data source connect nahi ho raha | URL `http://prometheus:9090` hai, `localhost` nahi                                                   |
| Graph hil nahi raha                      | App ko hit nahi kiya, ya `rate()` ke liye kam se kam 1 minute ka data chahiye                        |
| Dashboard import me data nahi            | Upar dropdown me sahi application aur data source chuna?                                             |

---

## 6. Alerts ka idea

Dashboard dekhte rehna kaafi nahi, kyunki tum hamesha screen ke saamne nahi baithoge. Isliye **alert** lagate hain: kuch gadbad ho toh khud message aaye (email ya Slack par).

Kuch aam alerts:

| Alert                | Kab bheje                                |
| -------------------- | ---------------------------------------- |
| Errors zyada         | 5xx errors 5% se zyada ho jaayein        |
| App band             | `up` ki value 0 ho jaaye                 |
| Memory bhar rahi hai | Memory 90% se zyada ho jaaye             |
| Response slow        | Response time 2 second se zyada ho jaaye |

Alerts Grafana ke andar bhi bana sakte ho (Alerting menu me), ya Prometheus ke saath aane wale Alertmanager se. Abhi sirf ye idea jaan lo ki ye hota hai. Isse hands-on baad me karenge.

---

## 7. Dhyan rakhne wali baatein

1. **Production me saare Actuator addresses mat kholo.** Sirf wahi kholo jo zaruri hain (`health`, `prometheus`), aur unhe security se bachao.
2. **Metric ke label me `userId` jaisi cheez mat daalo.** Label ki values bahut zyada ho gayi (lakhon users) toh Prometheus bhaari ho jaata hai. Label me wahi daalo jiski values kam ho (jaise `status`, `method`).
3. **Counter ko seedha mat padho.** Hamesha `rate()` ke saath.
4. **Metrics batate hain "kitna", "kyu" nahi.** Kyu dhundhne ke liye Logs aur Traces chahiye.
5. **Version ka dhyan:** Upar ke dependency ke naam Spring Boot 3 ke hisaab se hain. Spring Boot 4 me ye alag ho sakte hain, toh apne version ke docs ek baar dekh lena.

---

## 8. Quick Revision

| Topic                     | Ek line me                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| Monitoring                | Metrics ko lagatar dekhna, graph me dikhana, aur kuch gadbad ho toh alert dena                         |
| Metrics                   | App ke numbers (kitna, kitni baar, kitna time)                                                         |
| Spring Boot Actuator      | Spring Boot ka hissa, jo app ke andar ke metrics aur health bahar dikhata hai                          |
| Micrometer                | Actuator ke andar ki library jo metrics banati hai                                                     |
| `/actuator/metrics`       | Saare metrics ki list                                                                                  |
| `/actuator/prometheus`    | Prometheus ke padhne ke format me metrics (iske liye `micrometer-registry-prometheus` chahiye)         |
| Prometheus                | Har 15 second me app se metrics **kheenchta** (pull) hai aur time ke saath **save** karta hai          |
| Grafana                   | Prometheus ke metrics ko **graph aur dashboard** me dikhata hai, alerts bhi bhejta hai                 |
| Prometheus vs Grafana     | Prometheus rakhta hai, Grafana dikhata hai                                                             |
| `prometheus.yml`          | Prometheus ko batata hai kis app se metrics lene hain (`targets`) aur kitni der me (`scrape_interval`) |
| Counter                   | Sirf badhta hai (kul requests)                                                                         |
| Gauge                     | Upar neeche hota hai (abhi ki memory)                                                                  |
| Timer                     | Kaam me kitna time laga                                                                                |
| `rate()`                  | Counter ko "per second" me badalta hai                                                                 |
| `application` tag         | Har metric par service ka naam, taaki Grafana me alag alag dikhe                                       |
| Prometheus ka port        | 9090                                                                                                   |
| Grafana ka port           | 3000 (admin / admin)                                                                                   |
| Prometheus target UP/DOWN | `http://localhost:9090/targets` pe dekho                                                               |
| Ready dashboard           | Grafana me Import, ID `4701` (JVM)                                                                     |
| Alert                     | Gadbad hone par khud message (email, Slack)                                                            |
| Dhyan                     | Production me sirf zaruri Actuator addresses kholo, label me `userId` jaisi cheez nahi                 |
| Flow                      | App (Actuator + Micrometer) → Prometheus (jama) → Grafana (graph)                                      |

# Centralized Logging: Simple Notes

Pehle ye yaad kar lo: **Logs** wo lines hain jo application likhti hai ki usme kya hua (ye hum pichhli file me samajh chuke hain).

Is file me hum dekhenge ki jab bahut saari services ke logs ho jaayein, toh unhe sambhalte kaise hain.

**Is file me kya hai:**

1. Problem: logs kaha kaha bikhre hain
2. Centralized Logging kya hai
3. Ye kaise kaam karta hai
4. Tools: kaun sa kaam kaun karta hai
5. Achhe logs kaise likhein
6. Demo: khud chalake dekho
7. Interview ke liye kya yaad rakhna hai

---

## 1. Problem: logs kaha kaha bikhre hain

### Pehle ek aam zindagi ka example

Ek mall me 20 dukaanein hain. Har dukaan ne apna **alag CCTV recorder** lagaya hai.

Ek din mall me chori hoti hai. Chor ne 5 dukaano ke saamne se guzra tha. Ab security wale ko kya karna padega?

```
Dukaan 1 ke recorder ke paas jao → footage dekho
Dukaan 2 ke recorder ke paas jao → footage dekho
Dukaan 3 ke recorder ke paas jao → footage dekho
... aur 17 dukaanein
```

Time lagega, aur kuch dukaanon ka recorder band ya kharab bhi mil sakta hai. Chor tab tak bhaag chuka hoga.

### Microservices me yahi hota hai

Tumhari application me:

```
Gateway             → 1 copy      → apne logs
Order Service       → 3 copies    → har copy ke apne logs
Inventory Service   → 2 copies    → har copy ke apne logs
Payment Service     → 2 copies    → har copy ke apne logs
```

Yaani **8 alag jagah** par logs likhe ja rahe hain. Ab user ka ek order fail hua. Ab tumhe karna padega:

1. Gateway ke logs kholo, dekho request aayi ya nahi
2. Order Service ki **kaunsi copy** ne request li? 3 copies me se dhundho
3. Phir Inventory Service ki 2 copies dekho
4. Aur Payment Service ki bhi

Ye bahut slow hai. Aur ek aur badi dikkat hai.

### Container ke saath logs bhi chale jaate hain

Aaj kal services **Docker containers** me chalti hain. Container band hota hai ya restart hota hai, toh **uske andar ke logs bhi hamesha ke liye gayab.**

Matlab jis service ne crash kiya, usi ke logs sabse zyada kaam ke the, aur wahi nahi mile.

### Problems ek jagah

| Problem                      | Matlab                                         |
| ---------------------------- | ---------------------------------------------- |
| Logs bahut jagah bikhre hue  | Har service ki har copy ka alag log            |
| Dhundhna slow                | Ek ek jagah jaake dekhna padta hai             |
| Container mara toh log gaya  | Sabse zaruri log hi nahi milta                 |
| Ek order ki kahani tukdon me | Ek order ke logs kai jagah, unhe jodna mushkil |
| Time match karna             | Alag machines ka time thoda alag ho sakta hai  |

---

## 2. Centralized Logging kya hai

Mall ka hal kya hai? Ek **control room** banao, jahan **saari dukaanon ka CCTV ek hi jagah ek screen par** aata ho. Ab security wala ek jagah baithke sab kuch dekh sakta hai, aur recorder kharab ho jaaye toh bhi footage control room me safe hai.

**Is idea ka asli naam hai: Centralized Logging.**

> **Centralized Logging** matlab saari services ke logs ko **ek hi jagah jama karna**, jahan se unhe search aur dekha ja sake.

(Control room ka example sirf samjhane ke liye tha. Aage se hum sirf "Centralized Logging" bolenge.)

### Pehle aur ab

```
PEHLE:
Order Service ──► apne logs (alag jagah)
Inventory     ──► apne logs (alag jagah)
Payment       ──► apne logs (alag jagah)

AB (Centralized Logging):
Order Service ──┐
Inventory     ──┼──►  Ek jagah (sab logs)  ──►  Ek search screen
Payment       ──┘
```

Ab user ka order fail hua toh tum **ek hi screen par search** karte ho, aur saari services ke logs mil jaate hain.

---

## 3. Ye kaise kaam karta hai

Teen chhote kaam hote hain:

```
Kaam 1: BHEJNA      →  Har service apne logs ko central jagah bhejti hai
Kaam 2: JAMA KARNA  →  Central jagah saare logs ko save karti hai
Kaam 3: DHUNDHNA    →  Ek screen jahan search aur filter kar sakte ho
```

### Ek log line ka safar

```
Order Service ne likha:  "ERROR Inventory timeout"
        │
        ▼ (bheja gaya)
Central jagah par save hua (saath me service ka naam, time, level)
        │
        ▼
Tum search screen par likhte ho:  service = "order-service", level = "ERROR"
        │
        ▼
Wahi line tumhe dikh gayi
```

### Search me kya kya kar sakte ho

| Tum kya poochte ho      | Example                                       |
| ----------------------- | --------------------------------------------- |
| Kisi ek service ke logs | Sirf Order Service ke                         |
| Sirf errors             | Level `ERROR`                                 |
| Kisi khaas shabd wale   | Jisme "timeout" likha ho                      |
| Kisi time ke beech ke   | Pichle 15 minute ke                           |
| Ek order ke saare logs  | Ek Trace ID se (jo pichhli file me padhi thi) |

### Fayde

| Fayda                                | Matlab                                                 |
| ------------------------------------ | ------------------------------------------------------ |
| Ek hi jagah se sab dekho             | Alag alag jagah jaane ki zarurat nahi                  |
| Container mar bhi jaaye toh log safe | Log pehle hi central jagah bhej diye gaye              |
| Jaldi search                         | Filter se seedhe kaam ke logs                          |
| Poori kahani dikhti hai              | Gateway se Payment tak ek order ke saare logs saath me |
| Dosto ko bhi dikha sakte ho          | Team ke sab log ek hi screen dekh sakte hain           |

---

## 4. Tools: kaun sa kaam kaun karta hai

Upar ke teen kaam (bhejna, jama karna, dhundhna) ke liye alag alag software hain. Inke naam ek baar dekh lo, abhi ratne ki zarurat nahi.

### Ek famous jodi: Loki + Grafana

| Kaam                         | Tool                                                           | Seedhi baat                                         |
| ---------------------------- | -------------------------------------------------------------- | --------------------------------------------------- |
| Logs ko central jagah bhejna | **Logback** (ek chhoti library jo Spring Boot me pehle se hai) | Application ke andar se logs nikalta aur bhejta hai |
| Logs ko jama karna           | **Loki**                                                       | Saare logs ka godaam                                |
| Logs ko search karke dikhana | **Grafana**                                                    | Wo screen jahan search kar sakte ho                 |

Is file ke demo me hum yahi use karenge.

### Doosra bahut famous option: ELK

| Kaam                            | Tool              |
| ------------------------------- | ----------------- |
| Logs jama aur search            | **Elasticsearch** |
| Logs ko lekar saaf karke bhejna | **Logstash**      |
| Search screen                   | **Kibana**        |

Teeno ke pehle akshar milke **E-L-K** bante hain, isliye isse ELK kehte hain.

### Loki aur ELK me farak (sirf ek baat)

|              | Loki + Grafana                                            | ELK                                    |
| ------------ | --------------------------------------------------------- | -------------------------------------- |
| Kitna bhaari | **Halka**                                                 | Bhaari (zyada memory chahiye)          |
| Seekhna      | Aasan                                                     | Thoda mushkil                          |
| Search       | Mainly service naam, level jaise **labels** se, phir text | Poore text me bahut tez search         |
| Kab chunein  | Chhote aur medium projects, seekhne ke liye               | Bahut bade logs, bahut advanced search |

Interview me bas itna bolna kaafi hai: _"Centralized logging ke liye ELK ya Loki jaisa tool use hota hai."_

---

## 5. Achhe logs kaise likhein

Centralized logging tabhi kaam aati hai jab logs khud achhe likhe gaye ho. Ye 5 aadatein rakho.

### 1. Har log me service ka naam ho

Warna ek jagah jama hone ke baad pata hi nahi chalega ki ye kiska hai.

### 2. Sahi level lagao

| Level   | Kab                                                 |
| ------- | --------------------------------------------------- |
| `INFO`  | Normal baat ("order place hua")                     |
| `WARN`  | Kuch ajeeb par chal raha hai ("Inventory slow hai") |
| `ERROR` | Kuch fail hua                                       |

Production me `DEBUG` aur `TRACE` aksar band rehte hain, kyunki wo bahut zyada likhte hain.

### 3. Trace ID har log me ho

Ek order ke saare logs, chahe kitni bhi services me ho, **ek hi Trace ID** se jud jaate hain. Phir tum us ID se search karke poori kahani ek saath dekh sakte ho.

### 4. Message me kaam ki baat likho

```
Kharab:   "Error"
Achha:    "Order failed for orderId=501, reason=Inventory timeout"
```

### 5. Sensitive cheezein log me mat daalo

Password, token, card number, aadhaar. Logs bahut logon ko dikhte hain, aur ek baar likh diya toh mitana mushkil hai.

### Bonus: Structured (JSON) logs

Normal log ek sentence hota hai:

```
Order failed for user 77 because inventory timed out
```

Structured log me har baat ek alag **field** me hoti hai (JSON format):

```json
{
  "time": "2026-12-12T11:02:15Z",
  "level": "ERROR",
  "service": "order-service",
  "traceId": "5f3a9c8d2b1e4f60",
  "message": "Inventory call failed"
}
```

Isse tool ko `level` ya `service` jaise fields se seedha filter karna aasan padta hai.

Spring Boot 3.4 aur uske baad ke versions me ye built-in hai:

```properties
logging.structured.format.console=ecs
```

Ye abhi zaruri nahi, bas jaan lo ki aisa hota hai.

---

## 6. Demo: khud chalake dekho

**Pehle ek baat:** Is demo me Docker use hoga. Agar tum abhi Docker ke basics (`docker run`, `docker compose up`) seekh rahe ho aur ye command chal jaati hain, toh demo karo. Warna abhi sirf upar ka concept padh lo, aur Docker aane ke baad ye demo karna. Isme koi jaldi nahi hai.

### Hum kya banayenge

```
Tumhari Spring Boot app  ──(logs bhejti hai)──►  Loki (godaam)  ──►  Grafana (search screen)
```

### Step 1: Loki aur Grafana ko Docker se chalao

Ek folder me `docker-compose.yml` naam ki file banao:

```yaml
services:
  loki:
    image: grafana/loki
    ports:
      - "3100:3100"

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
```

Terminal me us folder me ye chalao:

```
docker compose up -d
```

Ye dono tools Docker me chalne lagenge.

**Check karo:**

- `http://localhost:3000` kholo. Grafana ka login page aana chahiye.
- Pehli baar username `admin` aur password `admin`. Wo naya password badalne ko bolega.

### Step 2: Spring Boot app me Loki ko logs bhejne wali library lagao

`pom.xml` me:

```xml
<dependency>
    <groupId>com.github.loki4j</groupId>
    <artifactId>loki-logback-appender</artifactId>
    <version>1.5.2</version>
</dependency>
```

(Version naye aate rehte hain. Maven Central pe ek baar check kar lena.)

Ye library wahi chhoti si cheez hai jo Logback ke saath milke logs ko Loki tak bhejti hai.

### Step 3: Logs ko Loki ka address batao

`src/main/resources` me `logback-spring.xml` naam ki file banao:

```xml
<configuration>
    <include resource="org/springframework/boot/logging/logback/base.xml"/>

    <springProperty scope="context" name="appName" source="spring.application.name"/>

    <appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
        <http>
            <url>http://localhost:3100/loki/api/v1/push</url>
        </http>
        <format>
            <label>
                <pattern>app=${appName},level=%level</pattern>
            </label>
            <message>
                <pattern>${FILE_LOG_PATTERN}</pattern>
            </message>
        </format>
    </appender>

    <root level="INFO">
        <appender-ref ref="LOKI"/>
    </root>
</configuration>
```

**Is file me kya ho raha hai (seedhi baat):**

| Line                 | Matlab                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| `base.xml` wali line | Console me logs pehle ki tarah dikhte rahein                                                       |
| `appName`            | `application.yml` ke `spring.application.name` se service ka naam                                  |
| `url`                | Loki ka address jahan logs bhejne hain                                                             |
| `label`              | Har log ke saath do tag lagao: `app` (service ka naam) aur `level`. Inhi se baad me search karenge |

Agar tumhari app bhi Docker ke andar chal rahi hai, toh `localhost` ki jagah `loki` likhna (`http://loki:3100/...`).

### Step 4: Grafana ko Loki se jodo

1. `http://localhost:3000` kholo aur login karo.
2. Left menu me **Connections**, phir **Data sources**.
3. **Add data source** dabao, aur **Loki** chuno.
4. URL me likho: `http://loki:3100`
5. Neeche **Save & test** dabao. "Data source connected" jaisa message aana chahiye.

(`localhost` nahi, `loki` isliye, kyunki Grafana aur Loki dono Docker ke andar hain aur ek doosre ko naam se pehchaan lete hain.)

### Step 5: App chalao aur kuch logs banao

Apni Spring Boot app chalao. Kuch requests bhejo, ek-do error bhi karwao (jaise kisi service ko band karke call karo).

### Step 6: Grafana me logs dekho

1. Left menu me **Explore** kholo.
2. Upar data source me **Loki** chuno.
3. Query ki jagah ye likhke **Run query** dabao:

```
{app="order-service"}
```

Tumhari service ke saare logs dikhne chahiye.

**Kuch aur queries try karo:**

| Query                                       | Kya dikhayega                  |
| ------------------------------------------- | ------------------------------ |
| `{app="order-service"}`                     | Order Service ke saare logs    |
| `{app="order-service", level="ERROR"}`      | Sirf errors                    |
| `{app="order-service"} \|= "timeout"`       | Jisme "timeout" likha ho       |
| `{app=~"order-service\|inventory-service"}` | Dono services ke logs ek saath |

Upar kone me time range badal sakte ho (jaise "Last 15 minutes").

### Demo me kya dhyan se dekhna hai

1. **Dono services ke logs ek hi jagah** dikh rahe hain.
2. **Container ya app ko restart karo**, phir bhi purane logs Grafana me hain.
3. **Filter** se sirf errors turant mil gaye.

Yahi Centralized Logging ka poora fayda hai.

### Agar kuch na dikhe

| Problem                          | Kya check karo                                                                                                 |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Grafana me "No data"             | Time range (Last 15 minutes) aur query ke naam (`app="order-service"`) app ke naam se match karte hain ya nahi |
| Data source connect nahi ho raha | URL `http://loki:3100` hai, `localhost` nahi                                                                   |
| Loki tak logs nahi pahunch rahe  | `logback-spring.xml` ka `url` sahi hai? Loki chal raha hai? (`docker ps` se dekho)                             |
| App Docker ke andar hai          | `url` me `localhost` nahi, `loki` likho                                                                        |
| Library ka version error         | Maven Central pe naya version dekh lo                                                                          |

---

## 7. Interview ke liye kya yaad rakhna hai

1. **Problem:** Microservices me logs kai services aur copies me bikhre hote hain, aur container mare toh log bhi jaata hai.
2. **Centralized Logging:** Saare logs ko ek hi jagah jama karna, aur ek hi screen se search karna.
3. **Teen kaam:** bhejna, jama karna, dhundhna.
4. **Tools:** ELK (Elasticsearch, Logstash, Kibana) ya Loki + Grafana.
5. **Achhe logs:** service ka naam, sahi level, Trace ID, kaam ka message, sensitive data nahi.

Agar poochhe "centralized logging kyu zaruri hai?" toh bolo:

> "Microservices me logs kai services aur instances me bikhre hote hain, aur container restart hone par chale jaate hain. Centralized logging me sab logs ek jagah jama hote hain, toh ek hi jagah se search karke problem jaldi mil jaati hai."

---

## Agla step

Isi tarah agle topics ek ek karke simple tareeke se karenge:

- **Metrics and Monitoring** (Actuator, Prometheus, Grafana): numbers ke graph banana
- **Health Checks:** service theek hai ya nahi
- **Distributed Tracing** (Zipkin): ek order ka poora safar dekhna

Grafana tum ab pehli baar use kar chuke ho, toh Metrics wale topic me wahi tool phir aayega, aur wo tumhe jaana-pehchana lagega.

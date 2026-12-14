# Observability: Simple Notes

Ye notes bilkul shuruaat se hain. Agar tumne kisi tool ka naam pehle nahi suna, koi baat nahi. Har naam tabhi aayega jab uski zarurat samjh aa chuki hogi.

**Is file me kya hai:**
1. Problem: dikkat kya hai?
2. Observability kya hai?
3. Teen cheezein jo hum dekhte hain
4. Teeno milke kaise kaam karte hain
5. Tools: kaun sa kaam kaun karta hai
6. Interview ke liye kya yaad rakhna hai
7. Agla step

---

## 1. Problem: dikkat kya hai?

### Ek courier ka example

Tum Delhi se Jaipur ek parcel bhejte ho. Wo 6 jagah se guzarta hai:

```
Delhi office → Sorting center → Truck → Jaipur hub → Delivery boy → Tumhara ghar
```

Parcel 5 din me pahunchna tha. 10 din ho gaye. Tum company ko call karte ho.

Ab company ke paas parcel ko dekhne ka koi tareeka nahi hai. Unhe nahi pata:

- Parcel **kaunse office me** atka hai
- **Kyu** atka (truck kharab? staff nahi?)
- Aaj **aur kitne parcels** late hain

Wo har office ko phone karte hain aur poochte hain. Isme bahut time jaata hai.

### Microservices me bilkul yahi hota hai

Tumhari app me ek order (parcel) kai services (offices) se guzarta hai:

```
Gateway → Order Service → Inventory Service → Payment Service → Database
```

User bolta hai: **"Order bahut slow hai."**

Ab tumhe nahi pata:

- Kaunsi service me atka?
- Kyu atka?
- Kitne users ko ye dikkat ho rahi hai?

### Pehle kya aasan tha?

Pehle ek hi badi application hoti thi (monolith). Ek hi office, ek hi record-book. Kuch toota toh seedha dekh lete the.

Ab 6 office hain, har ek ki alag record-book, aur har office ki kai branches. Isliye dhundhna mushkil ho gaya.

**Isi dikkat ka hal observability hai.**

---

## 2. Observability kya hai?

> **System ke andar kya ho raha hai, ye bahar se dekh paana.**

### Doctor ka example

Doctor tumhare andar nahi dekh sakta. Phir wo bimaari kaise pakadta hai?

| Doctor kya karta hai | Matlab |
|---|---|
| Thermometer se bukhar naapta hai | Ek **number** dekhta hai |
| Poochta hai "kab se dikkat hai, kya hua?" | **Kahani** sunta hai |
| Zarurat ho toh scan karta hai | Andar ka **raasta** dekhta hai |

In teeno se wo andar ki bimaari samajh leta hai.

Hum bhi apni application ke saath yahi karte hain. Application ke **bahar aane wale signals** dekhke andar ki problem samajhte hain.

### Monitoring aur observability me fark

Log aksar dono ko ek jaisa samajhte hain. Fark chhota sa hai:

- **Monitoring:** "Kuch toota kya?" (ghar ki fire alarm bajna)
- **Observability:** "Kyu toota, aur kahan toota?" (alarm ke baad dhundhna ki aag kitchen me kyu lagi)

Monitoring, observability ka hissa hai.

---

## 3. Teen cheezein jo hum dekhte hain

Observability teen cheezon par tiki hai: **Logs, Metrics, Traces.**

### 3.1 Logs: application ki diary

Application har kaam ke baad ek line likhti hai. Jaise koi diary likhta hai.

**(Is cheez ko aage se hum sirf "Logs" bolenge. Diary sirf samjhane ke liye thi.)**

```
11:02:14  Order aaya, orderId = 501
11:02:14  Inventory ko call kiya
11:02:16  ERROR: Inventory ne jawab nahi diya (timeout)
```

**Ye batata hai: kya hua?**

| Achhi baat | Dikkat |
|---|---|
| Bahut detail milti hai (error ka exact message) | Bahut zyada likha hota hai, dhundhna mushkil |
| Kisi khaas error ki wajah milti hai | Ek saath poori tasveer nahi dikhti |

### 3.2 Metrics: speedometer wale numbers

Gaadi ke speedometer ki tarah, jo ek nazar me haalat bata deta hai.

**(Is cheez ko aage se hum sirf "Metrics" bolenge. Speedometer sirf samjhane ke liye tha.)**

```
Time    Requests/sec    Error %    Response time
11:00   120             0.5 %      200 ms
11:01   125             0.4 %      210 ms
11:02   118             18 %       4000 ms     ← kuch gadbad
```

**Ye batata hai: kitna?** (kitni requests, kitne errors, kitna time)

| Achhi baat | Dikkat |
|---|---|
| Ek nazar me sab theek ya kharab dikh jaata hai | Ye nahi batata ki **kyu** kharab hai |
| Bahut halka aur tez | Ek khaas request ki detail nahi |
| Alert lagana aasan | |

### 3.3 Traces: parcel tracking

Jaise parcel ki tracking me dikhta hai ki wo kahan kahan gaya aur har jagah kitna time laga, waise hi ek order ka safar:

```
Gateway           ━ 20 ms
 Order Service    ━━ 50 ms
  Inventory       ━━━━━━━━━━━━━━━━━━━━━━ 2400 ms   ← yahan atka!
  Payment         ━ 30 ms
```

**Ye batata hai: kahan?** (kaunsi service me time laga)

Isme ek **Trace ID** hoti hai, jo parcel ke tracking number jaisi hai. Wahi ID saari services me same rehti hai, isliye pata chalta hai ki ye sab ek hi order ke hisse hain.

**(Is cheez ko aage se hum sirf "Traces" bolenge. Parcel tracking sirf samjhane ke liye thi.)**

| Achhi baat | Dikkat |
|---|---|
| Seedha dikhata hai kaunsi service slow hai | Error ka asli message nahi deta (uske liye logs) |
| Services ke beech ka link dikhta hai | Har service me lagana padta hai |

---

## 4. Teeno milke kaise kaam karte hain

Maan lo Inventory Service slow ho gayi. Dekho teeno kaise madad karte hain:

```
Step 1  METRICS  →  Dashboard pe dikha: error aur response time achanak badh gaye.
                    Matlab: PROBLEM HAI.

Step 2  TRACES   →  Dekha ki saari slow requests Inventory me atak rahi hain.
                    Matlab: PROBLEM KAHAN HAI.

Step 3  LOGS     →  Inventory ke logs me likha hai "database connection timeout".
                    Matlab: PROBLEM KYU HAI.
```

### Ek line me yaad rakho

> **Metrics batate hain problem hai. Traces batate hain kahan. Logs batate hain kyu.**

### Teeno ko jodne ka tareeka

Agar log me bhi wahi **Trace ID** likhi ho, toh trace se ID leke logs me search kar sakte hain, aur us ek order ke saare logs mil jaate hain. Isliye logs me Trace ID daalna achhi aadat hai.

---

## 5. Tools: kaun sa kaam kaun karta hai

Ab tak humne teen cheezein dekhi: Logs, Metrics aur Traces. Tools bas wo software hain jo inhe banate, jama karte aur dikhate hain.

Pehle ye samjho ki har cheez ke liye **teen chhote kaam** hote hain:

```
1. Data banana       →  App ke andar se
2. Data jama karna   →  Ek jagah store karna
3. Data dikhana      →  Graph ya search screen me
```

### Metrics ke liye

| Kaam | Tool | Seedhi baat |
|---|---|---|
| Metrics banana | **Actuator + Micrometer** | Spring Boot ka hissa. App ke andar se metrics nikalta hai |
| Metrics jama karna | **Prometheus** | Metrics ko store karta hai. Har kuch second me app se metrics le leta hai |
| Metrics ko graph me dikhana | **Grafana** | Wo screen jahan graphs dikhte hain |

**Prometheus aur Grafana ka fark:** Prometheus metrics ko **rakhta** hai, Grafana unhe graph me **dikhata** hai. Jaise Excel ka data aur uska chart.

### Logs ke liye

| Kaam | Tool | Seedhi baat |
|---|---|---|
| Logs likhna | **Logback** | Spring Boot me pehle se hai |
| Saare logs ek jagah jama karna aur search | **Loki** (ya ELK) | Saari services ke logs ek hi jagah |

### Traces ke liye

| Kaam | Tool | Seedhi baat |
|---|---|---|
| Trace banana | **Micrometer Tracing** | Spring Boot ka hissa |
| Traces jama karna aur dikhana | **Zipkin** (ya Jaeger) | Traces dikhane wali screen |

### Ek hi nazar me

```
Metrics  →  Prometheus  →  Grafana (graph)
Logs     →  Loki        →  Grafana (search)
Traces   →  Zipkin      →  Zipkin ki apni screen
```

**Abhi in naamon ko ratne ki zarurat nahi.** Jab tum inhe ek baar chalaoge, tab ye apne aap yaad ho jaayenge.

### OpenTelemetry ke baare me ek baat

Ye naam aage bahut aayega. Abhi bas itna jaano: ye ek **standard tareeka** hai, taaki kal tool badalna pade (Zipkin se Jaeger) toh poora code na badalna pade. Isse abhi chhod do.

---

## 6. Interview ke liye kya yaad rakhna hai

Sirf ye 4 baatein kaafi hain:

1. **Observability** matlab system ke andar ki haalat bahar se dekhna.
2. **Teen cheezein:** Logs (kya hua), Metrics (kitna), Traces (kahan).
3. **Ek example:** slow order me teeno ka use kaise hota hai (Section 4 wala).
4. **Tools ke naam:** Prometheus + Grafana (metrics), Loki ya ELK (logs), Zipkin ya Jaeger (traces).

Agar interviewer poochhe "monitoring aur observability me kya fark hai?", toh bolo:

> "Monitoring batati hai ki kuch toota hai. Observability batati hai ki kyu aur kahan toota."

---

## 7. Agla step

Padhne se ye cheezein yaad nahi hongi. **Khud karke dekho.**

**Sabse aasan shuruaat (lagbhag 1 ghanta):**

1. Ek Spring Boot app me `spring-boot-starter-actuator` aur `micrometer-registry-prometheus` lagao.
2. Browser me `http://localhost:8080/actuator/prometheus` kholo. Metrics ka text dikhega. Ye app ke andar ke metrics hain.
3. Prometheus aur Grafana ko Docker se chalao.
4. Grafana me ek graph banao: "requests per second."

Jab tum khud apni app ka graph dekhoge, tab "metrics" kya hota hai wo samjh aa jaayega.

Uske baad logs aur traces ek ek karke karenge.
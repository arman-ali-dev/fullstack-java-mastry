# Topic 6: Asynchronous Communication aur Event-Driven Architecture

(Sirf theory. RabbitMQ aur Kafka baad me.)

---

# Part A: Asynchronous Communication

## A.1 Problem

Microservices me services ko aapas me baat karni padti hai. Order place hua toh:

```text
Order Service → Inventory Service   (stock kam karo)     1 sec
             → Email Service       (mail bhejo)         3 sec
             → Invoice Service     (bill banao)         2 sec
```

Ab tak tumne **REST call** wala tareeka padha hai: call karo, jawab aane tak ruko, phir agla kaam. User yahan **6 second** wait karega.

Mail 3 second baad jaye toh bhi chalta. Phir user ko kyu rokna?

## A.2 Synchronous kya hai

Phone call me tum bolte ho aur samne wala usi waqt jawab deta hai. Jab tak jawab na aaye, tum line par ruke rehte ho.

**Isi cheez ka asli naam hai Synchronous Communication.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Synchronous bolenge.)

> **Synchronous** = request bhejo aur **jawab aane tak wait karo**.

## A.3 Asynchronous kya hai

WhatsApp par message bhej kar tum apne kaam me lag jate ho. Samne wala jab free hoga, padhega.

**Isi cheez ka asli naam hai Asynchronous Communication.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Asynchronous bolenge.)

> **Asynchronous** = message bhejo aur **jawab ka wait kiye bina aage badho**.

```text
SYNCHRONOUS
Order   |--request-->| Email
        |   (wait)   |  kaam
        |<--jawab----|

ASYNCHRONOUS
Order   |--message--> [ beech ki jagah ] --> Email (jab free ho)
        |
        aage badh gaya
```

Beech ki jagah message ko sambhal kar rakhti hai. Ise **Message Broker** kehte hain. Iske baare me agle topic me detail se padhoge.

## A.4 Fayde aur nuksaan

| Fayde | Matlab |
|---|---|
| **Fast response** | User ko turant jawab |
| **Loose coupling** | Bhejne wale ko sunne wale ka address nahi chahiye |
| **Failure sehna** | Email Service band ho, toh message baad me process ho sakta hai |
| **Load sambhalna** | Ek saath 10,000 orders aaye toh messages line me lagte hain |

(Loose coupling = services ek doosri par kam nirbhar.)

| Nuksaan | Matlab |
|---|---|
| Turant jawab nahi | Kaam hua ya nahi, abhi pata nahi |
| Debugging mushkil | Flow kai jagah bikhar jata hai |
| Extra server | Message Broker chalana aur sambhalna padta hai |

## A.5 Kab kya use karein

| Situation | Kaunsa |
|---|---|
| "Stock hai kya?" (jawab abhi chahiye) | Synchronous |
| Login check | Synchronous |
| Order ka mail | Asynchronous |
| Report banana | Asynchronous |

> Interview me dhyan: **REST ko `@Async` thread me call karna** aur services ke beech **message se baat karna** alag cheezein hain. Pehle me caller sirf apna thread free karta hai, doosri service ka up hona phir bhi zaruri hai.

---

# Part B: Event-Driven Architecture

## B.1 Problem

Maan lo Order Service khud sabko message bhejti hai: "Email Service, mail bhejo", "Invoice Service, bill banao".

Kal SMS bhi bhejna hai. Phir **Order Service ko badalna padega**. Use har naye kaam ka pata rakhna padta hai.

## B.2 Event kya hai

School me ghanti bajti hai. Ghanti sirf batati hai ki period khatam hua. Kaun kya karega, ye sunne wale khud tay karte hain.

**Isi cheez ka asli naam hai Event.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Event bolenge.)

> **Event** = "kuch **ho chuka** hai" ki khabar.

| | Command | Event |
|---|---|---|
| Matlab | "Ye karo" | "Ye ho gaya" |
| Example | `SendEmail` | `OrderPlaced` |
| Kisko | Ek khaas service | Jo bhi sunna chahe |
| Naam | Order jaisa | Past tense |

## B.3 Event-Driven Architecture kya hai

> **Event-Driven Architecture (EDA)** = aisa design jisme services **Event batati hain**, aur jisko matlab ho wo khud apna kaam karta hai.

| Role | Kaam |
|---|---|
| **Producer** | Event bhejta hai |
| **Message Broker** | Event leta hai aur aage pahunchata hai |
| **Consumer** | Event sunkar kaam karta hai |

```text
                                    ┌──> Inventory Service
Order Service ──OrderPlaced──> Broker ──> Email Service
  (Producer)                        ├──> Invoice Service
                                    └──> SMS Service (naya joda)
                                          (Consumers)
```

SMS Service jodne par **Order Service me koi badlav nahi**.

## B.4 Ek order ka poora safar

```text
1. User order karta hai
2. Order Service order save karti hai, status PENDING
3. Order Service "OrderPlaced" Event bhejti hai
4. User ko turant jawab: "Order mil gaya"
5. Inventory, stock rok kar "StockReserved" Event bhejti hai
6. Payment use sunkar paise leti hai, "PaymentCompleted" bhejti hai
7. Order Service use sunkar status CONFIRMED karti hai
```

## B.5 EDA ki chunautiyan

**1. Eventual Consistency**
Data **turant** nahi, **kuch der baad** sab jagah ek jaisa hota hai. Upar order kuch der PENDING rahega.

**2. Duplicate Event**
Ek Event do baar aa sakta hai. Consumer ko **Idempotent** hona chahiye, yaani do baar chale toh bhi asar ek baar.

**3. Kram (order)**
Events usi kram me pahunchenge, ye maan kar mat chalo.

**4. Beech me fail**
Stock ruk gaya par payment fail ho gayi? Stock wapas chhodna padega. Aise "ulta kaam" wale tareeke ko **Saga pattern** kehte hain.

**5. Debugging**
Flow samajhne ke liye Distributed Tracing kaam aati hai.

## B.6 Synchronous vs EDA

| | Synchronous (REST) | EDA |
|---|---|---|
| Coupling | Tight | Loose |
| Jawab | Turant | Baad me |
| Data | Turant consistent ho sakta hai | Eventual Consistency |
| Naya feature | Aksar caller badalna padta hai | Naya Consumer jodo |
| Debug | Aasan | Mushkil |

Real projects me **dono saath** use hote hain.

---

## Common confusion

| Galat samajh | Sahi baat |
|---|---|
| Asynchronous matlab EDA | EDA aksar Asynchronous hoti hai, par har Asynchronous message Event nahi hota |
| Event aur Command same | Event khabar hai, Command aadesh |
| EDA hamesha behtar | Jahan turant jawab chahiye, REST behtar |
| Broker laga diya, data kabhi nahi khoyega | Sahi setup aur failure handling phir bhi chahiye |

---

## Quick Revision

| Concept | Ek line |
|---|---|
| Synchronous | Jawab ka wait |
| Asynchronous | Bhejo aur aage badho |
| Event | Ho chuki cheez ki khabar |
| Command | Kaam karne ka aadesh |
| EDA | Events par chalne wala design |
| Producer / Consumer | Bhejne wala / sunne wala |
| Message Broker | Beech me message sambhalne wala |
| Eventual Consistency | Data kuch der baad match |
| Idempotent Consumer | Duplicate se nuksaan nahi |
| Saga | Fail hone par pichle kaam ulatna |

---

## Agla step

Food delivery app socho. 3 kaam likho jo Synchronous hone chahiye aur 3 jo Asynchronous, saath me wajah.
# RabbitMQ: Internal Working

**Version:** RabbitMQ 4.x
**Sirf theory.** Yahan dekhenge ki RabbitMQ ke **andar** kya hota hai.

## Sawaal jinke jawab milenge

1. App RabbitMQ se judti kaise hai?
2. Exchange faisla kaise leta hai?
3. Message kahan rakha jata hai?
4. Consumer tak kaise pahunchta hai?
5. Message khone se kaise bachta hai?

---

## 1. Andar kya kya hota hai

```text
RabbitMQ Server (node)
└── Virtual Host "/"
    ├── Exchange  (order.exchange)
    ├── Binding   (order.placed)
    └── Queue     (notification.queue)
```

| Cheez | Matlab |
|---|---|
| **Node** | RabbitMQ ka ek chalta hua server |
| **Cluster** | Kai nodes ek saath jude hue |
| **Virtual Host (vhost)** | Server ke andar alag kamra. Ek vhost ke Exchange/Queue doosre ko nahi dikhte. Default `/` |
| **Metadata** | "Kaunsa Exchange, Queue, Binding, user hai" ki list |

Metadata ko RabbitMQ **Khepri** naam ke apne store me rakhta hai. 4.3 se yahi ek tareeka hai.

---

## 2. Connection aur Channel

**Connection** banana mehnga kaam hai (network judna, login). Har message ke liye naya Connection banaoge toh sab slow ho jayega.

Isliye ek Connection ke andar kai **Channels** bante hain.

```text
                 Ek Connection (TCP)
App  ═══════════════════════════════════  RabbitMQ
        ── Channel 1 (publish) ──
        ── Channel 2 (consumer A) ──
        ── Channel 3 (consumer B) ──
```

(TCP = network par bharosemand connection ka niyam.)

- Publish, consume, ack sab **Channel** par hota hai.
- Channel me error aaye (jaise `PRECONDITION_FAILED`) toh wo Channel band hota hai, poora Connection nahi.
- Spring ye Connection aur Channels khud sambhalta hai.

---

## 3. Publish: message andar kaise jata hai

Ek message ke do hisse samjho:

| Hissa | Kya hota hai |
|---|---|
| **Properties / headers** | `content_type`, `delivery_mode`, extra jaankari |
| **Body** | Asli data, sirf **bytes** |

`delivery_mode = 2` matlab **persistent**, `1` matlab transient (temporary).

```text
1. Producer Channel par bhejta hai: exchange naam + routing key + properties + body
2. RabbitMQ us naam ka Exchange dhoondta hai
3. Exchange Bindings check karta hai
4. Har matching Queue ko message milta hai
```

RabbitMQ body ko **khol kar nahi dekhta**. Routing sirf routing key ya headers se hoti hai.

---

## 4. Exchange andar se kya hai

Exchange koi "dabba" nahi hai jisme message rukta ho. Wo ek **routing table** jaisa hai.

```text
order.exchange (topic)
+----------------+---------------------+
| Binding Key    | Queue               |
+----------------+---------------------+
| order.placed   | notification.queue  |
| order.#        | audit.queue         |
+----------------+---------------------+
```

`order.placed` aaya:

| Binding Key | Match? |
|---|---|
| `order.placed` | ✅ |
| `order.#` | ✅ |

Dono Queues ko message milta hai. Har Queue apni taraf se alag sambhalti hai: ek ka ack doosri par asar nahi karta.

**Koi match nahi hua toh?**

| Setting | Nateeja |
|---|---|
| Default | Message **chup-chaap gaya** |
| `mandatory = true` | RabbitMQ message Producer ko **wapas** karta hai (return) |

---

## 5. Queue: message kahan rehta hai

RabbitMQ **Erlang** language me bana hai. Har Queue andar se apna alag chhota worker (Erlang process) hai.

Iska matlab: ek hi Queue par bahut zyada load ho toh wo Queue rukawat ban sakti hai, chahe server me aur taakat bachi ho.

### Memory aur disk

```text
Message aaya → Queue
                ├── thodi der memory (RAM) me
                └── disk par likha jata hai
```

Ek dilchasp baat: Consumer itna tez ho ki disk par likhne se **pehle** hi ack aa jaye, toh us message ko disk par likhne ki zarurat hi nahi padti.

**Restart ke baad bachne ke liye dono chahiye:** durable Queue **aur** persistent message.

### FIFO

Queue me pehle aaya, pehle gaya. Par **kai Consumers** ya **dobara delivery** ho toh kaam khatam hone ka kram badal sakta hai.

---

## 6. Message ki zindagi

```text
          publish
             |
             v
          [ Ready ] ───── Consumer ko diya ────> [ Unacked ]
             ^                                      |
             |                                      |
             +── requeue / connection tooti ────────+
                                                    |
                                      ack ──────────+──> delete
                                      reject (requeue=false) ──> Dead Letter ya delete
```

| State | Matlab |
|---|---|
| **Ready** | Queue me hai, kisi ko diya nahi |
| **Unacked** | Consumer ko diya, jawab baaki |

Ye dono numbers management screen par dikhte hain.

---

## 7. Delivery: Consumer tak kaise pahunchta hai

Consumer baar baar "kuch hai?" nahi poochta. Wo ek baar **subscribe** karta hai, phir RabbitMQ khud message **dhakelta (push)** hai.

### Kai Consumers

```text
Queue: M1 M2 M3 M4
         Consumer A ← M1, M3
         Consumer B ← M2, M4
```

Baari baari se dene ko **round-robin** kehte hain.

### Prefetch

Prefetch na ho toh RabbitMQ ek Consumer par bahut saare messages lad sakta hai, jabki doosra khali baitha ho.

`prefetch = 2`:

```text
Consumer A: [M1][M2]  ← full, aur nahi milega
  M1 ka ack aaya
Consumer A: [M2][M3]  ← ek jagah khali hui, agla mila
```

| Prefetch | Asar |
|---|---|
| Bahut chhota | Barabar batwara, par speed kam |
| Bahut bada | Tez, par ek Consumer par dher lag sakta hai |

### Delivery Tag

Har delivery ko Channel par ek number milta hai (1, 2, 3...). Ack me yahi number jata hai. Ye number **us Channel tak hi** matlab rakhta hai.

### Redelivery

Consumer ack se pehle mar gaya:

```text
M1 → Consumer A (crash)
M1 wapas Ready
M1 → Consumer B   (redelivered = true)
```

`redelivered` flag batata hai ki ye message pehle bhi diya ja chuka hai. Isliye Consumer **Idempotent** rakho.

---

## 8. Publisher Confirm

Consumer ack aur Publisher Confirm **alag** cheezein hain.

```text
Producer ──publish──> RabbitMQ ──deliver──> Consumer
Producer <──confirm── RabbitMQ <────ack──── Consumer
         (Publisher Confirm)        (Consumer ack)
```

| | Kaun kisko | Matlab |
|---|---|---|
| Publisher Confirm | RabbitMQ → Producer | "Message maine le liya" |
| Consumer ack | Consumer → RabbitMQ | "Kaam ho gaya" |

Persistent message aur durable Queue me confirm disk par likhne ke **baad** aata hai.

Confirm ka matlab ye **nahi** ki Consumer ne message process kar liya.

---

## 9. Classic Queue vs Quorum Queue

Ek hi server hai aur wo kharab ho gaya, toh uski Queue bhi band. Iska hal: Queue ki **copies** kai nodes par rakhna.

| | Classic Queue | Quorum Queue |
|---|---|---|
| Copies | Sirf ek node par | Kai nodes par |
| Data safety | Kam | Zyada |
| Default | Haan (jab tak badla na ho) | Tum chunte ho |
| Delivery limit | By default nahi | Default **20** |

Quorum Queue me ek **leader** hota hai aur baaki **followers**. Message tab pakka maana jata hai jab **aadhe se zyada** copies usse likh lein. Is tareeke ko **Raft** kehte hain.

```text
          publish
             v
   Node 1 (leader) ──copy──> Node 2 (follower)
                   ──copy──> Node 3 (follower)
   3 me se 2 ne likha → confirm
```

(Delivery limit = itni baar fail hone ke baad message hata diya jata hai, ya Dead Letter me jata hai.)

Hamare demo wali `notification.queue` **Classic** hai.

---

## 10. Server par load badh jaye toh

RabbitMQ ki memory ya disk ek had paar kar jaye, toh wo **Producers ko rok deta hai** (block), taaki server gire nahi. Consumers chalte rehte hain aur Queue khali karte hain.

Screen par **memory alarm** ya **disk alarm** dikhta hai.

---

## Poora safar ek nazar me

```text
Producer
  | Connection → Channel
  | publish (exchange, routing key, properties, body)
  v
Exchange ── Binding table dekhi ──> matching Queues
  v
Queue (Ready) ── memory / disk
  |                        └──> Producer ko confirm (agar on hai)
  | push (prefetch tak)
  v
Consumer (Unacked) ── kaam ── ack ──> message delete
```

---

## Common confusion

| Galat samajh | Sahi baat |
|---|---|
| Exchange message store karta hai | Sirf route karta hai |
| Consumer message khinchta rehta hai | Subscribe ke baad RabbitMQ push karta hai |
| Durable Queue = message safe | Message persistent bhi ho |
| Confirm = Consumer ne kaam kar diya | Sirf RabbitMQ ne liya |
| Message exactly ek baar hi aayega | Dobara aa sakta hai |

---

## Quick Revision

| Concept | Ek line |
|---|---|
| vhost | Server ke andar alag kamra |
| Channel | Connection ke andar halka raasta |
| Exchange | Routing table |
| Queue | Message rakhne wali jagah |
| Ready / Unacked | Wait me / diya hua |
| Push + Prefetch | RabbitMQ deta hai, ek limit tak |
| Delivery Tag | Ack ke liye number |
| Publisher Confirm | RabbitMQ ki "mil gaya" |
| Quorum Queue | Kai nodes par copies wali Queue |
| Alarm | Load par Producers ko rokna |

---

## Agla step

Management screen kholo, Consumer band karke 5 orders bhejo, aur **Ready** aur **Unacked** ke numbers dekho. Phir Consumer chalu karke farak dekho.
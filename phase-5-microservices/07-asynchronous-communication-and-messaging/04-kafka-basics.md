# Apache Kafka: Topics, Partitions, Consumer Groups, Offsets

**Version:** Apache Kafka 4.x
**Sirf theory.** Implementation alag file me aayegi.

**Padhne ka kram:** Problem → Kafka → Topic → Partition → Offset → Consumer Group → Retention → Poora flow. Har hissa pichle par tika hai, isliye beech se mat chhodna.

---

## 1. Pehle problem samjho

Maan lo tumhara e-commerce app hai. Ek order place hua. Ab ye khabar kai services ko chahiye:

- **Email Service** ko mail bhejni hai.
- **Inventory Service** ko stock kam karna hai.
- **Analytics Service** ko ginti rakhni hai ki aaj kitne orders aaye.

Ye kaam Message Broker se ho sakta hai, ye tum padh chuke ho. Par ab do nayi situations dekho.

**Situation 1:** Analytics Service me bug tha. Kal ke saare orders ki ginti galat hui. Bug theek kar diya. Ab kal ke orders **dobara padhne** hain.

**Situation 2:** Ek mahine baad tumne **Fraud Detection Service** banayi. Use pichle kuch dino ke orders bhi chahiye.

RabbitMQ ki Queue me Consumer ne ack bheja, toh message **hat jata hai**. Dono situations me data wahan milega hi nahi.

Saath me teesri zarurat: bade apps me har second hazaron events aate hain. Sab ek hi line me lagenge toh speed atak jayegi.

**Toh hume chahiye:** events padhne ke baad bhi bache rahein, aur bahut saara load kai hisson me bant jaye.

---

## 2. Kafka kya hai

### Pehle "Log" samjho

Diary me tum har nayi baat **sabse neeche** likhte ho. Purani line ke beech me kuch nahi ghusate. Aur padhne se koi line mitti nahi.

**Isi cheez ka asli naam hai Log.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Log bolenge.)

Log ki teen khaas baatein:

1. Naya data **sirf aakhir me** judta hai. Isse likhna bahut tez hota hai.
2. Likha hua **badalta nahi**.
3. **Padhne se hatta nahi**. Ek banda padhe ya das, data wahi rehta hai.

```text
[ order-101 ][ order-102 ][ order-103 ]  ← agla yahan judega
  sabse purana              sabse naya
```

### Ab Kafka

**Apache Kafka** ek alag chalne wala server hai jo tumhare events ko Log ki tarah **disk par** rakhta hai. Services usme likhti hain aur usme se padhti hain.

| Naam | Matlab |
|---|---|
| **Record** | Kafka me rakha ek message. Isme key, value (asli data) aur time hota hai |
| **Producer** | Jo app record bhejti hai |
| **Consumer** | Jo app record padhti hai |
| **Broker** | Kafka ka ek chalta hua server |
| **Cluster** | Kai Brokers jo milkar ek system ki tarah kaam karte hain |

Purane tutorials me Kafka ke saath **ZooKeeper** naam ka ek aur server chalana padta tha, jo cluster ka hisaab rakhta tha. Kafka 4 me ye hata diya gaya hai. Ab Kafka ye hisaab khud rakhta hai, aur is tareeke ko **KRaft** kehte hain.

---

## 3. Topic

### Kyu chahiye

Kafka me order ke, payment ke aur user signup ke records aate hain. Sab ek hi Log me daal do, toh Email Service ko apne kaam ke order records dhoondne ke liye **sab kuch** padhna padega.

### Samjho

Computer me "Photos" aur "Bills" ke alag folder hote hain, taaki cheezein mix na hon.

**Isi cheez ka asli naam hai Topic.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Topic bolenge.)

**Topic** ek naam wali category hai jisme ek hi tarah ke records jate hain.

```text
Kafka
 ├── Topic: order-placed        ← order ke records
 ├── Topic: payment-completed   ← payment ke records
 └── Topic: user-registered     ← signup ke records
```

Producer batata hai ki record **kis Topic** me dalna hai. Consumer batata hai ki use **kis Topic** se padhna hai. Dono ek doosre ko jaante tak nahi. Kal Fraud Detection Service aaye, toh wo bhi `order-placed` padhne lagegi aur Order Service me kuch nahi badlega.

---

## 4. Partition

### Problem

`order-placed` Topic par har second 30,000 records aa rahe hain. Agar Topic ek hi Log ho:

- wo ek hi Broker par pada hoga,
- uski disk aur network ki ek had hai,
- aur padhne wala bhi ek kram me ek-ek karke hi padh payega.

### Samjho

Bank me ek counter par lambi line hai. Bank 3 counter khol deta hai. Ab teen lines **saath saath** chalti hain.

**Isi cheez ka asli naam hai Partition.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Partition bolenge.)

**Partition** ek Topic ka tukda hai. Har Partition apne aap me ek **alag Log** hai.

```text
Topic: order-placed (3 partitions)

Partition 0:  [r][r][r][r][r]   → Broker 1
Partition 1:  [r][r][r]         → Broker 2
Partition 2:  [r][r][r][r]      → Broker 3
```

Alag Partitions alag Brokers par rah sakte hain. Likhne aur padhne ka load bant jata hai. Yahi Kafka ke tez hone ki badi wajah hai.

Dhyan do: ek record **sirf ek** Partition me jata hai. Teeno me copy nahi hota.

### Record kis Partition me jayega?

Ye **key** tay karti hai. Key record ke saath di gayi ek pehchaan hai, jaise order ka ID.

**Jab key di ho:** Kafka ka Producer key par ek hisaab (hash) lagata hai aur usse Partition number nikalta hai. Same key par hisaab ka jawab same aata hai, isliye **same key hamesha same Partition** me jati hai.

**Jab key na ho:** records Partitions me baant diye jate hain, taaki load barabar rahe.

### Kram (order) ka niyam

Ye interview me zaroor poocha jata hai: **Kafka kram ki guarantee sirf ek Partition ke andar deta hai, poore Topic me nahi.**

Example dekho. Order 101 ke teen events hain: `CREATED`, `PAID`, `SHIPPED`.

```text
BINA KEY:
P0: CREATED
P1: SHIPPED      ← alag Partition, alag speed se padhe jayenge
P2: PAID            SHIPPED pehle process ho sakta hai!

KEY = order-101:
P1: CREATED → PAID → SHIPPED     ← ek hi Partition, kram pakka
```

**Niyam:** jin events ka aapas me kram zaruri hai, unhe **same key** do.

### Teen savdhaniyan

1. **Partitions badha sakte ho, kam nahi kar sakte.** Isliye shuru me soch kar rakho.
2. **Badhane par hisaab badal jata hai.** `order-101` pehle P1 me jata tha, ab P4 me ja sakta hai. Purane records P1 me hi rahenge.
3. **Hot Partition:** agar key `country` rakhi aur 90% orders India ke hain, toh ek Partition par pahad aur baaki khali. Aisi key chuno jiske bahut alag alag values hon, jaise `orderId`.

### Replication: Broker mar gaya toh?

P1 sirf Broker 2 par hai aur Broker 2 kharab ho gaya, toh P1 ka data milna band. Isliye har Partition ki **copies** doosre Brokers par rakhi jati hain.

```text
Partition 1
  Broker 2: LEADER    ← Producer aur Consumer isse baat karte hain
  Broker 3: follower  ← leader se copy karta rehta hai
  Broker 1: follower
```

Leader gira toh ek follower naya leader ban jata hai. Kitni copies rakhni hain, ise **replication factor** kehte hain (yahan 3).

---

## 5. Offset

### Problem

Kafka padhne par record hatata nahi. Toh Consumer ko kaise yaad rahega ki wo **kahan tak padh chuka**? Restart hua toh kahan se shuru kare?

### Pehle number

Har Partition me har record ko aate hi ek seedha number milta hai: 0, 1, 2, 3...

**Offset** = Partition ke andar record ka number.

```text
Partition 0:  offset→  0    1    2    3    4    5
                      [r]  [r]  [r]  [r]  [r]  [r]

Partition 1:  offset→  0    1    2
                      [r]  [r]  [r]
```

Offset **har Partition ka apna** hota hai. P0 ka offset 2 aur P1 ka offset 2 do alag records hain.

### Ab yaad rakhna

Kitaab band karne se pehle tum **bookmark** laga dete ho.

**Isi cheez ka asli naam hai Committed Offset.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Committed Offset bolenge.)

**Committed Offset** wo number hai jo Consumer ki taraf se Kafka me likh diya jata hai: "agli baar **yahan se** padhna."

Offsets 0, 1, 2 process ho gaye, toh Committed Offset **3** hoga, yaani agla padhne wala record.

Kafka ise apne ek andar wale Topic `__consumer_offsets` me rakhta hai. Consumer restart ho, toh wahan se number lekar aage padhta hai.

### Commit kab karein? (bahut zaruri)

**Tareeka 1: pehle kaam, phir commit**

```text
offset 5 padha → mail bheji → 💥 crash (commit nahi hua)
restart → Committed Offset abhi bhi 5 → offset 5 dobara padha → mail DOBARA
```

Kuch khota nahi, par dobara aa sakta hai. Ise **At-least-once** kehte hain.

**Tareeka 2: pehle commit, phir kaam**

```text
offset 5 padha → commit 6 → 💥 crash (mail nahi gayi)
restart → 6 se shuru → offset 5 ki mail KABHI NAHI gayi
```

Dobara nahi aata, par chhoot sakta hai. Ise **At-most-once** kehte hain.

Aam taur par Tareeka 1 lete hain, kyunki data khona zyada bura hai. Duplicate se bachne ke liye Consumer **Idempotent** banate hain: jaise `orderId` database me likh lo, aur mail bhejne se pehle check karo.

### Replay

Committed Offset ek number hi hai. Use peeche kar do, toh purane records dobara padhe jayenge. Section 1 ki Analytics wali problem yahi hal karta hai.

### Naya Consumer kahan se padhega?

Jiska koi Committed Offset hi nahi, uske liye `auto.offset.reset` setting dekhi jati hai.

| Value | Matlab |
|---|---|
| `latest` (default) | Ab ke baad aane wale records se |
| `earliest` | Jo sabse purana bacha hai, wahan se |

Ek aam galti: Producer ne pehle records bhej diye, Consumer baad me chalaya, aur kuch nahi aaya. Wajah `latest` hai.

---

## 6. Consumer Group

### Problem

Email Service akeli app itne records nahi sambhal pa rahi. Tumne uski **3 copies** chala di. Agar teeno har record padhein, toh user ko **3 mail** jayengi. Hume chahiye ki teeno kaam **baant** lein.

### Samjho

Ek team ko 3 kamre saaf karne hain. Sab ek-ek kamra lete hain, koi kamra do baar saaf nahi hota.

**Isi cheez ka asli naam hai Consumer Group.**
(Example sirf samjhane ke liye tha. Aage se hum sirf Consumer Group bolenge.)

**Consumer Group** un Consumers ka samooh hai jinka `group.id` same hai. Kafka Topic ke **Partitions** unme baant deta hai.

**Niyam:** ek group ke andar ek Partition **ek hi Consumer** ko milta hai.

Ye niyam kyu? Agar do Consumers ek hi Partition padhein, toh kram aur "kahan tak padha" dono gadbada jayenge.

```text
Topic (3 partitions)      Group: email-service

P0 ────────────────────> Consumer A
P1 ────────────────────> Consumer B
P2 ────────────────────> Consumer C
```

### Ginti badlo toh kya hoga (3 partitions)

```text
1 Consumer:   A ← P0, P1, P2
2 Consumers:  A ← P0, P1      B ← P2
3 Consumers:  A ← P0          B ← P1       C ← P2
4 Consumers:  A ← P0          B ← P1       C ← P2       D ← (khali)
```

Isliye ek group me **kaam karne wale Consumers Partitions se zyada nahi** ho sakte. 10 Consumers chahiye toh kam se kam 10 Partitions chahiye.

### Alag groups

Har group apna **alag Committed Offset** rakhta hai. Isliye har group ko saare records milte hain, apni speed se.

```text
Partition 0:  [0][1][2][3][4][5][6][7]
                       ▲           ▲
          analytics-service    email-service
          (dheere, offset 3)   (tez, offset 7)
```

Analytics dheere hai, toh Email par koi asar nahi.

| Chahiye | Kya karo |
|---|---|
| Ek service ki copies kaam **baantein** | Same `group.id` |
| Alag services ko **sab** records milein | Alag `group.id` |

### Rebalance

Group me Consumer juda, band hua ya crash hua, toh Partitions **dobara baante** jate hain. Ise **Rebalance** kehte hain.

```text
Pehle:   A ← P0    B ← P1    C ← P2
B crash
Baad:    A ← P0, P1          C ← P2
```

A ab P1 ko **Committed Offset se** padhta hai. B ne jo kaam kiya par commit nahi kiya, wo dobara hoga. Rebalance ke dauran processing kuch der ruk sakti hai.

(Kafka 4 me **Share Groups** naam ka naya tareeka bhi hai, jisme ek Partition ke records kai Consumers me bant sakte hain. Pehle Consumer Group pakka karo.)

---

## 7. Retention: record kab hatega?

Padhne se nahi hatta, toh disk kabhi toh bharegi. Isliye har Topic par **niyam** lagta hai.

| Niyam | Kya hota hai | Kab kaam aata hai |
|---|---|---|
| **Time** | Purane records hata do. Default **7 din** | Normal events |
| **Size** | Had se bada ho toh purana hatao | Disk bachani ho |
| **Compaction** | Har key ki **latest** value rakho | Jaise har user ka aakhri address |

Matlab replay **hamesha** ke liye nahi hai. 7 din wale Topic me 10 din purana order nahi milega.

---

## 8. Poora flow ek saath

Order 101 place hua. Topic `order-placed` me 3 Partitions hain.

| Step | Kya hua |
|---|---|
| 1 | Order Service ne record banaya: key `order-101`, value me order ki details |
| 2 | Producer ne key se tay kiya: **P1** |
| 3 | Record P1 ke **leader** Broker ke paas gaya |
| 4 | Leader ne Log ke aakhir me joda. Mila **offset 7** |
| 5 | Followers ne copy kar li |
| 6 | Email group me jis Consumer ke paas P1 hai, usne Kafka se **maanga** aur offset 7 padha |
| 7 | Mail bheji, phir **offset 8** commit kiya |
| 8 | Record Kafka me **abhi bhi hai** |
| 9 | Inventory group ne wahi record apni speed se padha |

Step 6 me farak dekho: Kafka me Consumer **khud maangta** hai (pull). RabbitMQ me Broker khud **bhejta** tha (push).

---

## Common confusion

| Galat samajh | Sahi baat |
|---|---|
| Padhte hi record delete | Retention tak rehta hai |
| Poore Topic me kram pakka | Sirf ek Partition ke andar |
| Zyada Consumers = hamesha tez | Partitions se zyada bekaar baithenge |
| Offset poore Topic ka number hai | Har Partition ka apna |
| Do groups records baant lenge | Har group ko sab milte hain |

---

## Quick Revision

| Concept | Ek line |
|---|---|
| Kafka | Events ko Log me rakhne wala server |
| Log | Aakhir me judne wali list |
| Broker | Ek Kafka server |
| Topic | Records ki category |
| Partition | Topic ka tukda, alag Log |
| Key | Same key, same Partition |
| Offset | Partition me record ka number |
| Committed Offset | Agli baar kahan se padhna hai |
| Consumer Group | Partitions baantne wali team |
| Rebalance | Partitions ka dobara batwara |
| Retention | Record kab tak rahe |

---

## Agla step

6 Partitions aur ek group me 4 Consumers hain. Kise kitne Partitions milenge? Phir socho ek Consumer crash ho jaye toh kya hoga. Paper par banao.
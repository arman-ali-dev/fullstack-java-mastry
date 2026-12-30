# RabbitMQ vs Kafka

**Versions:** RabbitMQ 4.x, Apache Kafka 4.x
**Sirf theory.**
**Pehle padho:** RabbitMQ aur Kafka wale notes.

---

## 1. Ye comparison kyu

Dono ek hi badi problem hal karte hain: ek service doosri ko **seedha call kiye bina** khabar de. Tumne dono par `OrderPlacedEvent` bheja. Bahar se kaam same dikha.

Toh project me kaunsa lein? Iska jawab andar ki soch ke farak me hai.

---

## 2. Asli farak: message ke saath kya hota hai

**RabbitMQ (normal Queue):** message ek **kaam** hai. Kisi Consumer ne kiya, ack diya, message hat gaya.

```text
Queue:  [m1][m2][m3]
         m1 → Consumer → ack → m1 delete
Queue:      [m2][m3]
```

**Kafka:** record ek **ghatna ka hisaab** hai. Padhne se kuch nahi hatta. Har group bas apna number (Offset) aage badhata hai.

```text
Log:  [r0][r1][r2][r3]
               ▲       ▲
          analytics   email
```

Baaki zyadatar farak isi ek baat se nikalte hain.

---

## 3. Message raasta kaise dhoondhta hai

**RabbitMQ me Broker samajhdaar hai.** Producer Exchange ko deta hai, aur Exchange rules dekh kar tay karta hai ki kis-kis Queue me jaye.

```text
                         ┌─ "order.india.*" ──> india.queue
Producer → TopicExchange ┤
                         └─ "order.#" ───────> audit.queue
```

**Kafka me Broker seedha hai.** Producer Topic chunta hai, key se Partition tay hota hai. Koi routing rules nahi. Consumer ko sirf kuch records chahiye toh wo padh kar khud chhaanta hai.

Jab message ko **conditions ke hisaab se** alag jagah bhejna ho, RabbitMQ aasan hai.

---

## 4. Ek hi event kai services ko

Order Placed: Email aur Analytics dono ko chahiye.

**RabbitMQ:** har service ki **apni Queue**, sab ek Exchange se bound. Har Queue me message ki apni copy.

**Kafka:** ek hi Topic. Har service ka **apna group**. Data ek baar likha hai.

Kal nayi Fraud Service aayi:

- RabbitMQ: nayi Queue banegi, aur use **ab ke baad** ke messages milenge.
- Kafka: naya group, aur Retention me bache **purane records bhi** padh sakti hai.

---

## 5. Kaam baantna (scaling)

**RabbitMQ:** ek Queue par jitne chaho Consumers lagao. Jo khali hai use agla message milta hai.

```text
Queue [m1..m100] → C1, C2, C3 ... C20
```

Ek message bahut lamba hai, toh baaki Consumers doosre messages lete rehte hain.

**Kafka (Consumer Group):** kaam **Partitions** se bantta hai. 3 Partitions hain toh group me max 3 kaam karenge. Ek Partition me koi record atka, toh uske peeche wale sab rukenge.

Lambe aur alag alag time wale kaam (jaise PDF banana, video convert karna) ke liye RabbitMQ ka tareeka zyada fit hai.

---

## 6. Kram (ordering)

**Kafka:** ek Partition ke andar kram pakka. Same `orderId` key do, toh us order ke events kram se milenge.

**RabbitMQ:** Queue me messages kram se aate hain, par **kai Consumers** lagate hi process hone ka kram aage peeche ho sakta hai. Requeue se bhi badal sakta hai. Pakka kram chahiye toh ek Queue par ek active Consumer rakhna padta hai, jisse speed ghatti hai.

---

## 7. Speed

Kafka **bahut bade lagataar data** ke liye bana hai: sequential disk likhna, batching, Partitions. RabbitMQ aam business apps ke load ko aaram se sambhalta hai aur ek-ek message ko jaldi pahunchane me achha hai.

Sirf "Kafka fast hai" bol kar mat chuno. Pehle poochho: mere app me har second kitne messages aayenge? Zyadatar chhote projects me dono kaafi hain.

---

## 8. Fail message ka kya

**RabbitMQ:** pehle se sahulat hai. Message reject karo, aur **Dead Letter Exchange** use alag Queue me bhej deta hai.

**Kafka (Consumer Group):** Broker ek record ko alag se reject nahi karta. Retry aur **Dead Letter Topic** application side par banate hain (Spring Kafka isme madad karta hai).

Detail agle topic "Handling Failures" me.

---

## 9. Lines ab thodi dhundhli ho rahi hain

"RabbitMQ me replay nahi hota" aur "Kafka queue ki tarah nahi chal sakta" ab poori tarah sahi nahi.

- **RabbitMQ Streams:** ek alag Queue type jo Log ki tarah chalta hai. Padhne se message nahi hatta, aur replay hota hai.
- **Kafka Share Groups:** kai Consumers ek hi Partition ke records baant sakte hain, aur har record ka alag ack hota hai. Iske badle Partition wali kram guarantee nahi rehti.

Interview me bolo: "RabbitMQ ki **normal Queue** message hata deti hai, aur Kafka ka **normal Consumer Group** Partition se kaam baant-ta hai."

---

## 10. Ek nazar me

| Baat | RabbitMQ (Queue) | Kafka (Consumer Group) |
|---|---|---|
| Soch | Kaam ki line | Ghatnao ka Log |
| Padhne ke baad | Hat jata hai | Retention tak rehta hai |
| Replay | Nahi | Haan |
| Routing | Exchange ke rules | Topic aur key |
| Delivery | Broker bhejta hai (push) | Consumer maangta hai (pull) |
| Scaling ki had | Consumers badhao | Partitions jitni |
| Kram | Kai Consumers me bigad sakta hai | Partition ke andar pakka |
| Fail message | Dead Letter Exchange | Dead Letter Topic (app side) |

---

## 11. Kab kya chuno

| Situation | Chuno | Kyu |
|---|---|---|
| Order ke baad mail / SMS bhejni hai | RabbitMQ | Seedha kaam, ho gaya toh khatam |
| Bhaari background jobs | RabbitMQ | Jo khali hai wo agla kaam le |
| Conditions se routing | RabbitMQ | Exchange rules |
| Ek event kai teams padhein, baad me nayi bhi | Kafka | Data bacha rehta hai |
| Clickstream, logs, lagataar bhaari data | Kafka | Bade load ke liye bana |
| Purana data dobara process karna | Kafka | Replay |

Bade systems me dono saath bhi chalte hain: events ke liye Kafka, background kaam ke liye RabbitMQ.

---

## Interview jawab (chhota, English)

> RabbitMQ is a message broker focused on routing and task queues. A message is removed after the consumer acknowledges it. Kafka is a distributed log. Records stay for a retention period, so consumers can replay them. I would use RabbitMQ for background tasks and Kafka for high-volume event streams that many services read.

---

## Quick Revision

| Concept | Ek line |
|---|---|
| Queue | Ack ke baad message gaya |
| Log | Padhne ke baad bhi record raha |
| Smart routing | RabbitMQ Exchange |
| Replay | Kafka ka Offset peeche karo |
| RabbitMQ Streams | RabbitMQ me Log jaisa Queue type |
| Share Groups | Kafka me Queue jaisa padhna |

---

## Agla step

Apne e-commerce project ke 3 kaam likho aur har ek ke liye chuno: RabbitMQ ya Kafka, aur ek line me wajah.
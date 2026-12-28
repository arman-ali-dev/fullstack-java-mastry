# RabbitMQ: Implementation (Spring Boot 4.2)

**Versions:** Java 21, Spring Boot **4.2.x**, RabbitMQ **4.x**, Docker Desktop, Windows
**Verify status:** Code run karke test nahi kiya hai.

- [ ] 1. Setup RabbitMQ
- [ ] 2. Configure Exchange, Queue & Binding
- [ ] 3. Create Event Contract
- [ ] 4. Implement Publisher & Consumer
- [ ] 5. Demo

## Hum kya bana rahe hain

```text
order-service (8080)                                   notification-service (8083)
   Publisher                                                 Consumer
      |                                                          ^
      |  routing key: order.placed                               |
      v                                                          |
 [ order.exchange ] ---- binding: order.placed ----> [ notification.queue ]
      \________________________ RabbitMQ ________________________/
```

---

# 1. Setup RabbitMQ

`docker-compose.yml`:

```yaml
services:
  rabbitmq:
    image: rabbitmq:4-management
    container_name: rabbitmq
    ports:
      - "5672:5672"
      - "15672:15672"
```

| Line                    | Matlab                                                                                 |
| ----------------------- | -------------------------------------------------------------------------------------- |
| `rabbitmq:4-management` | RabbitMQ version 4, **browser screen ke saath**. Sirf `rabbitmq:4` me screen nahi hoti |
| `5672`                  | **Apps** is port par connect karti hain (AMQP)                                         |
| `15672`                 | **Tum** browser me is port par screen dekhte ho                                        |

```bash
docker compose up -d
```

**Dikhna chahiye:** `http://localhost:15672` par login: `guest` / `guest`.
**Na dikhe toh:** 30 second ruko, phir `docker compose logs rabbitmq`.

## Dependency (dono services me)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-rabbitmq</artifactId>
</dependency>
```

Ye deta hai: `RabbitTemplate` (bhejne ke liye) aur `@RabbitListener` (lene ke liye). `spring-boot-starter-webmvc` bhi dono me rakho.

## `application.yml`: order-service

```yaml
server:
  port: 8080

spring:
  application:
    name: order-service
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
```

| Property                   | Matlab                                            | Na do toh   |
| -------------------------- | ------------------------------------------------- | ----------- |
| `spring.rabbitmq.host`     | RabbitMQ kis machine par hai                      | `localhost` |
| `spring.rabbitmq.port`     | AMQP port. **15672 mat likhna**, wo screen ka hai | `5672`      |
| `spring.rabbitmq.username` | Login naam                                        | `guest`     |
| `spring.rabbitmq.password` | Login password                                    | `guest`     |

## `application.yml`: notification-service

```yaml
server:
  port: 8083

spring:
  application:
    name: notification-service
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
    listener:
      simple:
        default-requeue-rejected: false
        prefetch: 10
        concurrency: 2
        max-concurrency: 5
```

| Property                          | Matlab                                                                                                                                                                                                                |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `listener`                        | Message **lene wali** side ki settings                                                                                                                                                                                |
| `simple`                          | Spring ka default listener container. (Container = wo hissa jo Queue se message laakar tumhara method chalata hai)                                                                                                    |
| `default-requeue-rejected: false` | Method me exception aaye toh message Queue me **wapas mat daalo**. Default `true` hai, jisse wahi message baar baar ghoomta hai. Dhyan: `false` karne par fail message **hat jata hai** (Dead Letter Queue na ho toh) |
| `prefetch: 10`                    | Har Consumer ke paas ek baar me **max 10 bina-ack** messages                                                                                                                                                          |
| `concurrency: 2`                  | Shuru me is Queue par **2 Consumers**                                                                                                                                                                                 |
| `max-concurrency: 5`              | Load badhe toh **5 tak** Consumers                                                                                                                                                                                    |

---

# 2. Configure Exchange, Queue & Binding

Yaad karo:

- **Exchange** message leta aur bhejta hai
- **Queue** message rakhta hai
- **Binding** dono ko jodta hai

## Kaun kya banayega?

| Service              | Kya declare karti hai      | Kyu                                             |
| -------------------- | -------------------------- | ----------------------------------------------- |
| order-service        | Sirf Exchange              | Publisher ko Queue ka pata hone ki zarurat nahi |
| notification-service | Exchange + Queue + Binding | Queue uski apni hai                             |

(Declare karna = RabbitMQ se kehna "ye cheez nahi hai toh bana do".)

## order-service: `RabbitConfig.java`

```java
import org.springframework.amqp.core.TopicExchange;
import org.springframework.amqp.support.converter.JacksonJsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitConfig {

    public static final String EXCHANGE = "order.exchange";
    public static final String ROUTING_KEY = "order.placed";

    @Bean
    TopicExchange orderExchange() {
        return new TopicExchange(EXCHANGE, true, false);
    }

    @Bean
    MessageConverter messageConverter() {
        return new JacksonJsonMessageConverter();
    }
}
```

| Code               | Matlab                                                                   |
| ------------------ | ------------------------------------------------------------------------ |
| `TopicExchange`    | Topic type ka Exchange, routing key pattern se match karta hai           |
| `EXCHANGE`         | RabbitMQ me Exchange ka naam                                             |
| pehla `true`       | **durable**: RabbitMQ restart ho toh bhi Exchange rahe                   |
| `false`            | **autoDelete** band: koi use na kare toh bhi delete mat karo             |
| `MessageConverter` | RabbitMQ sirf **bytes** samajhta hai. Ye object ko JSON bytes banata hai |

## notification-service: `RabbitConfig.java`

```java
import org.springframework.amqp.core.Binding;
import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.Queue;
import org.springframework.amqp.core.QueueBuilder;
import org.springframework.amqp.core.TopicExchange;
import org.springframework.amqp.support.converter.JacksonJsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitConfig {

    public static final String EXCHANGE = "order.exchange";
    public static final String QUEUE = "notification.queue";
    public static final String ROUTING_KEY = "order.placed";

    @Bean
    TopicExchange orderExchange() {
        return new TopicExchange(EXCHANGE, true, false);
    }

    @Bean
    Queue notificationQueue() {
        return QueueBuilder.durable(QUEUE).build();
    }

    @Bean
    Binding notificationBinding(Queue notificationQueue, TopicExchange orderExchange) {
        return BindingBuilder.bind(notificationQueue)
                .to(orderExchange)
                .with(ROUTING_KEY);
    }

    @Bean
    MessageConverter messageConverter() {
        return new JacksonJsonMessageConverter();
    }
}
```

| Code                          | Matlab                                               |
| ----------------------------- | ---------------------------------------------------- |
| `QueueBuilder.durable(QUEUE)` | Is naam ki **durable** Queue                         |
| `BindingBuilder.bind(queue)`  | Is Queue ko jodo                                     |
| `.to(orderExchange)`          | Is Exchange se                                       |
| `.with(ROUTING_KEY)`          | Is key wale messages ke liye. Ye **Binding Key** hai |

Exchange dono services me likha hai. Settings **same** honi chahiye, warna `PRECONDITION_FAILED` error aata hai.

---

# 3. Create Event Contract

**Event Contract** = Publisher aur Consumer ke beech **tay kiya hua data ka shape**: kaunse fields, kis naam se, kis type ke.

Dono services me ye record banao:

```java
import java.math.BigDecimal;

public record OrderPlacedEvent(
        String eventId,
        Long orderId,
        String customerEmail,
        BigDecimal amount) {
}
```

| Field           | Kyu                                                                            |
| --------------- | ------------------------------------------------------------------------------ |
| `eventId`       | Har Event ki alag pehchaan. Duplicate message pakadne me kaam aati hai         |
| `orderId`       | Kaunsa order                                                                   |
| `customerEmail` | Consumer ko mail ke liye chahiye. Wapas Order Service ko call nahi karni padti |
| `amount`        | Paison ke liye `BigDecimal`                                                    |

RabbitMQ par message aisa jata hai:

```json
{
  "eventId": "3f2a...",
  "orderId": 101,
  "customerEmail": "a@test.com",
  "amount": 499.0
}
```

**Contract ke niyam:**

- Field ka **naam dono taraf same**. Publisher `orderId` bheje aur Consumer `id` padhe, toh `null` aayega.
- Naya field jodna aam taur par safe hai. Field ka naam badalna ya hatana Consumer ko tod sakta hai.
- Package names alag ho sakte hain. `@RabbitListener` method ke parameter se Spring type samajh leta hai.

---

# 4. Implement Publisher & Consumer

## Publisher (order-service)

`OrderController.java`:

```java
import java.math.BigDecimal;
import java.util.UUID;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {

    private final RabbitTemplate rabbitTemplate;

    public OrderController(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    @PostMapping("/orders/{id}")
    public String placeOrder(@PathVariable("id") Long id) {
        OrderPlacedEvent event = new OrderPlacedEvent(
                UUID.randomUUID().toString(),
                id,
                "customer@test.com",
                new BigDecimal("499.00"));

        rabbitTemplate.convertAndSend(
                RabbitConfig.EXCHANGE,
                RabbitConfig.ROUTING_KEY,
                event);

        return "Order placed: " + id;
    }
}
```

| Code             | Matlab                                            |
| ---------------- | ------------------------------------------------- |
| `RabbitTemplate` | RabbitMQ ko message bhejne wala Spring object     |
| `convertAndSend` | Pehle **convert** (object se JSON), phir **send** |
| 1st argument     | Kis Exchange ko                                   |
| 2nd argument     | Kis routing key se                                |
| 3rd argument     | Kya bhejna hai                                    |

Publisher ko Queue ya Consumer ka naam pata hi nahi. `convertAndSend` Consumer ke kaam ka wait **nahi** karta.

## Consumer (notification-service)

`OrderEventListener.java`:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Component
public class OrderEventListener {

    private static final Logger log = LoggerFactory.getLogger(OrderEventListener.class);

    @RabbitListener(queues = RabbitConfig.QUEUE)
    public void handle(OrderPlacedEvent event) {
        log.info("Mail bhej rahe: order={}, email={}",
                event.orderId(), event.customerEmail());
    }
}
```

| Code                 | Matlab                                                                  |
| -------------------- | ----------------------------------------------------------------------- |
| `@RabbitListener`    | Is Queue par nazar rakho, message aaye toh ye method chalao             |
| `queues = ...`       | Kaunsi **Queue**. Yahan Exchange ka naam nahi aata                      |
| parameter `event`    | JSON apne aap is object me badal jata hai                               |
| method normal khatam | Spring **ack** bhejta hai, message hat jata hai                         |
| method me exception  | Spring **reject** karta hai. Hamari setting se wapas Queue me nahi jata |

---

# Poora Flow: ek message publish hone par kya hota hai

## Pehle: app start hote waqt

```text
1. notification-service start hoti hai → RabbitMQ se Connection banati hai
2. Exchange, Queue, Binding declare hote hain (nahi hain toh bante hain)
3. @RabbitListener ke 2 Consumers "notification.queue" par subscribe karte hain
4. Ab wo message ka intezaar karte hain
```

order-service apna Connection **pehli baar message bhejte waqt** banati hai, aur tabhi apna Exchange declare karti hai.

## Ab: `POST /orders/101`

```text
Client        order-service          RabbitMQ                          notification-service
  |  POST          |                    |                                       |
  |--------------->|                    |                                       |
  |                | 1. Event banaya    |                                       |
  |                | 2. JSON me badla   |                                       |
  |                |--3. publish------->|                                       |
  |<--4. response--|                    | 5. Exchange ne Binding check ki       |
  |                |                    | 6. message Queue me rakha             |
  |                |                    |---7. ek Consumer ko deliver---------->|
  |                |                    |                                       | 8. JSON → object
  |                |                    |                                       | 9. handle() chala
  |                |                    |<--10. ack-----------------------------|
  |                |                    | 11. message delete                    |
```

| Step | Kya hua                                                                                                           |
| ---- | ----------------------------------------------------------------------------------------------------------------- |
| 1    | Controller ne `OrderPlacedEvent` banaya                                                                           |
| 2    | `JacksonJsonMessageConverter` ne object ko JSON bytes banaya, aur header me `content_type: application/json` joda |
| 3    | `RabbitTemplate` ne Channel par message `order.exchange` ko diya, routing key `order.placed` ke saath             |
| 4    | Client ko jawab mil gaya. **Ye Consumer ka wait nahi karta**                                                      |
| 5    | Exchange ne routing key `order.placed` ko Binding Key se milaya. Match hua                                        |
| 6    | Message `notification.queue` me gaya. State: **Ready**                                                            |
| 7    | 2 Consumers me se **sirf ek** ko mila. State: **Unacked**                                                         |
| 8    | JSON wapas `OrderPlacedEvent` bana                                                                                |
| 9    | Tumhara code chala                                                                                                |
| 10   | Method bina error khatam, toh Spring ne ack bheja                                                                 |
| 11   | RabbitMQ ne message Queue se hata diya                                                                            |

**Dhyan do:** `Order placed: 101` response ka matlab ye **nahi** ki mail chali gayi. Itna bhi pakka nahi ki RabbitMQ ne message sambhal liya. Wo pakka karne ke liye **Publisher Confirm** lagta hai, jo is demo me on nahi hai.

---

# TopicExchange hi kyu use kiya?

Seedhi baat: is demo me sirf ek routing key (`order.placed`) hai, toh **DirectExchange se bhi bilkul same kaam ho jata.** Topic isliye liya taaki aage badalna aasan rahe.

Kal ye zarurat aa sakti hai:

```text
order.placed      order.cancelled      order.shipped
```

| Service      | Chahiye                | Binding Key    |
| ------------ | ---------------------- | -------------- |
| Notification | Sirf naye orders       | `order.placed` |
| Audit        | Order ka **har** event | `order.#`      |

Topic Exchange me Audit service bas apni Queue `order.#` se bind karegi. **order-service me koi badlav nahi.**

| Exchange   | Is demo me chalta? | Kami                                                                         |
| ---------- | ------------------ | ---------------------------------------------------------------------------- |
| **Direct** | Haan               | "Saare order events" ke liye har key ki alag Binding banani padegi           |
| **Fanout** | Haan               | Routing key dekhta hi nahi. `order.cancelled` bhi Notification ko mil jayega |
| **Topic**  | Haan               | Pattern likhne me galti ho sakti hai                                         |

> Interview me aise bolo: "Exact ek key ke liye Direct kaafi hai. Maine Topic isliye liya kyunki aage naye order events aur naye consumers pattern se jud sakte hain."

---

# 5. Demo

### Step 1: Chalao

Is order me: **RabbitMQ → notification-service → order-service**.

Pehli baar Consumer pehle chalana zaruri hai, kyunki Queue wahi banata hai. Queue na ho toh message **gayab** ho jata hai.

### Step 2: Screen check karo

`http://localhost:15672`

| Tab                       | Kya dikhna chahiye                       |
| ------------------------- | ---------------------------------------- |
| Exchanges                 | `order.exchange` (type: topic)           |
| Queues and Streams        | `notification.queue`, Consumers: **2**   |
| order.exchange → Bindings | `notification.queue`, key `order.placed` |

### Step 3: Order bhejo

```powershell
curl.exe -X POST http://localhost:8080/orders/101
```

(Mac/Linux me `curl`.)

**Expected:**

```text
order-service response : Order placed: 101
notification-service log: Mail bhej rahe: order=101, email=customer@test.com
```

**Na dikhe toh:** Binding Key aur routing key same hai? Exchange ka naam dono me same hai?

### Step 4: Consumer band karke bhejo

notification-service **band** karo, 3 orders bhejo.

**Expected:** response turant aayega. Screen par `notification.queue` me **Ready: 3**.

Consumer chalu karo. Teeno logs aayenge, **Ready: 0**.

Yahi Asynchronous Communication ka asli fayda hai.

### Step 5: Failure dekho

`handle` method ki pehli line me jodo:

```java
if (event.orderId() == 999) {
    throw new IllegalStateException("Mail server down");
}
```

`/orders/999` bhejo.

**Expected:** error ek baar log hoga, message Queue me wapas nahi aayega. Matlab wo **kho gaya**. Ise bachane ka tareeka Dead Letter Queue hai, jo failure handling topic me aayega.

---

## Common errors / dikkatein

| Error / dikkat                  | Wajah                        | Fix                                |
| ------------------------------- | ---------------------------- | ---------------------------------- |
| `Connection refused`            | RabbitMQ band                | `docker compose up -d`             |
| `ACCESS_REFUSED`                | Login galat                  | username/password check karo       |
| Message gayab                   | Queue/Binding nahi bani      | Consumer pehle chalao              |
| `no queue 'notification.queue'` | Queue declare nahi hui       | `RabbitConfig` scan ho raha hai?   |
| `PRECONDITION_FAILED`           | Same naam, alag settings     | Purani cheez screen se delete karo |
| Conversion error                | Ek taraf JSON converter nahi | Dono me `MessageConverter` bean    |
| Fields `null`                   | Contract ke naam alag        | Field names milao                  |

---

## Quick Revision

| Concept                        | Ek line                              |
| ------------------------------ | ------------------------------------ |
| `spring-boot-starter-rabbitmq` | Boot 4.2 ka RabbitMQ starter         |
| `TopicExchange`                | Pattern se route karne wala Exchange |
| `QueueBuilder.durable`         | Restart me bachne wali Queue         |
| `BindingBuilder`               | Queue ko Exchange se jodta hai       |
| Event Contract                 | Data ka tay shape                    |
| `RabbitTemplate`               | Publisher ka tool                    |
| `@RabbitListener`              | Consumer method                      |
| `prefetch`                     | Bina-ack messages ki limit           |
| `concurrency`                  | Kitne Consumers                      |

---

## Agla step

notification-service me `concurrency: 1` karo aur listener me `Thread.sleep(3000)` daalo. 5 orders bhejkar screen par **Ready** aur **Unacked** dekho.

# Stripe Payment (Test Mode): sabse aasan tareeka

**Tareeka:** Stripe Checkout. Payment ka page **Stripe khud dikhata hai**, tumhe card form nahi banana.
**Maana hai:** Spring Boot (monolith) + React, aur `Order` entity me `id`, `total` (BigDecimal) aur `status`.
**Verify status:** Code run karke test nahi kiya hai.

## Flow

```text
1. User "Pay" dabata hai
2. Backend Stripe par ek Checkout Session banata hai, jawab me URL milta hai
3. Browser us URL par jata hai, user Stripe ke page par pay karta hai
4. Stripe user ko tumhare success page par wapas bhejta hai
5. Backend Stripe se poochta hai "sach me paid?" → order PAID
```

**Checkout Session** matlab ek payment ki baithak, jisme likha hai kitna paisa aur kaam ke baad kahan lautna hai.

Is tareeke me sirf **secret key** (`sk_test_...`) chahiye.

---

## Step 1: Dependency

```xml
<dependency>
    <groupId>com.stripe</groupId>
    <artifactId>stripe-java</artifactId>
    <version>34.2.0</version>
</dependency>
```

## Step 2: Config

`application.yml`:

```yaml
stripe:
  secret-key: ${STRIPE_SECRET_KEY}
  currency: inr

app:
  frontend-url: http://localhost:5173
```

| Property            | Matlab                                                                           |
| ------------------- | -------------------------------------------------------------------------------- |
| `stripe.secret-key` | Stripe ka password. Sirf backend me                                              |
| `stripe.currency`   | Kis currency me paisa lena hai. Account ke hisaab se badlo (`cad`, `gbp`, `usd`) |
| `app.frontend-url`  | React kahan chal raha hai, taaki Stripe wahan wapas bheje                        |

Ye teeno naam humne khud rakhe hain.
Key IntelliJ me daalo: **Run → Edit Configurations → Environment variables** → `STRIPE_SECRET_KEY=sk_test_...`

## Step 3: Order entity me ek field

```java
private String stripeSessionId;   // getter, setter bhi
```

`ddl-auto=update` nahi hai toh column add karo: `stripe_session_id VARCHAR(255)`.

## Step 4: `PaymentService.java`

```java
import com.stripe.StripeClient;
import com.stripe.exception.StripeException;
import com.stripe.model.checkout.Session;
import com.stripe.param.checkout.SessionCreateParams;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PaymentService {

    private final OrderRepository orderRepository;
    private final StripeClient stripe;
    private final String currency;
    private final String frontendUrl;

    public PaymentService(OrderRepository orderRepository,
                          @Value("${stripe.secret-key}") String secretKey,
                          @Value("${stripe.currency}") String currency,
                          @Value("${app.frontend-url}") String frontendUrl) {
        this.orderRepository = orderRepository;
        this.stripe = new StripeClient(secretKey);
        this.currency = currency;
        this.frontendUrl = frontendUrl;
    }

    @Transactional
    public String start(Long orderId) throws StripeException {
        Order order = orderRepository.findById(orderId).orElseThrow();

        long amount = order.getTotal().movePointRight(2).longValueExact();

        var product = SessionCreateParams.LineItem.PriceData.ProductData.builder()
                .setName("Order #" + orderId)
                .build();

        var price = SessionCreateParams.LineItem.PriceData.builder()
                .setCurrency(currency)
                .setUnitAmount(amount)
                .setProductData(product)
                .build();

        var params = SessionCreateParams.builder()
                .setMode(SessionCreateParams.Mode.PAYMENT)
                .addLineItem(SessionCreateParams.LineItem.builder()
                        .setPriceData(price)
                        .setQuantity(1L)
                        .build())
                .setSuccessUrl(frontendUrl + "/payment-success?orderId=" + orderId)
                .setCancelUrl(frontendUrl + "/payment-cancel")
                .build();

        Session session = stripe.v1().checkout().sessions().create(params);
        order.setStripeSessionId(session.getId());
        return session.getUrl();
    }

    @Transactional
    public boolean confirm(Long orderId) throws StripeException {
        Order order = orderRepository.findById(orderId).orElseThrow();

        Session session = stripe.v1().checkout().sessions()
                .retrieve(order.getStripeSessionId());

        if ("paid".equals(session.getPaymentStatus())) {
            order.setStatus("PAID");
            return true;
        }
        return false;
    }
}
```

| Code                             | Matlab                                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `StripeClient`                   | Stripe se baat karne wala object                                                                       |
| `movePointRight(2)`              | 499.00 → 49900. Stripe sabse chhoti unit (paise / cents) leta hai                                      |
| amount database se               | Frontend par bharosa nahi                                                                              |
| `setSuccessUrl` / `setCancelUrl` | Pay hone par / cancel karne par kahan lautna                                                           |
| `confirm` me `retrieve`          | Success page khulna saboot nahi hai, koi bhi URL type kar sakta hai. Isliye **Stripe se poochte hain** |

`status` enum hai toh `OrderStatus.PAID` likho.

## Step 5: `PaymentController.java`

```java
import com.stripe.exception.StripeException;
import java.util.Map;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/payments")
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    @PostMapping("/{orderId}")
    public Map<String, String> start(@PathVariable("orderId") Long orderId)
            throws StripeException {
        return Map.of("url", paymentService.start(orderId));
    }

    @PostMapping("/{orderId}/confirm")
    public Map<String, Boolean> confirm(@PathVariable("orderId") Long orderId)
            throws StripeException {
        return Map.of("paid", paymentService.confirm(orderId));
    }
}
```

Login wala app hai toh check karo ki order **usi user** ka hai.

## Step 6: React

`PayButton.jsx`:

```jsx
export default function PayButton({ orderId }) {
  const pay = async () => {
    const res = await fetch(`/api/payments/${orderId}`, { method: "POST" });
    if (!res.ok) return alert("Payment shuru nahi hua");
    const data = await res.json();
    window.location.href = data.url;
  };

  return <button onClick={pay}>Pay Now</button>;
}
```

`PaymentSuccess.jsx`:

```jsx
import { useEffect, useState } from "react";
import { useSearchParams } from "react-router-dom";

export default function PaymentSuccess() {
  const [params] = useSearchParams();
  const [message, setMessage] = useState("Check kar rahe hain...");

  useEffect(() => {
    fetch(`/api/payments/${params.get("orderId")}/confirm`, { method: "POST" })
      .then((res) => (res.ok ? res.json() : Promise.reject()))
      .then((data) =>
        setMessage(data.paid ? "Payment ho gayi" : "Payment pending"),
      )
      .catch(() => setMessage("Check nahi ho paya"));
  }, [params]);

  return <h2>{message}</h2>;
}
```

Router me `/payment-success` aur `/payment-cancel` dono route jodo.
JWT use karte ho toh `fetch` me `Authorization` header bhejo. Backend alag port par hai toh Vite proxy ya CORS lagao.

## Step 7: Test

Stripe ke page par:

| Field       | Kya daalo             |
| ----------- | --------------------- |
| Card number | `4242 4242 4242 4242` |
| Expiry      | Koi bhi aage ki date  |
| CVC         | Koi bhi 3 digit       |

Phir success page par `Payment ho gayi` aur database me `PAID` dikhna chahiye.

---

## Common errors / dikkatein

| Error                           | Wajah                                                        | Fix                                    |
| ------------------------------- | ------------------------------------------------------------ | -------------------------------------- |
| `Invalid API Key`               | Key galat, ya `pk_` daal di                                  | `sk_test_` wali daalo                  |
| `Could not resolve placeholder` | Environment variable set nahi                                | Run Configuration check                |
| Currency ya amount wali error   | Account is currency ko allow nahi karta, ya amount bahut kam | `stripe.currency` aur total check karo |
| Success page 404                | React route nahi                                             | Route jodo                             |
| `401` / `403`                   | Spring Security                                              | Token aur security config check        |

## Quick Revision

| Cheez              | Ek line                    |
| ------------------ | -------------------------- |
| Secret key         | Backend ka password        |
| Checkout Session   | Ek payment ki details      |
| `session.getUrl()` | Stripe ka payment page     |
| `payment_status`   | `paid` ho tabhi order PAID |

## Agla step (baad me)

**Webhook**: user pay karke browser band kar de toh `confirm` call nahi hogi. Webhook me Stripe khud backend ko batata hai. Pehle ye chala lo.

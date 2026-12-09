#### 1. What is a monolith? What are its advantages?

A monolithic architecture is a software architecture in which all the major components of an application are developed and deployed as a single unit.
<br>
For example, an e-commerce application may have user, product, order, and payment modules, all running inside one Spring Boot application.
<br>
Its main advantages are:

1. It is easy to develop initially.
2. Testing and debugging are simpler.
3. Deployment is straightforward because we deploy only one application.
4. It has less operational complexity compared to microservices.

---

#### 2. Why does a monolith fail as the application grows?

As an application grows, a monolithic architecture can become difficult to maintain and scale.

There are several reasons:

1. Tight coupling between modules makes changes risky.
2. We cannot independently scale individual modules easily.
3. Even a small change may require rebuilding and redeploying the entire application.
4. The growing codebase becomes harder to understand, test, and maintain.

---

#### 3. What are microservices? What are their advantages and disadvantages?

Microservices is an architectural style in which a large application is divided into small, independent services.
<br>
Each service handles a specific business functionality and can be developed, deployed, and scaled independently.
<br>
For example, in an e-commerce application, we can have separate User, Product, Order, Payment, and Inventory services.
<br>

Advantages:

1. Independent deployment of services.
2. Independent scaling based on traffic.
3. Technology flexibility.
4. Database flexibility.

Disadvantages:

1. It becomes more difficult.
2. Testing and debugging is difficult.
3. In microservices we need to add extra infrastructure such as Monitoring, logging, service discovery and api gateway

---

#### 4. Monolith vs microservices: what is the difference?

The main difference between monolithic and microservices architecture is how an application is structured and deployed.
<br>
In a monolithic architecture, all the major modules, such as User, Product, Order, and Payment, are part of a single application and are deployed together.
<br>
In microservices architecture, these modules are divided into independent services, and each service can be developed, deployed, and scaled independently.

---

#### 5. When should you use microservices, and when should you avoid them?

We should use microservices when an application is large and complex, and different modules need independent development, deployment, and scaling. They are also useful when multiple teams are working on different business modules.
<br>
We should avoid microservices when the application is small.

---

#### 6. What are the main components of a microservices architecture?

The main components of a microservices architecture are: API Gateway, Microservices, Service Discovery, Database, Inter-Service Communication, Configuration Management, Monitoring and Logging

---

#### 7. What is inter-service communication?

Inter-service communication means how one microservice talks to another microservice.

---

#### 8. What is synchronous communication?

Synchronous communication means one service sends a request to another service and waits for its response.
<br>
We commonly use REST APIs, Spring Cloud OpenFeign, RestClient, and WebClient for synchronous communication in Spring Boot microservices.

---

#### 9. How do you call another service using RestTemplate?

In Spring Boot, we can use RestTemplate to call another microservice through REST APIs.
<br>
First, we create a RestTemplate bean and inject it into the service class.
<br>
Then, we use methods like getForObject() for GET requests, postForObject() for POST requests, and exchange() when we need more control over the HTTP request.

---

#### 10. How do you call another service using RestClient?

In Spring Boot, we can use RestClient to communicate with another microservice through REST APIs.
<br>
First, I create a RestClient bean using RestClient.builder() and inject it into my service class.
<br>
For a GET request, I use methods like get(), uri(), retrieve(), and body().
<br>
For a POST request, I use post() and body() to send data to another service.

---

#### 11. How do you call another service using FeignClient?

In Spring Boot microservices, we can use OpenFeign to communicate with another service.
<br>
OpenFeign is a declarative REST client, which means we only need to define an interface instead of writing HTTP request code manually.
<br>
First, I add the OpenFeign dependency and enable it using @EnableFeignClients.
<br>
Then, I create an xz interface using the @FeignClient annotation and define API methods using mappings like @GetMapping or @PostMapping.
<br>
Finally, I inject that interface into my service class and call its methods directly.

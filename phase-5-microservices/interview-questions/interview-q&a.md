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

---

#### 12. How do you configure timeouts, retry, logging and error handling in Feign?

1. Timeout: We use connectTimeout and readTimeout in application.yml to control how long Feign waits for a connection and a response.
2. Retry: We can configure a custom Retryer bean to retry failed requests. Spring Cloud OpenFeign disables retries by default.
3. Logging: We enable Feign logging using Logger.Level. It supports BASIC, HEADERS, and FULL logging levels.
4. Error Handling: We can implement the ErrorDecoder interface to handle HTTP error responses and convert them into custom exceptions. We can also use fallback or fallbackFactory to provide fallback responses when a service call fails.

---

#### 13. RestTemplate vs RestClient vs FeignClient: what is the difference, and when do you use which?

RestTemplate, RestClient, and FeignClient are used to communicate between microservices, but they work differently.

1. RestTemplate: It is an older synchronous HTTP client. We use methods like getForObject() and postForObject() to send requests. It is now in maintenance mode.
2. RestClient: It is a modern synchronous HTTP client introduced in Spring Framework 6.1. It provides a fluent API and is recommended for new synchronous HTTP calls.
3. FeignClient: It is a declarative HTTP client provided by Spring Cloud OpenFeign. We define an interface using annotations like @FeignClient, @GetMapping, and @PostMapping, and Spring generates the implementation automatically.

When to use which?

1. I use RestTemplate mainly in older projects.
2. I prefer RestClient for simple synchronous HTTP communication in new Spring applications.
3. I prefer FeignClient in microservices architecture because it reduces boilerplate code and integrates well with Eureka and Spring Cloud LoadBalancer.

---

#### 14. What problems come with hardcoded service URLs in microservices?

Hardcoding service URLs in microservices creates several problems.

1. Deployment issues: If a service URL or port changes, we need to update the URL and redeploy the application.
2. Scaling issues: If multiple instances of a service are running, a hardcoded URL usually points to only one instance.
3. Environment management: Development, testing, and production environments may have different URLs, which makes configuration difficult.

---

#### 15. What is service discovery?

Service Discovery is a mechanism that helps microservices find each other without hardcoding their IP addresses or URLs.
<br>
For example, suppose an Order Service needs to communicate with a Payment Service. Instead of writing the Payment Service URL manually, it can discover the service through a Service Registry.
<br>
Netflix Eureka is a popular service discovery tool. It provides a Service Registry.
<br>
Each microservice registers itself with the Eureka Server. When one service needs another service, it can find its available instances through Eureka.
<br>
We can also use Spring Cloud LoadBalancer to distribute requests among available instances.

---

#### 16. Client-side discovery vs server-side discovery: what is the difference?

---

#### 17. How do you set up a Eureka Server?

To set up a Eureka Server in Spring Boot, I follow these steps:

1. First, I create a separate Spring Boot project and add the spring-cloud-starter-netflix-eureka-server dependency.
2. Then, I add the @EnableEurekaServer annotation to the main application class to enable Eureka Server functionality.
3. In application.yml, I configure the server port as 8761 and set register-with-eureka and fetch-registry to false because it is a standalone Eureka Server.
4. Finally, I run the application and access the Eureka Dashboard at http://localhost:8761.

Now, other microservices can register themselves with this Eureka Server and discover each other using their service names.

---

#### 18. What happens at startup, and what are heartbeats, eviction and the local cache in Eureka?

When a microservice starts, it registers itself with the Eureka Server by sending its service name, IP address, and port number.

There are four important concepts in Eureka:

1. Heartbeats: Eureka clients periodically send heartbeat signals to the server, usually every 30 seconds, to inform it that they are still running.
2. Eviction: If a service stops sending heartbeats, Eureka can remove that instance from the registry after the lease expiration period, which is normally around 90 seconds. However, Eureka's self-preservation mode can temporarily prevent eviction during network problems.
3. Local Cache: Eureka clients maintain a local cache of available service instances. This helps them discover and call other services without requesting the registry every time. The cache is periodically refreshed.

---

#### 19. How does a Feign client resolve a service name into an actual host:port?

When we use Feign with Eureka, we provide the service name instead of the actual URL.
<br>
For example, we use @FeignClient(name = "payment-service").
<br>
The process works like this:

1. First, Feign receives a request to call the Payment Service.
2. Spring Cloud LoadBalancer uses service discovery to get the available instances of the Payment Service.
3. Eureka provides the registered instances, including their IP addresses and port numbers.
4. LoadBalancer selects one instance from the available instances.
5. Finally, Feign sends the HTTP request to the selected instance's actual host and port.

---

#### 20. How does load balancing work?

Load balancing is the process of distributing incoming requests across multiple instances of a service.
<br>
For example, suppose we have three instances of Payment Service running. Instead of sending all requests to one instance, a Load Balancer distributes requests among all three instances.

---

#### 21. What is self-preservation mode in Eureka?

Self-Preservation Mode is a safety mechanism in Netflix Eureka that prevents healthy service instances from being removed from the registry during network problems.

---

#### 22. What happens if the Eureka Server goes down?

If the Eureka Server goes down, already running microservices do not immediately stop working.
<br>
Eureka Clients maintain a local cache of available service instances. So, they may continue communicating with other services using the cached information, as long as those instances are still reachable.
<br>
However, new service registrations and fetching fresh registry information may fail.

---

#### 23. What is resilience and fault tolerance?

Resilience means the ability of a system to handle failures, recover from them, and continue providing its services.
<br>
For example, if a Payment Service is temporarily unavailable, we can use retry, circuit breaker, or fallback mechanisms to handle the failure.
<br>
Fault Tolerance means the ability of a system to continue working even when one or more components fail.
<br>
For example, if one server instance fails, other available instances can continue handling user requests.
<br>
The main difference is that resilience focuses on handling and recovering from failures, while fault tolerance focuses on keeping the system running even when failures happen.

---

#### 24. What is a cascading failure?

A cascading failure occurs when the failure of one service causes other dependent services to fail as well.
<br>
For example, in a microservices application, if the Inventory Service becomes slow, the Payment Service may keep waiting for its response. This can consume resources and make the Payment Service slow. As a result, the Order Service may also become unavailable.
<br>
This chain reaction is called a cascading failure.
<br>
We can prevent cascading failures using techniques like Circuit Breaker, Timeout, Bulkhead, Retry, and Fallback.
<br>
In Spring Boot, we can use Resilience4j to implement these patterns.

---

#### 25. Why is a slow service more dangerous than a service that is down?

A slow service can be more dangerous than a completely down service because it keeps consuming system resources while processing requests.
<br>
For example, if the Payment Service is down, it may return an error immediately. The Order Service can handle that failure quickly.
<br>
But if the Payment Service is very slow, the Order Service keeps waiting for its response. Many waiting requests can consume threads and connections.
<br>
Eventually, the Order Service may also become slow or unavailable. This can cause a cascading failure.
<br>
We can prevent this using timeouts, circuit breakers, and bulkheads.

---

#### 26. What is a timeout, and how does TimeLimiter in Resilience4j work? Why must the method return CompletableFuture?

A timeout is the maximum time we allow an operation to complete. If the operation takes longer than that time, we consider it a timeout. If the operation takes longer than that time, we consider it a timeout.
<br>
In Resilience4j, TimeLimiter is used to limit the execution time of asynchronous operations.
<br>
In Spring Boot, we generally use CompletableFuture with the @TimeLimiter annotation.
<br>
We use CompletableFuture because it represents an asynchronous operation whose result will be available later. TimeLimiter monitors this future and triggers a timeout if it does not complete within the configured duration.

---

#### 27. HTTP client timeout vs TimeLimiter: what is the difference?

HTTP Client Timeout and TimeLimiter both handle timeouts, but they work at different levels.
<br>
HTTP Client Timeout controls how long an HTTP client waits to establish a connection or receive a response from another service.
<br>
TimeLimiter is a Resilience4j component that limits how long an asynchronous operation can take to complete.

---

#### 28. What is the Retry pattern? When should you retry and when not?

The Retry Pattern is a resilience technique in which a failed operation is executed again, hoping that a temporary problem will be resolved.
<br>
We should retry temporary failures like network issues, timeouts, and service unavailable errors.
<br>
We should not retry permanent failures like bad requests, authentication errors, authorization errors, or business validation errors.
<br>
In Spring Boot, we can implement the Retry Pattern using Resilience4j's @Retry annotation.

---

#### 29. What is a Circuit Breaker? Explain the CLOSED, OPEN and HALF-OPEN states.

A Circuit Breaker is a resilience pattern used in microservices to prevent repeated calls to a failing service. A Circuit Breaker has three states:

1. CLOSED State: This is the normal state. Requests are allowed. and the Circuit Breaker monitors successful and failed calls. If the failure rate crosses the configured threshold, it moves to the OPEN state.
2. In this state, requests are not sent to the failing service. Calls are rejected immediately. After a configured waiting time, the Circuit Breaker moves to the HALF-OPEN state.
3. HALF-OPEN State: In this state, a limited number of test requests are allowed.

In Spring Boot, we can implement the Circuit Breaker pattern using Resilience4j with the @CircuitBreaker annotation.

---

#### 30. What is the Bulkhead pattern?

The Bulkhead Pattern is a resilience pattern used to isolate resources so that the failure of one component does not affect other components.
<br>
For example, in a microservices application, we can use separate resource pools for Payment Service and Inventory Service.
<br>
If Payment Service becomes slow and consumes all its allocated resources, Inventory Service can still handle requests using its own resources.

---

#### 31. Semaphore bulkhead vs thread pool bulkhead: what is the difference?

In Resilience4j, we have two main types of Bulkhead:

1. Semaphore Bulkhead: Limits the maximum number of concurrent calls without creating a separate thread pool.
2. Thread Pool Bulkhead: Uses a separate thread pool and queue to isolate operations.

---

#### 32. What is a Rate Limiter?

A Rate Limiter is a resilience pattern that controls how many requests a user or client can make within a specific time period.
<br>
For example, we can allow a user to make only 100 requests per minute. If the user exceeds this limit, the server rejects additional requests, usually with a 429 Too Many Requests response.

---

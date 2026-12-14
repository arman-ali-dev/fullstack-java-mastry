1. What is a monolith? What are its advantages?
2. Why does a monolith fail as the application grows?
3. What are microservices? What are their advantages and disadvantages?
4. Monolith vs microservices: what is the difference?
5. When should you use microservices, and when should you avoid them?
6. What are the main components of a microservices architecture?
7. What is inter-service communication?
8. What is synchronous communication?
9. How do you call another service using RestTemplate?
10. How do you call another service using RestClient?
11. How do you call another service using FeignClient?
12. How do you configure timeouts, retry, logging and error handling in Feign?
13. RestTemplate vs RestClient vs FeignClient: what is the difference, and when do you use which?
14. What problems come with hardcoded service URLs in microservices?
15. What is service discovery?
16. Client-side discovery vs server-side discovery: what is the difference?
17. How do you set up a Eureka Server?
18. What happens at startup, and what are heartbeats, eviction and the local cache in Eureka?
19. How does a Feign client resolve a service name into an actual host:port?
20. How does load balancing work?
21. What is self-preservation mode in Eureka?
22. What happens if the Eureka Server goes down?

23. What is resilience and fault tolerance?
24. What is a cascading failure?
25. Why is a slow service more dangerous than a service that is down?
26. What is a timeout, and how does TimeLimiter in Resilience4j work? Why must the method return CompletableFuture?
27. HTTP client timeout vs TimeLimiter: what is the difference?
28. What is the Retry pattern? When should you retry and when not?

29. What are backoff, exponential backoff and jitter, and what is a retry storm? Why is retrying a POST request risky?
30. What is a Circuit Breaker? Explain the CLOSED, OPEN and HALF-OPEN states.
31. What do sliding-window-size, minimum-number-of-calls, failure-rate-threshold and wait-duration-in-open-state mean?
32. What is the Bulkhead pattern, and why is it called that?
33. Semaphore bulkhead vs thread pool bulkhead: what is the difference?
34. What is a Rate Limiter? What do limit-for-period, limit-refresh-period and timeout-duration mean?
35. Rate Limiter vs Bulkhead: what is the difference? What exception is thrown, and which HTTP status do you return?

36. What is a fallback, and how do you write one in Resilience4j?
37. In what order are Resilience4j annotations applied when you combine them?
38. How does Resilience4j work internally, and what are its limitations? How do you monitor it?

# Java Full Stack Mastery Roadmap

## Phase 1 - Core Java

### Java Fundamentals

- Java program structure
- Primitive data types
- Type casting
- Operators
- Control flow
- Loops
- Arrays
- Methods
- Scope and lifetime of variables
- String basics
- Wrapper classes
- Generics basics
- Scanner class

### OOP Concepts

- What is OOP and Why It Exists
- Class and Object
- Constructor
- Encapsulation
- Inheritance
- Polymorphism
- Abstraction
- Access Modifiers
- Static Keyword
- Final Keyword
- Instanceof Operator
- Upcasting and Downcasting
- Object Class
- Inner Classes

### Collections Framework

- What is Collection Framework and Why It Exists
- Complete Hierarchy
- Iterable and Collection Interfaces
- Iterator and ListIterator
- List Interface and All Implementations
- Set Interface and All Implementations
- Queue Interface and All Implementations
- Map Interface and All Implementations
- Generics in Collections
- Null Handling in Collections
- Arrays vs Collections
- Unmodifiable and Immutable Collections

### Exception Handling

- What is an Exception and Why It Exists
- Exception Hierarchy
- Checked vs Unchecked Exceptions
- Try-Catch-Finally
- Throws Keyword
- Throw Keyword
- Custom Exceptions
- Try-With-Resources
- Exception Chaining

### Multithreading and Concurrency

- What is Multithreading and Why It Exists
- Creating a Thread
- Thread Lifecycle
- Runnable vs Callable
- ExecutorService and ThreadPool
- Synchronized Keyword
- Volatile Keyword
- Atomic Classes
- ReentrantLock and ReadWriteLock
- Concurrent Collections
- CompletableFuture

### Java 8+ Features

- Functional Interfaces
- Lambda Expressions
- Method References
- Default and Static Methods in Interfaces
- Stream API
- Optional Class
- Date and Time API
- var Keyword
- Immutable Collections
- String Methods
- Switch Expressions
- Records
- Sealed Classes
- Stream API Improvements
- Pattern Matching
- Text Blocks

### Java Memory Management

- What is memory management
- JVM memory areas
- Class loader?
- String pool
- garbage collection
- OutOfMemoryError and StackOverflowError

---

## Phase 2 - DSA in Java

This is usually the biggest gap. Companies check DSA before anything else.

### Arrays and Strings

- Sliding window technique
- Two pointers approach
- Prefix sum
- Kadane's algorithm

### Linked Lists

- Reversal (iterative and recursive)
- Cycle detection (Floyd's algorithm)
- Merge sorted lists
- Find middle element

### Stack and Queue

- Monotonic stack problems
- BFS using Queue
- Implement stack using queue and vice versa
- Next greater element

### Trees

- Binary tree traversals: inorder, preorder, postorder, level order
- Binary Search Tree operations
- Height, diameter of tree
- Lowest Common Ancestor

### Graphs

- BFS and DFS traversal
- Detect cycle in directed and undirected graph
- Topological sort
- Shortest path: Dijkstra, Bellman-Ford

### Dynamic Programming

- Memoization vs Tabulation
- 0/1 Knapsack
- Longest Common Subsequence
- Longest Increasing Subsequence
- Coin change problem

### Sorting and Searching

- Binary search and its variations
- Merge sort, Quick sort
- Counting sort

---

## Phase 3 - Spring Boot and Backend

### Pre-Spring Essentials (Web Fundamentals + Maven)

- Client-Server architecture (how a browser/app talks to a server)
- HTTP protocol basics: request-response cycle
- HTTP methods: GET, POST, PUT, PATCH, DELETE and when to use which
- HTTP status codes: 2xx, 3xx, 4xx, 5xx (and the commonly used ones: 200, 201, 400, 401, 403, 404, 500)
- Request and Response structure: headers, body, query params, path params
- Statelessness of HTTP
- JSON as a data exchange format
- What is an API, and what makes an API "RESTful"
- Basics of Postman (testing APIs before building a frontend)
- Maven: project structure, pom.xml, dependencies, build lifecycle, plugins

### Spring Core (Framework Fundamentals)

- IoC container and Dependency Injection (constructor vs setter vs field injection)
- Bean lifecycle (instantiation, initialization, destruction)
- Bean scopes: Singleton, Prototype, Request, Session
- ApplicationContext vs BeanFactory
- @Component, @Service, @Repository, @Configuration, @Bean
- Aspect-Oriented Programming (AOP): cross-cutting concerns, @Aspect, @Before, @After, @Around, @Pointcut expressions, weaving (compile-time vs runtime)

### Spring Boot Essentials

- Auto-configuration (how Spring Boot decides beans automatically)
- application.properties / application.yml and profiles
- Starter dependencies
- Spring Boot Actuator (health checks, metrics)
- Externalized configuration with @Value and @ConfigurationProperties
- Custom auto-configuration and conditional beans (@Conditional, @ConditionalOnProperty)

### Spring MVC Architecture

- DispatcherServlet request flow (front controller pattern)
- @Controller vs @RestController
- @RequestMapping, @GetMapping, @PostMapping, @PutMapping, @DeleteMapping
- @PathVariable, @RequestParam, @RequestBody, @ResponseBody

### REST API Development

- DTO pattern (separating entity from API contract)
- Request validation with @Valid and Bean Validation annotations
- Global exception handling with @ControllerAdvice and @ExceptionHandler
- Pagination and sorting (Pageable, Sort)
- ResponseEntity and proper HTTP status codes
- API versioning strategies
- HATEOAS basics

### Spring Data JPA and Hibernate

- Entity mapping (@Entity, @Id, @Column, @Table)
- Relationships: One-to-One, One-to-Many, Many-to-Many
- Repository pattern: JpaRepository, CrudRepository
- JPQL and native queries
- Lazy vs Eager loading (N+1 problem)
- Transaction management (@Transactional, propagation, isolation levels)
- Second-level caching (Hibernate + Ehcache/Redis)
- Query optimization and entity graphs

### Spring Security (Advanced)

- Authentication vs Authorization
- Security filter chain internals
- JWT implementation from scratch (access + refresh tokens)
- Role-based and permission-based access control (RBAC, method security with @PreAuthorize/@PostAuthorize)
- OAuth2 and OpenID Connect (Authorization Code flow, resource server, auth server)
- Password encoding (BCrypt, Argon2)
- CORS and CSRF handling
- Custom authentication providers and filters
- Securing microservices with a central identity provider (Keycloak basics)

### Reactive Programming (Spring WebFlux)

- Imperative vs reactive programming model
- Mono, Flux, and the Reactive Streams spec
- WebClient for non-blocking HTTP calls
- R2DBC for reactive database access
- Backpressure handling

### Messaging and Event-Driven Architecture

- Apache Kafka basics: producers, consumers, topics, partitions
- Spring Kafka integration
- RabbitMQ basics and Spring AMQP
- Event-driven vs request-driven design
- Idempotency and message ordering concerns

### Batch Processing

- Spring Batch: Jobs, Steps, ItemReader/Processor/Writer
- Chunk-oriented processing
- Scheduling batch jobs

### Testing

- Unit testing with JUnit 5
- Mocking with Mockito
- @WebMvcTest, @DataJpaTest, @SpringBootTest
- Integration testing with TestContainers
- Contract testing basics (Spring Cloud Contract)

---

## Phase 4 - Databases (MongoDB + MySQL Deep Dive)

### MongoDB Basics

- Document-oriented model: collections, documents, BSON
- CRUD operations: insertOne, find, updateOne, deleteOne and their bulk variants
- Query operators: comparison ($eq, $gt, $lt), logical ($and, $or, $not), element ($exists, $type)
- Schema design principles: embedding vs referencing
- Indexes: single-field, compound, and their effect on query performance
- Aggregation pipeline basics: $match, $group, $project, $sort, $limit
- Connecting MongoDB with Spring Boot using Spring Data MongoDB
- MongoTemplate vs MongoRepository

### MySQL

#### Database Fundamentals

- Database
- DBMS
- Types of Databases
- Relational DB with Example
- Non-Relational DB with Example
- SQL
- MySQL
- Table
- Column
- Row
- Creating Our First Database
- Creating Our First Table
- SQL Datatypes
- Database Related Queries
- Table Related Queries
- Keys Primary Key and Foreign Key
- Constraints
- Revisiting Foreign Keys
- Cascading Foreign Keys
- Normalization 1NF, 2NF, 3NF

#### SQL Basics & CRUD

- SELECT Command
- INSERT Command
- SELECT Command in Detail
- WHERE Clause
- Operators
- LIMIT Clause
- ORDER BY Clause
- Aggregate Functions
- GROUP BY Clause
- HAVING Clause
- General Order of SQL Commands
- UPDATE Command
- DELETE Command
- Practice Questions

#### SQL Advanced Querying

- ALTER Command
- CHANGE and MODIFY Commands
- TRUNCATE Command
- JOINS in SQL
- UNION in SQL
- SQL Subqueries
- MySQL Views
- Practice Questions
- Composite Queries / Combining Multiple SQL Concepts

#### Database Performance & Important Concepts

- Indexes Basic Concept
- Composite Indexes
- EXPLAIN Basic Query Execution Plan
- Transactions
- ACID Properties
- COMMIT
- ROLLBACK
- SAVEPOINT
- Isolation Levels Basic Understanding
- Row-Level vs Table-Level Locking Basic Understanding
- Deadlocks Basic Understanding

### SQL vs NoSQL

- When to choose relational vs document-based storage
- Trade-offs: consistency vs flexibility vs scalability
- Polyglot persistence in real-world applications

---

## Phase 5 - Microservices

### 1. Fundamentals & Architecture

- Monolith
- Why Monolith Fails
- Microservices
- When to use Microservices and When To Avoid
- Microservices Architecture

### 2. Synchronous Communication

- Inter-service Communication
- Synchronous Communication & Characteristics
- Communication Using RestTemplate
- Communication Using RestClient
- Declarative Communication Using FeignClient
- Feign Client Advanced Features
- RestTemplate vs RestClient vs FeignClient

### 3. Service Discovery

- The Problem With Microservice Communication
- What Is Service Discovery?
- Setup Eureka Server
- Register & Discover Microservices On Eureka
- Service Discovery Internals

### 4. API Gateway

- Problem Without API Gateway
- API Gateway Architecture
- API Gateway Implementation
- Gateway Filters (global, custom, auth, rate limiting)

### 5. Centralized Configuration

- Why Centralized Config?
- Spring Cloud Config Server
- Config from Git
- Refreshing Config Without Restart

### 6. Resilience & Fault Tolerance

- Resilience & Fault Tolerance Overview
- Timeout / TimeLimiter
- Retry
- Circuit Breaker
- Fallback
- Bulkhead
- Rate Limiter
- Combining Resilience Patterns (Resilience4j)

### 7. Asynchronous Communication & Messaging

- Asynchronous Communication
- Event-Driven Architecture
- Message Broker Concepts (queue, topic, producer, consumer)
- RabbitMQ (exchanges, queues, routing, acknowledgements)
- Apache Kafka (topics, partitions, consumer groups, offsets)
- RabbitMQ vs Kafka
- Handling Failures (retry, dead letter queue, idempotent consumers)

### 8. Data Management

- Database per Service
- Why Distributed Transactions Are Hard
- Eventual Consistency
- Saga Pattern (choreography vs orchestration)
- Transactional Outbox Pattern
- CQRS (basic idea)

### 9. Observability

- Logs, Metrics & Traces
- Centralized Logging
- Metrics and Monitoring (Actuator, Prometheus, Grafana)
- Distributed Tracing (Micrometer / OpenTelemetry, Zipkin / Jaeger)
- Health Checks

### 10. Security in Microservices

- Security Challenges in Microservices
- JWT Verification at API Gateway
- Token Propagation Between Services
- OAuth2 Resource Server (concept)
- Service-to-Service Security

### 11. Testing & Best Practices

- Testing Microservices (unit, integration)
- API Versioning
- Common Microservices Anti-patterns

### 12. Deploying Microservices

- Dockerizing Each Microservice (Dockerfile per service)
- Running All Services Together with Docker Compose
- Service Name vs localhost Inside Containers
- Making Eureka, Config Server and API Gateway Work in Docker
- Configuration Using Environment Variables and Profiles
- Startup Order and Health Checks
- Running RabbitMQ / Kafka / Zipkin in Containers
- Exposing Only the API Gateway

---

## Phase 6 - HTML & CSS

### HTML Fundamentals

- Document structure: DOCTYPE, html, head, body
- Semantic elements: header, nav, main, section, article, aside, footer
- Text elements, lists, tables
- Forms: input types, labels, fieldsets, form validation attributes
- Links, images, and media embedding (audio, video)
- Attributes: id, class, data-\* attributes
- Accessibility basics: alt text, ARIA roles, semantic structure for screen readers
- Meta tags: viewport, charset, SEO-relevant tags

### CSS Fundamentals

- Selectors: type, class, id, attribute, pseudo-class, pseudo-element
- Specificity and the cascade
- Box model: content, padding, border, margin
- Display types: block, inline, inline-block, none
- Positioning: static, relative, absolute, fixed, sticky
- Flexbox: container and item properties, common layout patterns
- CSS Grid: grid-template-columns/rows, grid-area, gap, placing items
- Responsive design: media queries, mobile-first approach
- Units: px, %, em, rem, vw, vh and when to use which
- CSS variables (custom properties)
- Transitions and animations: keyframes, timing functions
- Typography: font-family, line-height, letter-spacing, web fonts
- CSS methodologies: BEM naming convention
- Preprocessors: SCSS/SASS basics variables, nesting, mixins
- Utility-first CSS: Tailwind CSS fundamentals

---

## Phase 7 - JavaScript

### Core JavaScript

- Variables: var, let, const and scoping differences
- Data types: primitives vs reference types
- Operators and type coercion
- Control flow: if-else, switch, ternary
- Loops: for, while, do-while, for-in, for-of
- Functions: declarations, expressions, arrow functions, default parameters, rest parameters
- Hoisting and the temporal dead zone
- Closures and lexical scope
- The `this` keyword: behavior in different contexts

### Objects and Arrays

- Object creation, property access, computed properties
- Array methods: map, filter, reduce, forEach, find, some, every
- Destructuring: object and array
- Spread and rest operators
- Immutability patterns

### Asynchronous JavaScript

- Call stack, event loop, and task queue (macrotasks vs microtasks)
- Callbacks and callback hell
- Promises: creation, chaining, Promise.all, Promise.race, Promise.allSettled
- async/await syntax and error handling with try-catch

### DOM Manipulation

- Selecting elements: querySelector, getElementById, etc.
- Creating, modifying, and removing DOM elements
- Event handling: addEventListener, event bubbling and capturing, event delegation
- Form handling and validation in vanilla JS

### Browser APIs

- Fetch API for HTTP requests
- LocalStorage vs SessionStorage vs Cookies
- JSON parsing and stringifying

### ES6+ Features

- Template literals
- Modules: import/export
- Classes: constructor, methods, inheritance with extends/super
- Generators and iterators (conceptual understanding)
- Optional chaining and nullish coalescing

### Tooling Basics

- npm/yarn package management
- Understanding package.json
- Basic bundler concepts (Vite/Webpack)

---

## Phase 8 - React.js

### React Fundamentals

- JSX syntax and how it compiles to JavaScript
- Functional components vs class components (functional-first approach)
- Props: passing data, prop types, default props
- Rendering lists with keys
- Conditional rendering patterns

### Hooks

- useState: managing local state
- useEffect: side effects, dependency arrays, cleanup functions
- useContext: consuming context without prop drilling
- useRef: DOM references and mutable values
- useMemo and useCallback: memoization for performance
- useReducer: managing complex state logic
- Custom hooks: extracting reusable logic

### Component Design

- Component composition vs inheritance
- Controlled vs uncontrolled components
- Lifting state up
- Container/Presentational component pattern
- Folder structure / project architecture: feature-based vs type-based organization, scaling component structure as the app grows

### Routing

- React Router: Routes, Route, Link, useNavigate, useParams
- Nested routes and layouts
- Protected/private routes

### State Management

- Context API for global state
- Introduction to Redux Toolkit: store, slices, actions, reducers
- Zustand as a lightweight alternative
- When to reach for a state management library vs local state

### Forms in React

- Controlled form inputs
- Form libraries: React Hook Form basics
- Validation with libraries like Zod or Yup

### API Integration

- Fetching data with useEffect + fetch/axios
- Axios interceptors: attaching JWT tokens, refresh-token flow, centralized error handling
- Introduction to React Query (TanStack Query): caching, refetching, mutations
- Handling loading and error states
- API service layer: organizing API calls into a reusable layer instead of scattering fetch/axios calls across components

### Error Handling

- Error Boundaries: catching render-time errors in the component tree, fallback UI
- Difference between Error Boundaries and try-catch in async code

### Performance and Optimization

- React.memo for component memoization
- Code splitting with React.lazy and Suspense
- Avoiding unnecessary re-renders

### Debugging Tools

- React DevTools: inspecting component tree, props, and state
- Profiler tab: identifying unnecessary re-renders and performance bottlenecks

### Testing

- Component testing with React Testing Library
- Jest basics for unit testing

### Build and Deployment

- Vite as the build tool
- Environment variables in React apps
- Production build and static hosting basics

---

## Phase 9 - DevOps and Deployment

### Docker

- What is containerization & Docker architecture
- Images and containers
- Docker commands
- Port mapping & environment variables
- Troubleshooting containers
- Writing Dockerfile for Spring Boot app
- Image layering & multi-stage builds
- Volumes
- Docker networking
- Docker Compose for multi-container apps
- Health checks, security basics & image tagging
- Docker Hub

### Kubernetes

- Pods, Nodes, Clusters
- Deployments and ReplicaSets
- Services: ClusterIP, NodePort, LoadBalancer
- ConfigMaps and Secrets
- Basic kubectl commands

### CI/CD Pipeline

- GitHub Actions basics
- Writing a workflow for a full stack app (backend + frontend)
- Automated testing and deployment
- Jenkins basics

### Redis and Caching

- What is caching and why it matters
- Redis data structures
- Spring Boot Redis integration
- Cache strategies: Write-through, Write-back, Cache-aside

### Hosting and Infrastructure

- Deploying Spring Boot backend (Render/Railway/AWS EC2 basics)
- Deploying React frontend (Vercel/Netlify)
- Environment configuration across dev/staging/prod
- Basics of Nginx as a reverse proxy

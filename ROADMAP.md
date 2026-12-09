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
- String basics (immutability, String pool, StringBuilder vs StringBuffer)
- Wrapper classes
- Generics basics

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
- Object Class (equals, hashCode, toString)
- Inner Classes

### Design Principles and Patterns

- SOLID Principles
- Singleton
- Factory
- Builder
- Strategy
- Observer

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
- Switch Expressions
- Records

### Java Memory Management

- What is memory management
- JVM memory areas
- Class loader
- String pool
- Garbage collection
- OutOfMemoryError and StackOverflowError

---

## Phase 2 - DSA in Java

This is usually the biggest gap. Companies check DSA before anything else.

### Basics

- Time and Space Complexity (Big O)
- Recursion basics

### Arrays and Strings

- Two pointers approach
- Sliding window technique
- Prefix sum
- Kadane's algorithm

### Hashing

- HashMap and HashSet for frequency counting
- Two Sum using HashMap
- Anagram and duplicate problems
- Subarray sum using prefix sum and HashMap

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

### Recursion and Backtracking

- Subsets
- Permutations
- Combination Sum

### Trees

- Binary tree traversals: inorder, preorder, postorder, level order
- Binary Search Tree operations
- Height, diameter of tree
- Lowest Common Ancestor

### Heap

- PriorityQueue in Java
- Kth largest / smallest element
- Top K frequent elements

### Graphs

- BFS and DFS traversal
- Detect cycle in directed and undirected graph
- Topological sort
- Shortest path: Dijkstra

### Sorting and Searching

- Binary search and its variations
- Merge sort, Quick sort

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
- @Primary and @Qualifier
- Aspect-Oriented Programming (AOP): cross-cutting concerns, @Aspect, @Before, @After, @Around, @Pointcut expressions

### Spring Boot Essentials

- Auto-configuration (how Spring Boot decides beans automatically)
- application.properties / application.yml and profiles
- Starter dependencies
- Externalized configuration with @Value and @ConfigurationProperties
- Spring Boot Actuator (health checks, metrics)
- Logging (SLF4J, Logback, log levels, logging to file)
- Lombok (@Getter, @Setter, @Data, @Builder, @RequiredArgsConstructor)

### Spring MVC Architecture

- DispatcherServlet request flow (front controller pattern)
- @Controller vs @RestController
- @RequestMapping, @GetMapping, @PostMapping, @PutMapping, @DeleteMapping
- @PathVariable, @RequestParam, @RequestBody, @ResponseBody
- Filters and Interceptors

### REST API Development

- DTO pattern (separating entity from API contract)
- Request validation with @Valid and Bean Validation annotations
- Global exception handling with @ControllerAdvice and @ExceptionHandler
- Pagination and sorting (Pageable, Sort)
- ResponseEntity and proper HTTP status codes
- API versioning strategies
- API documentation with Swagger / OpenAPI
- File upload and download (MultipartFile)

### Spring Data JPA and Hibernate

- Entity mapping (@Entity, @Id, @Column, @Table)
- Relationships: One-to-One, One-to-Many, Many-to-Many
- Cascade types and fetch types
- Repository pattern: JpaRepository, CrudRepository
- Query derivation, JPQL and native queries
- Lazy vs Eager loading (N+1 problem)
- Transaction management (@Transactional, propagation, isolation levels)
- Entity graphs and query optimization

### Spring Security

- Authentication vs Authorization
- Security filter chain internals
- UserDetailsService and password encoding (BCrypt)
- JWT implementation from scratch (access + refresh tokens)
- Role-based access control (method security with @PreAuthorize)
- OAuth2 and OpenID Connect (Authorization Code flow, Google login, resource server)
- CORS and CSRF handling
- Custom authentication filters

### Common Backend Features

- Sending emails (JavaMailSender, SMTP, HTML mail)
- Scheduling tasks (@Scheduled, cron expressions)
- Asynchronous execution (@Async)
- WebSocket (STOMP, SockJS, real-time chat)
- Handling configuration for different environments

### Testing

- Unit testing with JUnit 5
- Mocking with Mockito
- @WebMvcTest, @DataJpaTest, @SpringBootTest
- Integration testing with Testcontainers

---

## Phase 4 - Database

### 1. Database Fundamentals

- What is a Database and DBMS
- RDBMS vs NoSQL (overview)
- Tables, Rows, Columns
- MySQL Installation and Workbench
- SQL Categories (DDL, DML, DQL, DCL, TCL)
- Creating Database and Tables
- SQL Data Types (numeric, string, date/time, boolean)
- NULL and Its Behavior

### 2. Keys, Constraints and Relationships

- Primary Key and Composite Key
- Foreign Key
- Candidate, Alternate and Surrogate Keys
- Constraints (NOT NULL, UNIQUE, DEFAULT, CHECK, AUTO_INCREMENT)
- Cascading Rules (ON DELETE, ON UPDATE)
- One-to-One, One-to-Many, Many-to-Many (join table)

### 3. SQL Basics and CRUD

- INSERT, UPDATE, DELETE
- SELECT, WHERE and Operators (AND, OR, IN, BETWEEN, LIKE, IS NULL)
- ORDER BY, LIMIT, OFFSET
- DISTINCT
- Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)
- GROUP BY and HAVING
- WHERE vs HAVING
- Logical Order of SQL Execution
- Common Functions (string, date, numeric, CASE, COALESCE, IFNULL)

### 4. Joins and Combining Data

- INNER JOIN
- LEFT JOIN and RIGHT JOIN
- FULL OUTER JOIN (workaround in MySQL)
- CROSS JOIN
- SELF JOIN
- Joining Multiple Tables
- UNION and UNION ALL
- INTERSECT and EXCEPT (idea)

### 5. Advanced Querying

- Subqueries (scalar, row, table, correlated)
- IN vs EXISTS
- Views
- CTE (WITH clause), Recursive CTE (basic idea)
- Window Functions (ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD)
- PARTITION BY and Running Totals
- Pagination Queries

### 6. Database Design

- ER Diagram (entities, attributes, relationships)
- Normalization (1NF, 2NF, 3NF, BCNF)
- Denormalization and When to Use It
- Designing a Real Schema (e-commerce, chat app, library)
- Naming Conventions and Best Practices
- Soft Delete vs Hard Delete
- Auditing Columns (created_at, updated_at)

### 7. Indexes and Query Performance

- What is an Index and How a B+ Tree Index Works
- Clustered vs Non-Clustered Index
- Single-Column, Composite and Unique Indexes
- Leftmost Prefix Rule
- Covering Index
- When Indexes Help and When They Hurt
- EXPLAIN and Query Execution Plan
- Common Slow Query Causes (SELECT \*, functions on indexed column, missing index)
- N+1 Query Problem

### 8. Transactions and Concurrency

- Transactions and ACID
- COMMIT, ROLLBACK, SAVEPOINT
- Concurrency Problems (dirty read, non-repeatable read, phantom read)
- Isolation Levels
- Locking (row-level, table-level, shared and exclusive)
- Deadlocks
- Optimistic vs Pessimistic Locking
- MVCC (basic idea)

### 9. Stored Logic and Database Objects

- Stored Procedures
- Functions
- Triggers
- Views vs Materialized Views (idea)
- Sequences and Auto-increment Strategies

### 10. MySQL Internals (Essentials)

- Storage Engines (InnoDB vs MyISAM)
- Character Sets and Collation
- Users, Roles and Privileges
- Backup and Restore (mysqldump)
- Slow Query Log
- SQL Injection and PreparedStatement

### 11. SQL Practice

- Second / Nth Highest Salary
- Find and Delete Duplicate Rows
- Employees Earning More Than Their Manager
- Department-wise Highest Salary
- Customers Who Never Ordered (LEFT JOIN + NULL)
- Top N per Group (window functions)
- Queries on Your Own Project Schema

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
- Service-to-Service Security

### 11. Testing & Best Practices

- Testing Microservices (unit, integration)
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
- Forms: input types, labels, form validation attributes
- Links, images, and media embedding
- Attributes: id, class, data-\* attributes
- Accessibility basics: alt text, semantic structure
- Meta tags: viewport, charset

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
- Optional chaining and nullish coalescing

### Tooling Basics

- npm package management
- Understanding package.json

---

## Phase 8 - React.js

### React Fundamentals

- JSX syntax and how it compiles to JavaScript
- Functional components
- Props: passing data, default props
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

- Component composition
- Controlled vs uncontrolled components
- Lifting state up
- Folder structure: feature-based vs type-based organization

### Routing

- React Router: Routes, Route, Link, useNavigate, useParams
- Nested routes and layouts
- Protected/private routes

### State Management

- Context API for global state
- Introduction to Redux Toolkit: store, slices, actions, reducers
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
- API service layer: organizing API calls into a reusable layer

### Error Handling

- Error Boundaries: catching render-time errors in the component tree, fallback UI
- Difference between Error Boundaries and try-catch in async code

### Performance and Optimization

- React.memo for component memoization
- Code splitting with React.lazy and Suspense
- Avoiding unnecessary re-renders

### Debugging Tools

- React DevTools: inspecting component tree, props, and state

### Testing

- Component testing with React Testing Library and Jest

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

---

## Phase 10 - Developer Tools

### Git and GitHub

- What is version control and why we need it
- Git installation and configuration
- Repository, working directory, staging area, commit
- init, clone, add, commit, status, log, diff
- Branching: branch, checkout/switch, merge
- Merge conflicts and how to resolve them
- Remote repositories: remote, push, pull, fetch
- GitHub: creating a repo, README, .gitignore
- Pull requests and code review basics
- Feature branch workflow
- Undoing changes: restore, reset, revert, stash
- Rebase vs merge (idea)
- SSH key / token setup for GitHub
- Keeping secrets out of Git (.gitignore, env files)

### Linux Command Line Basics

- File system structure and navigation (pwd, ls, cd)
- Files and directories (mkdir, touch, cp, mv, rm)
- Viewing files (cat, less, head, tail, tail -f for logs)
- Searching (grep, find)
- Permissions and ownership (chmod, chown)
- Processes (ps, top, kill)
- Network basics (curl, ping, netstat/ss, ports)
- Environment variables and the PATH
- Package manager basics (apt)
- SSH into a remote server and file transfer (scp)
- Shell scripting basics

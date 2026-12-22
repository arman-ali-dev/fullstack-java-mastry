#### 1. What is the difference between a client and a server?

A client is an application or device that sends requests to a server and receives responses. A server is a system or application that receives client requests, processes them, and sends back responses.

---

#### 2. What is HTTP? What is the difference between HTTP and HTTPS?

HTTP stands for HyperText Transfer Protocol. It is a communication protocol used to transfer data between a client and a server.
<br>
HTTPS stands for HyperText Transfer Protocol Secure. It is the secure version of HTTP that uses TLS to encrypt communication between the client and the server.

---

#### 3. What does "HTTP is stateless" mean?

HTTP is a stateless protocol, which means the server does not automatically remember previous requests from a client. Each HTTP request is treated independently.

---

#### 4. What are the main parts of an HTTP request and an HTTP response?

An HTTP request mainly consists of three parts: Request Line, Headers, and Body. The Request Line contains the HTTP method, request URL or path, and HTTP version. Headers provide additional information, such as content type, authorization, and accepted response formats. The Body contains the actual data sent by the client.

---

#### 5. PUT vs PATCH? (And when do you use GET, POST and DELETE?)

GET is used to retrieve data from the server. POST is used to create a new resource or perform an operation on the server. PUT is used to completely replace an existing resource. PATCH is used to partially update an existing resource. DELETE is used to remove an existing resource from the server.

---

#### 6. Path variable vs query parameter vs request body?

@PathVariable extracts values directly from the URL path. @RequestParam extracts query parameters from the URL. @RequestBody reads data from the HTTP request body.

---

#### 7. What are HTTP status codes?

HTTP status codes are three-digit numbers returned by the server to indicate the result of a client's request.

---

#### 8. What is REST API?

REST API stands for Representational State Transfer Application Programming Interface. used for communication between clients and servers over HTTP.

---

#### 9. What is an API?

API stands for Application Programming Interface. It is a way for communication between client and server.

---

#### 10. What is JSON? Why is it used?

JSON stands for JavaScript Object Notation. It is a lightweight, text-based data format used to store and exchange data between different applications.

---

#### 11. What is the difference between an IP address and a port number?

An IP address identifies a device. whereas a port number identifies a specific application or service running on that device.

---

#### 12. What is DNS and how does it work?

DNS stands for Domain Name System. It is used to translate human-readable domain names into IP addresses because computers use IP addresses to communicate over a network.
<br>
When a user enters a domain name in the browser, the browser first checks its cache. If the IP address is not available, the request goes to a DNS resolver.

---

#### 13. What is Spring Initializr?

Spring Initializr is a web-based tool used to quickly generate Spring Boot projects. It allows developers to select the project type, programming language, Spring Boot version, Java version, and required dependencies. Based on these selections, it generates a ready-to-use project structure with the necessary configuration files.

---

#### 14. What is the difference between JAR and WAR packaging?

JAR stands for Java Archive, and WAR stands for Web Application Archive. Both are packaging formats used to distribute Java applications.
<br>
A JAR file is commonly used for standalone Java and Spring Boot applications. It can include an embedded server like Tomcat, so we can run it directly using the java -jar command.
<br>
A WAR file is mainly used for web applications that are deployed to an external application server like Tomcat.

---

#### 15. What is a dependency? How are dependencies managed in a Spring Boot project?

A dependency is an external library or module that our project needs to use specific functionality without implementing everything from scratch. Dependencies are managed using build tools like Maven or Gradle.

---

#### 16. What is embedded Tomcat?

Embedded Tomcat is a web server that is included inside a Spring Boot application. Normally, we need to install Tomcat separately and deploy our web application to it. But with embedded Tomcat, we don't need to install or configure an external server. Spring Boot automatically starts Tomcat when we run the application.

---

#### 17. What is a fat JAR, and why does Spring Boot use it?

A Fat JAR, also known as executable JAR file that contains the application's compiled classes, resources, and required dependencies. Spring Boot uses Fat JARs to make application deployment easier.

---

#### 18. What is the classpath?

Classpath is the path or set of locations where the Java compiler and JVM search for required classes, resources, and libraries.

---

#### 19. What is Maven and why do we need it?

Maven is a build automation and dependency management tool mainly used for Java projects. We use Maven to manage project dependencies, compile source code, run tests, and package applications into JAR or WAR files.
<br>
Maven uses a configuration file called pom.xml, where we define project information, dependencies, plugins, and build configurations.

---

#### 20. Maven vs Gradle?

Maven and Gradle are both build automation and dependency management tools used in Java projects. The main difference is their configuration Maven uses XML-based configuration through the pom.xml file, whereas Gradle uses Script-Based configuration through build.gradle file.

---

#### 21. What is pom.xml?

POM stands for Project Object Model. The pom.xml file is the main configuration file of a Maven project. It contains project information, dependencies, plugins, and build configurations.

---

#### 22. What is a starter dependency?

A starter dependency is a group of dependencies for a specific functionality. Instead of adding multiple related dependencies manually, we can add a single starter dependency, and It brings the required libraries.

---

#### 23. What are transitive dependencies?

Transitive dependencies are the required dependencies of a particular dependency that are automatically included in our project.

---

#### 24. Where does Maven download dependencies from?

Maven downloads dependencies from repositories.
<br>
There are three main types of Maven repositories:

1. Local Repository: It is located on our computer.
2. Central Repository: It is the default public repository.
3. Remote Repository: These are additional repositories, such as company-specific or third-party repositories.

---

#### 25. What is tight coupling?

Tight coupling occurs when one class is highly dependent on another specific class. For example, if a UserService directly creates an EmailService object, then UserService becomes tightly coupled to EmailService.

---

#### 26. What is Dependency Injection?

Dependency Injection is a design technique in which an object receives its required dependencies from an external source instead of creating them itself.
<br>
In Spring Boot, the IoC container manages beans and injects the required dependencies automatically.

---

#### 27. What is IOC? What is the relationship between IoC and DI?

IoC (Inversion of Control) is a design principle in which the control of object creation and dependency management is transferred from our application code to a framework like Spring. Dependency Injection is a technique used to achieve IoC.

---

#### 28. What are the types of DI? which is better and why?

There are three main types of Dependency Injection in Spring:

1. Constructor Injection: Dependencies are provided through the class constructor.
2. Setter Injection: Dependencies are provided through setter methods.
3. Field Injection: Dependencies are injected directly into fields using the @Autowired annotation.

Constructor Injection is generally recommended because it makes dependencies mandatory, supports immutability using final fields, and makes unit testing easier.

---

#### 29. What is the Spring IoC Container? What is ApplicationContext?

The Spring IoC Container is the core part of the Spring Framework that creates, configures, and manages application objects, known as beans.
<br>
It is responsible for dependency injection and managing the bean lifecycle.
<br>
ApplicationContext is an interface and it is the way to access and work with the Spring IoC Container.

---

#### 30. ApplicationContext vs BeanFactory

Both BeanFactory and ApplicationContext are interfaces of the Spring IoC Container.
<br>
BeanFactory is the basic container that creates and manages beans and supports dependency injection. It initializes beans lazily by default.
<br>
ApplicationContext extends BeanFactory and provides additional features like event handling, internationalization, resource loading, and environment management. It eagerly initializes singleton beans by default.
<br>
In most Spring applications, we use ApplicationContext because it provides more features and is more suitable for application development.

---

#### 31. What is a Spring bean?

A Spring Bean is simply a Java object that is created, configured, and managed by the Spring IoC Container.

---

#### 32. What is autowiring? How does Spring inject a dependency into a bean?

Autowiring is a feature of Spring that automatically injects the required dependencies into a Spring Bean. For example, if UserService requires EmailService, Spring finds the EmailService bean and injects it through the constructor.

---

#### 33. What is bean scope? What is the default scope?

Bean Scope defines the lifecycle and the number of instances Spring creates for a particular bean.
<br>
Spring provides six main scopes: Singleton, Prototype, Request, Session, Application, and WebSocket.
<br>
The default bean scope is Singleton.
<br>
In Singleton scope, Spring creates only one instance per bean definition within a Spring IoC Container and reuses that same instance whenever it is requested.
<br>
We can also define a bean's scope using the @Scope annotation.

---

#### 34. What do @Configuration and @ComponentScan do?

@Configuration tells Spring that a class contains configuration information. We commonly use it with the @Bean annotation to manually define Spring Beans.
<br>
@ComponentScan tells Spring which packages to scan to find components like @Component, @Service, @Repository, and @Controller, and register them as beans.
<br>
In Spring Boot, @SpringBootApplication already includes both @Configuration and @ComponentScan.

---

#### 35. @Component vs @Bean: when do you use each?

Both @Component and @Bean are used to register objects as Spring Beans, but they work differently.
<br>
@Component is a class-level annotation. We use it when we want Spring to automatically detect and manage our application classes through component scanning.
<br>
@Bean is a method-level annotation, usually used inside a @Configuration class. We use it when we want to manually define a bean, especially for third-party library classes.
<br>
So, we use @Component for automatic bean detection and @Bean for explicit bean creation.

---

#### 36. What is a BeanDefinition?

A BeanDefinition is metadata that contains information about how Spring should create and configure a bean.
<br>
It contains details like the bean's class name, scope, constructor arguments, dependencies, and lifecycle methods.
<br>
The Spring IoC Container uses this metadata to create and manage the actual bean.

---

#### 37. What happens if multiple beans of the same type exist? How do @Primary and @Qualifier help, and which one wins?

If multiple beans of the same type exist in the Spring Container and we try to inject that type without specifying which bean we need, Spring may throw a NoUniqueBeanDefinitionException.
<br>
We can solve this using @Primary and @Qualifier.
<br>
@Primary tells Spring which bean should be selected by default when multiple candidates exist.
<br>
@Qualifier allows us to explicitly specify which bean we want to inject.

---

#### 38. How does Auto-configuration work?

Auto-configuration is a feature of Spring Boot that automatically configures beans based on the dependencies available in the pom.xml. It is enabled through the @EnableAutoConfiguration annotation, which is included in @SpringBootApplication.

---

#### 39. What are request, session and application scopes? Where can they be used?

Request, Session, and Application are three web-aware bean scopes in Spring.

1. Request Scope: Spring creates a separate bean instance for each HTTP request. It is useful for storing request-specific data.
2. Session Scope: Spring creates one bean instance for each HTTP session. It is useful for storing user-specific session data, such as a shopping cart.
3. Application Scope: Spring creates one bean instance per ServletContext. It is useful for application-level shared data.

---

#### 40. Eager vs lazy initialization. How do you make the whole application lazy?

Eager initialization means Spring creates a bean during application startup, even if it is not immediately required. It is the default behavior for singleton beans.
<br>
Lazy initialization means Spring creates a bean only when it is first requested or needed. We can enable it using the @Lazy annotation.
<br>
To make the whole Spring Boot application lazy, we can add the following property in application.properties:
<br>
spring.main.lazy-initialization=true

---

#### 41. Explain the Spring bean lifecycle.

The Spring Bean Lifecycle describes the different stages a bean goes through, from creation to destruction.
<br>
Spring creates the bean object. Spring injects the required dependencies. Initialization callbacks execute, such as @PostConstruct.Bean is ready for application use. Spring invokes cleanup callbacks when the container shuts down.

---

#### 42. What are @PostConstruct and @PreDestroy? Are destroy callbacks called for prototype beans?

@PostConstruct and @PreDestroy are Spring bean lifecycle annotations.
<br>
@PostConstruct is executed after the bean is created and its dependencies are injected. We use it for initialization tasks.
<br>
@PreDestroy is executed before a managed bean is destroyed. We use it for cleanup tasks, such as releasing resources.
<br>
Spring does not automatically call their destruction callbacks. Spring creates and initializes prototype beans, but after handing them to the application, it does not manage their complete lifecycle.

---

#### 43. What is Spring Boot?

Spring Boot is a framework built on top of the Spring Framework that simplifies Java application development.
<br>
It provides features like auto-configuration, starter dependencies, and embedded servers, which reduce manual configuration and boilerplate code.
<br>
With Spring Boot, we can quickly develop and run standalone applications without requiring a separate external server.

---

#### 44. What does SpringApplication.run() do?

`SpringApplication.run()` is used to start a Spring Boot application.
<br>
It creates and initializes the ApplicationContext, performs auto-configuration, scans components, and creates and manages Spring beans. it also starts the embedded server, such as Tomcat.

---

#### 45. What does @SpringBootApplication contain?

`@SpringBootApplication` is a combination of three main annotations:

1. `@SpringBootConfiguration` – Marks the class as a configuration class.
2. `@EnableAutoConfiguration` – Enables automatic configuration based on the dependencies available in the classpath.
3. `@ComponentScan` – Scans the current package and its sub-packages to find Spring components and register them as beans.

Instead of writing these three annotations separately, we can simply use `@SpringBootApplication`.

---

#### 46. What is externalized configuration, and why do we need it?

Externalized configuration means keeping application configuration outside the Java code instead of hardcoding it.
<br>
In Spring Boot, we can define configuration using application.properties, application.yml, environment variables, or command-line arguments.
<br>
We need it because different environments, such as development, testing, and production, may require different configurations.

---

#### 47. application.properties vs application.yml?

Both application.properties and application.yml are used to define external configuration in Spring Boot.
<br>
The main difference is their syntax.
<br>
In application.properties, we use a key-value format, whereas application.yml uses a hierarchical structure with indentation.
<br>
YAML is generally more readable for complex and nested configurations, while properties files are simple and straightforward.
<br>
Both formats provide the same configuration capabilities, so we can choose either based on our preference.

---

#### 48. If the same property is defined in multiple places, which one wins?

In Spring Boot, if the same property is defined in multiple configuration sources, the value from the higher-priority source wins.
<br>
For example, command-line arguments have higher priority than environment variables, system properties, and application.properties or application.yml.

---

#### 49. What are profiles?

Profiles in Spring Boot allow us to maintain different configurations for different environments, such as development, testing, and production.
<br>
We can create separate configuration files like application-dev.properties and application-prod.properties.
<br>
We can activate a profile using the spring.profiles.active property.
<br>
Based on the active profile, Spring Boot loads the corresponding configuration.

---

#### 50. @Value vs @ConfigurationProperties: when do you use which?

Both @Value and @ConfigurationProperties are used to read external configuration in Spring Boot.
<br>
I use @Value when I need to inject a few individual properties directly into a class.
<br>
I use @ConfigurationProperties when I have multiple related properties that need to be grouped and managed together.

---

### 51. CommandLineRunner vs ApplicationRunner?

Both CommandLineRunner and ApplicationRunner are interfaces in Spring Boot used to execute code after the application context has been initialized and before the application is considered fully started.
<br>
The main difference is how they handle command-line arguments.
<br>
CommandLineRunner receives arguments as a String array, whereas ApplicationRunner receives an ApplicationArguments object.

---

#### 52. What is a Servlet?

A Servlet is a Java server-side component used to handle client requests and generate responses

---

#### 53. What is a Servlet Container?

A Servlet Container is a runtime environment that manages and executes Java Servlets. For example, Apache Tomcat is a popular Servlet Container.
<br>
It receives HTTP requests, identifies the appropriate servlet, provides request and response objects, and manages the servlet lifecycle.

---

#### 54. External Tomcat vs embedded Tomcat: what is the difference, and why does Spring Boot use embedded Tomcat?

The main difference between external Tomcat and embedded Tomcat is how the server is managed and deployed.
<br>
With external Tomcat, we install and configure Tomcat separately and deploy our application as a WAR file.
<br>
With embedded Tomcat, the server is included inside the Spring Boot application. We can package the application as an executable JAR and run it directly using the java -jar command.
<br>
Spring Boot uses embedded Tomcat by default because it simplifies deployment,

---

#### 55. What is Spring MVC?

Spring MVC is a web framework provided by the Spring Framework. It is used to develop web applications and REST APIs.
<br>
It follows the Model-View-Controller design pattern, where the Model represents data, the View displays data, and the Controller handles incoming requests.

---

#### 56. What is DispatcherServlet? and how does it get registered in Spring Boot?

DispatcherServlet is the Front Controller of Spring MVC.
<br>
It receives all incoming HTTP requests and forwards them to the appropriate controllers.
<br>
It uses HandlerMapping to identify the appropriate handler and HandlerAdapter to execute it. After processing the request, it sends the response back to the client.
<br>
In Spring Boot, DispatcherServlet is registered automatically through auto-configuration.

---

#### 57. Explain the request flow in Spring MVC.

The Spring MVC request flow starts when a client sends an HTTP request.
<br>
First, the embedded Servlet Container receives the request and forwards it to DispatcherServlet.
<br>
DispatcherServlet acts as the Front Controller. It uses HandlerMapping to identify the appropriate controller.
<br>
Then, HandlerAdapter invokes that controller.
<br>
The controller processes the request and may call the Service and Repository layers to perform business logic and database operations.
<br>
DispatcherServlet sends the final HTTP response back to the client.

---

#### 58. What is the role of HandlerMapping, HandlerAdapter and ViewResolver?

HandlerMapping, HandlerAdapter, and ViewResolver are important components of Spring MVC.
<br>
HandlerMapping identifies the appropriate controller or handler method based on the incoming HTTP request.
<br>
HandlerAdapter is responsible for invoking the identified handler and providing the required arguments.
<br>
ViewResolver resolves the logical view name returned by a controller into an actual view, such as a JSP or HTML template.

---

#### 59. @Controller vs @RestController?

Both @Controller and @RestController are used to define controllers in Spring MVC.
<br>
The main difference is how they handle the return value.
<br>
@Controller is mainly used in traditional MVC applications where a controller returns a view name, which is resolved by a ViewResolver.
<br>
@RestController is mainly used to develop REST APIs. It is a combination of @Controller and @ResponseBody, so the returned data is directly written to the HTTP response body, usually as JSON.

---

#### 60. @Component vs @Service vs @Repository: what is the difference?

@Component is a generic stereotype annotation used for any Spring-managed component.
<br>
@Service is used in the service layer to represent business logic.
<br>
@Repository is used in the persistence layer to represent database operations.

---

#### 61. @PathVariable vs @RequestParam vs @RequestBody?

All three annotations are used to extract data from an HTTP request, but they work with different parts of the request.

<br>

1. @PathVariable is used to extract values from the URL path.
2. @RequestParam is used to extract query parameters from the URL.
3. @RequestBody is used to read data from the HTTP request body, usually in JSON format.

---

#### 62. What is the role of Jackson in a Spring Boot REST API?

Jackson is a Java library used to convert Java objects into JSON and JSON into Java objects.
<br>
When a controller returns a Java object, Jackson serializes it into JSON. Similarly, when a client sends JSON in a request body, Jackson deserializes it into a Java object.

---

#### 63. What is an Entity? What does @Entity do?

An Entity is a Java class that represents a table in a relational database. The @Entity annotation marks a class as a JPA entity.

---

#### 64. What is a DTO? Why do we use it?

A DTO stands for Data Transfer Object.
<br>
It is a simple Java object used to transfer data between different layers of an application or between the client and server.
<br>
We use DTOs to expose only the required data, hide sensitive information.
<br>
For example, instead of returning a User entity containing a password, we can return a UserResponseDTO containing only the user's ID, name, and email.

---

#### 65. What is ResponseEntity? Why use it instead of returning the object directly?

ResponseEntity is a Spring class used to represent and control the complete HTTP response.
<br>
It allows us to set the response body, HTTP status code, and headers.
<br>
We use ResponseEntity instead of returning an object directly when we need more control over the HTTP response.

---

#### 66. What is global exception handling?

Global exception handling is a mechanism used to handle exceptions from different parts of applications.
<br>
we use @RestControllerAdvice along with @ExceptionHandler to implement it.
<br>
@RestControllerAdvice handles exceptions globally, and @ExceptionHandler defines how a specific exception should be handled.

---

#### 67. @ControllerAdvice vs @RestControllerAdvice?

Both @ControllerAdvice and @RestControllerAdvice are used for global exception handling.
<br>
@ControllerAdvice is used with Spring MVC controllers. Its handler methods can return view names or response bodies using @ResponseBody.
<br>
@RestControllerAdvice is a combination of @ControllerAdvice and @ResponseBody. It writes the return value directly to the HTTP response body, usually as JSON.

---

#### 68. What is a custom exception? Why do we extend RuntimeException and not Exception?

A custom exception is an exception used to handle application-specific errors, such as or ProductNotFoundException.
<br>
We commonly extend RuntimeException because it is an unchecked exception. The compiler does not force us to handle or declare it in every method.

---

#### 69. What is a Filter? Why do we use Filters, and what are cross-cutting concerns?

A Filter is a component of the Java Servlet API that intercepts HTTP requests and responses.
<br>
It executes before the request reaches the DispatcherServlet and can also process the response before it goes back to the client.
<br>
We use filters for common tasks such as authentication, logging, CORS handling, and security checks.
<br>
cross-cutting concerns are functionalities that are common for different parts of an application.

---

#### 70. Where does a Filter sit in the request flow?

A Filter sits between the Servlet Container and the DispatcherServlet.

---

#### 71. What is an Interceptor?

An Interceptor is a Spring MVC component that is used to intercept requests and responses.
<br>
It can execute before the request reaches the controller and it can also process response after controller execution.
<br>
It provides three main methods: preHandle(), postHandle(), and afterCompletion().
<br>
preHandle() executes before the controller, postHandle() executes after the controller but before response rendering, and afterCompletion() executes after the request is completed.
<br>
We commonly use interceptors for logging, execution time tracking, auditing, and authorization checks.

---

#### 72. Filter vs Interceptor: what is the difference, and when do you use which?

Both Filter and Interceptor are used to intercept HTTP requests, but they work at different levels.
<br>
A Filter is part of the Servlet API and executes before the request reaches the DispatcherServlet.
<br>
An Interceptor is part of Spring MVC and executes before and after controller execution.
<br>
We use Filters for servlet-level tasks such as CORS handling, request wrapping, and security processing.
<br>
We use Interceptors for controller-related tasks such as logging, execution time tracking, and authorization checks.

---

#### 73. How do you create and register an interceptor? (HandlerInterceptor, WebMvcConfigurer, addInterceptors())

To create and register an interceptor in Spring Boot, we follow three steps.
<br>
First, we create an interceptor class by implementing the HandlerInterceptor interface and override methods like preHandle() or afterCompletion().
<br>
Second, we create a configuration class that implements WebMvcConfigurer.
<br>
Finally, we override the addInterceptors() method and register our interceptor using registry.addInterceptor().

---

#### 74. What is Spring AOP?

Spring AOP stands for Aspect-Oriented Programming. It is used to separate cross-cutting concerns from the main business logic of an application.

---

#### 75. What are the types of advice?

Spring AOP provides five main types of advice.

1. Before Advice: Executes before the target method.
2. After Returning Advice: Executes after the method completes successfully.
3. After Throwing Advice: Executes when the method throws an exception.
4. After Advice: Executes after the method completes, whether successfully or with an exception.
5. Around Advice: Executes before and after the target method and gives us control over its execution using ProceedingJoinPoint.

---

#### 76. @After vs @AfterReturning: what is the difference?

After Returning Advice Executes after the method completes successfully. After Advice Executes after the method completes, whether successfully or with an exception.

---

#### 77. What is JoinPoint and ProceedingJoinPoint?

JoinPoint and ProceedingJoinPoint are interfaces used in Spring AOP to access information about the target method execution.

---

#### 78. What is a pointcut expression?

it specifies where we want to apply our additional logic.

---

#### 79. What is an annotation? How do you create a custom annotation?

An annotation is metadata that provides additional information about classes, methods, fields, or other program elements. To create a custom annotation, we use the @interface keyword.

---

#### 80. What are meta-annotations?

Meta-annotations are annotations that are applied to other annotations. For example, @RestController is a meta-annotation because it combines @Controller and @ResponseBody.

---

#### 81. What is a marker annotation? How is it different from an annotation?

A marker annotation is an annotation that does not contain any members or attributes. It is used to provide a signal or metadata to the compiler or framework. For example, @Override and @Deprecated are marker annotations.

---

#### 82. What is JDBC? What is the difference between the JDBC API and a JDBC driver?

JDBC stands for Java Database Connectivity. It is a Java API that allows Java applications to connect and communicate with databases.
<br>
Using JDBC, we can establish database connections, execute SQL queries, and perform CRUD operations.
<br>
The JDBC API provides standard interfaces and classes, such as Connection, Statement, PreparedStatement, and ResultSet.
<br>
A JDBC driver provides the database-specific implementation of these interfaces and enables communication with a particular database, such as MySQL or PostgreSQL.
<br>
In simple words, the JDBC API defines how to communicate with a database, while the JDBC driver makes that communication possible.

---

#### 83. How does a Java application connect to MySQL?

A Java application connects to MySQL using JDBC and the MySQL JDBC driver.
<br>
First, we add the MySQL Connector/J dependency to our project.
<br>
Then, we use DriverManager.getConnection() with the database URL, username, and password to establish a connection.
<br>
After that, we create a Statement or PreparedStatement to execute SQL queries.
<br>
We use ResultSet to process the retrieved data.
<br>
Finally, we close the database resources to avoid resource leaks.

---

#### 84. What is connection pooling? and what is the default pool in Spring Boot?

Connection pooling is a technique where database connections are created in advance and stored in a pool.
<br>
Instead of creating a new connection for every request, the application reuses existing connections from the pool.
<br>
When a database operation is completed, the connection is returned to the pool for reuse.

---

#### 85. What is Spring JDBC?

Spring JDBC is a module of the Spring Framework that simplifies database operations using JDBC.It reduces boilerplate code of jdbc. Its main component is JdbcTemplate, which provides methods to execute SQL queries and process results.

---

#### 86. What is ORM? What are the responsibilities of an ORM framework?

ORM stands for Object-Relational Mapping. It is a technique that maps Java objects to relational database tables. An ORM framework reduces the need to write repetitive SQL and JDBC code.
<br>
Its main responsibilities include:

1. Mapping Java classes to database tables.
2. Performing CRUD operations.
3. Generating SQL queries automatically.
4. Managing relationships between entities.
5. Supporting transaction management.

---

#### 87. What is Hibernate?

Hibernate is a popular ORM framework in Java that simplifies database operations by mapping Java objects to database tables.
<br>
It works on top of JDBC and reduces boilerplate code by handling SQL generation, object mapping, and database operations.
<br>
Hibernate also implements the JPA specification, which defines standard rules for ORM.

---

#### 88. What is JPA? What is the difference between JPA and Hibernate?

JPA stands for Java Persistence API. It is a Java specification that defines a standard way to manage relational database operations using Java objects.
<br>
JPA itself does not provide an implementation. It only defines interfaces, annotations, and rules.
<br>
Hibernate is a popular ORM framework that implements the JPA specification and provides the actual functionality.
<br>
The main difference is that JPA is a specification, whereas Hibernate is an implementation.

---

#### 89. What are @Entity, @Id, EntityManager and EntityManagerFactory?

@Entity is a JPA annotation used to mark a Java class as a database entity. It maps the class to a database table.
<br>
@Id is used to define the primary key of an entity.
<br>
EntityManager is a JPA interface used to perform database operations on entities. It provides methods like persist, find, merge, and remove.
<br>
EntityManagerFactory is a factory interface responsible for creating EntityManager instances.

---

#### 90. What is the difference between Spring ORM and Spring Data JPA?

Spring ORM provides integration between the Spring Framework and ORM technologies like Hibernate and JPA.
<br>
Spring Data JPA provides a higher-level repository abstraction that reduces boilerplate code for database operations.

---

#### 91. What is a persistence context? What is the first-level cache?

A persistence context is an environment in JPA where managed entities are tracked by the EntityManager.
<br>
The first-level cache is the cache associated with the persistence context.
<br>
When we fetch the same entity multiple times using the same EntityManager, Hibernate can return the entity from the first-level cache instead of executing another database query.

---

#### 92. What is dirty checking? How does Hibernate detect a change and run an UPDATE without you calling update()?

Dirty checking is a mechanism in Hibernate that automatically detects changes made to managed entities.
<br>
When Hibernate loads an entity, it stores its original state in the persistence context.
<br>
If we modify the entity, Hibernate compares its current state with the original snapshot during the flush operation.
<br>
If any changes are detected, Hibernate automatically generates and executes the required UPDATE query.

---

#### 93. What is a transaction?

A transaction is a group of database operations that are treated as a single logical unit of work.
<br>
Either all operations are completed successfully, or the transaction is rolled back if something fails.

---

#### 94. How does @Transactional work, and what is the self-invocation problem?

@Transactional annotation is used for transaction management in Spring. Internally, Spring uses AOP proxies to manage transactions.

---

#### 95. When does Spring roll back a transaction by default?

By default, Spring rolls back a transaction when an unchecked exception, such as RuntimeException or Error, occurs.

---

#### 96. What is @PersistenceContext?

@PersistenceContext is a JPA annotation used to inject an EntityManager.

---

#### 97. Explain @OneToOne @OneToMany, @ManyToOne and @ManyToMany.

JPA provides four main relationship annotations to define associations between entities.

1. @OneToOne: One entity is associated with exactly one another entity.
2. @OneToMany: One entity is associated with multiple entities.
3. @ManyToOne: Multiple entities are associated with one entity.
4. @ManyToMany: Multiple entities are associated with multiple another entities.

---

#### 98. What is the owning side vs the inverse side of a relationship?

In JPA, the owning side is the side responsible for managing the relationship in the database, including the foreign key or join table mapping.
<br>
The inverse side is the opposite side of the relationship. It uses the mappedBy attribute to refer to the owning side.

---

#### 99. What does mappedBy do?

The mappedBy attribute is used on the inverse side of a bidirectional relationship in JPA. It tells Hibernate which field in the owning entity manages the relationship.

---

#### 100. What is the difference between Unidirectional and bidirectional relationship?

a unidirectional relationship means one entity can access the related entity, but the other entity cannot access it directly.
<br>
A bidirectional relationship means both entities can access each other.

---

#### 101. What is cascade in JPA?

Cascade in JPA means propagating an operation performed on a parent entity to its related child entities.

---

##### 102. What is the difference between LAZY vs EAGER?

LAZY and EAGER are fetching strategies in JPA that define when related entities are fetched from the database.
<br>
In LAZY fetching, related entities are loaded only when we access the relationship.
<br>
In EAGER fetching, related entities are fetched as part of loading the parent entity.

---

#### 103. What is the default fetch type for @OneToMany, @ManyToMany, @ManyToOne and @OneToOne? Why are they different?

The default fetch types in JPA are:

- OneToMany: LAZY
- ManyToMany: LAZY
- ManyToOne: EAGER
- OneToOne: EAGER

The main reason for this difference is performance and avoiding unnecessary data loading.

---

#### 104. What is the N+1 problem?

The N+1 problem is a performance issue in Hibernate For example, if we fetch 10 Customers and then access their Orders using lazy loading, Hibernate may execute one query for Customers and 10 separate queries for Orders.
<br>
So, the total number of queries becomes 11.
<br>
We can solve this problem using JOIN FETCH.

---

#### 105. What is Spring Data JPA? What problem does it solve?

Spring Data JPA is a module of the Spring Data project. It provides a higher-level repository abstraction that reduces boilerplate code for database operations. It also supports query generation from method names, custom queries using @Query, pagination, and sorting.

---

#### 106. What is a repository proxy?

A repository proxy is a runtime-generated object created by Spring Data JPA for repository interfaces.
<br>
When we extend JpaRepository Spring data JPA provides implementation using SimpleJpaRepository class, we don't need to provide an implementation class manually.

---

#### 107. What is the repository hierarchy?

The Spring Data JPA repository hierarchy starts with the Repository interface, which acts as a marker interface.
<br>
The CrudRepository interface extends Repository and provides basic CRUD operations.
<br>
The PagingAndSortingRepository interface also extends Repository and provides pagination and sorting functionality.
<br>
The JpaRepository interface extends both CrudRepository and PagingAndSortingRepository and provides additional JPA-specific operations like flushing and batch deletion.
<br>
We generally extend JpaRepository in Spring Data JPA applications to get all these features.

---

#### 108. What is query derivation?

Query derivation is a feature of Spring Data JPA that automatically generates queries based on repository method names.

---

#### 109. What is pagination and sorting?

Pagination divides records into smaller pages instead of fetching all records at once. We use PageRequest.of() to specify the page number and page size.
<br>
Sorting arranges records in ascending or descending order using the Sort class.

---

#### 110. What is Spring Security, and what happens when you just add its dependency?

Spring Security is a security framework for Java applications that provides authentication and authorization.
<br>
When we add the Spring Security starter dependency to a Spring Boot application, it automatically applies default security configuration.
<br>
By default, all endpoints require authentication, a default login page is provided, HTTP Basic authentication is enabled, and a generated password is printed in the console.

---

#### 111. What is authentication vs authorization? Which one happens first?

Authentication verifies the identity of a user. Authorization determines what resources or operations a user is allowed to access. Authentication generally happens first, followed by authorization.

---

#### 112. What is the Authentication object? What is the difference between its two stages?

Authentication is an interface that represents the authentication information of the current user.
<br>
It contains information such as the principal, credentials, authorities, and authentication status.
<br>
The Authentication object has two main stages.
<br>
Before authentication, it contains the user's credentials, such as username and password, and its authenticated status is false.
<br>
After successful authentication, it contains the authenticated user's details and granted authorities, and its authenticated status becomes true.

---

#### 113. What are SecurityContextHolder and SecurityContext?

SecurityContextHolder is a utility class in Spring Security that provides access to the current SecurityContext. SecurityContext stores the Authentication object.

---

#### 114. Stateful vs stateless authentication: what is the difference, and when do you use which?

In stateful authentication, the server maintains the user's session after login. In stateless authentication, the server does not maintain a user session. Instead, after successful login, it generates a token, such as a JWT.
<br>
Stateful authentication is commonly used in traditional web applications while stateless authentication is commonly used in REST APIs

---

#### 115. JWT vs opaque token: what is the difference?

JWT and opaque tokens are two types of access tokens used for authentication and authorization. A JWT is a self-contained token that contains claims such as user ID, roles, and expiration time. The server can validate its signature without necessarily contacting a database.
<br>
An opaque token is a random string that does not contain readable user information. The server usually needs to look up in database to validate it.

---

#### 116. What is a bearer token?

A bearer token is an access token that allows whoever possesses it to access protected resources, provided the token is valid

---

#### 117. What is UserDetails? Why does Spring Security need it, and what does it contain?

UserDetails is an interface in Spring Security that represents the user's information required for authentication and authorization. We usually implement this interface to connect our application's user entity with Spring Security. Spring Security uses this information during the authentication process to verify the user's credentials and permissions.

---

#### 118. What is UserDetailsService?

UserDetailsService is an interface in Spring Security used to load user information by username. It provides a method called loadUserByUsername(), which returns a UserDetails object.
<br>
We usually implement this interface to fetch user details from our database. Spring Security then uses the returned UserDetails object to verify the user's credentials and authorities during authentication.

---

#### 119. How do you configure security in modern Spring Boot?

In modern Spring Boot applications, we configure security using a SecurityFilterChain bean instead of extending WebSecurityConfigurerAdapter, which has been removed.

We use HttpSecurity to configure authentication, authorization, CSRF protection, session management, and other security settings. We can define public endpoints using permitAll(), restrict endpoints using hasRole() or hasAuthority(), and require authentication for other requests.

---

#### 120. Why is PasswordEncoder required, and which one should you use?

PasswordEncoder is an interface in Spring Security used to securely hash passwords before storing them in the database. We should never store plain-text passwords because they can be exposed if the database is leaked.
<br>
During registration, we use the encode() method to hash the password. During login, we use matches() to verify the entered password with the stored hash.
<br>
Common implementations include BCrypt, Argon2, PBKDF2, and SCrypt. BCryptPasswordEncoder is a widely used choice.

---

#### 121. What is CSRF, and when should you disable it?

#### 122. What is a salt?

A salt is a random value added to a password before hashing. It ensures that even if two users have the same password, their stored password hashes will be different.

---

#### 123. What is SecurityFilterChain?

SecurityFilterChain is an interface in Spring Security that defines the security filters applied to incoming HTTP requests. These filters handle tasks such as authentication, authorization, CSRF protection, and exception handling.

---

#### 124. Explain the flow of a login request in Spring Security.

When a user sends a login request with a username and password, it first reaches the Servlet Container. servlet container forwards the request to DelegatingFilterProxy then DelegatingFilterProxy forwards the request to FilterChainProxy. FilterChainProxy selects the matching SecurityFilterChain based on the request. Then the configured security filters execute in a specific order. These filters handle authentication, authorization, CSRF protection, and other security tasks.
<br>
then an authentication filter creates an unauthenticated Authentication object and passes it to the AuthenticationManager.
<br>
The AuthenticationManager delegates the authentication process to an appropriate AuthenticationProvider, commonly DaoAuthenticationProvider for username-password authentication.
<br>
The provider uses UserDetailsService to load the user from the database and PasswordEncoder to verify the entered password against the stored encoded password.
<br>
If the credentials are valid, an authenticated Authentication object is returned and stored in the SecurityContext. The user is then considered authenticated, and the application can return a successful response or generate a JWT token.

---

#### 125. Role vs authority: what is the difference?

In Spring Security, a role represents a user's category or responsibility, such as ADMIN, CUSTOMER, or SELLER. An authority represents a specific permission, such as USER_READ, PRODUCT_CREATE, or PRODUCT_DELETE.
<br>
We use hasRole() to check roles and hasAuthority() to check specific permissions.
<br>
One important difference is that hasRole("ADMIN") automatically adds the ROLE\_ prefix and checks for ROLE_ADMIN. On the other hand, hasAuthority() checks the exact authority name provided.

---

#### 126. What is JWT? What does a JWT contain?

JWT stands for JSON Web Token. It is a compact, URL-safe token format commonly used for authentication and securely transferring information between a client and a server.
<br>
A JWT consists of three parts: Header, Payload, and Signature.
<br>
The Header contains the token type and signing algorithm. The Payload contains claims such as user ID, roles, issued time, and expiration time. The Signature is used to verify the token's authenticity

---

#### 127. Where do you store the JWT on the client, and what are the risks?

JWT can be stored on the client side using LocalStorage or Cookies.

---

#### 128. What is a signature in JWT?

A signature is the security part of a JWT that verifies the token's authenticity and integrity.
<br>
The server generates the signature using the encoded header, encoded payload, and a secret key or private key, depending on the signing algorithm.
<br>
When the client sends the JWT back, the server verifies the signature using the corresponding key.
<br>
If someone modifies the header or payload, the signature verification fails.

---

#### 129. What is OAuth 2.0?

OAuth 2.0 is an authorization framework that allows third-party applications to access a user's protected resources without sharing the user's password.

---

#### 130. OAuth 2.0 vs OpenID Connect: what is the difference?

OAuth 2.0 is mainly used for authorization, while OpenID Connect is used for authentication.

---

#### 131. Access token vs ID token vs refresh token: what is the difference, and who uses each one?

An Access Token is used by the client application to access protected APIs on behalf of the user.
<br>
An ID Token is used by the client application to verify the user's identity. It is part of OpenID Connect and contains user information such as user ID and email.
<br>
A Refresh Token is used by the client application to obtain a new Access Token when the current one expires, without asking the user to log in again.

---

#### 132. How does JWT authentication work on every request?

In JWT authentication, the client sends the JWT with every request in the Authorization header using the Bearer scheme.
<br>
In Spring Security, a custom JWT filter intercepts the request and extracts the token.
<br>
The filter validates the token's signature and expiration. If the token is valid, the application extracts the user's identity and authorities.
<br>
Then, it creates an authenticated Authentication object and stores it in the SecurityContextHolder.

---

#### 133. What is JUnit?

JUnit is a popular unit testing framework for Java applications. It is used to write and execute automated test cases to verify whether individual methods or components work as expected.

It provides annotations like @Test, @BeforeEach, @AfterEach, @BeforeAll, and @AfterAll to manage the test lifecycle.

---

#### 134. Unit test vs integration test: what is the difference?

Unit testing means testing an individual class or method independently.
<br>
Integration testing means testing multiple component to check whether they work correctly together.

---

#### 135. What are test doubles?

Test doubles are replacement objects used in testing to replace real dependencies.

---

#### 136. Stubbing vs assertion vs verification: what is the difference?

Stubbing means defining a predefined response for a method call. For example, using Mockito's when().thenReturn().
<br>
Assertion means checking whether the actual result matches the expected result. For example, assertEquals().
<br>
Verification means checking whether a particular method was called as expected. For example, verify() in Mockito.

---

#### 137. How do you unit test a service layer using Mockito? Why do we mock the repository?

To unit test the service layer, we commonly use JUnit and Mockito.
<br>
First, we create a mock object of the repository using @Mock and inject it into the service using @InjectMocks.
<br>
Then we can write test cases using @Test annotation.

---

#### 138. What is @WebMvcTest?

The @WebMvcTest annotation is used to test the controller layer in a Spring Boot application.
<br>
It loads only the required Spring MVC components instead of loading the complete application context.

---

#### 139. What is MockMvc?

We use MockMvc to perform HTTP requests without starting an actual server.

---

#### 140. @Mock vs @MockitoBean vs @WithMockUser: What is the difference?

@Mock is a Mockito annotation used to create mock objects. It is commonly used in unit testing without loading the Spring context.
<br>
@MockitoBean is a Spring testing annotation that creates a mock and registers it in the Spring ApplicationContext, replacing an existing bean when applicable.
<br>
@WithMockUser is a Spring Security testing annotation. It provides a mock authenticated user in the SecurityContext for testing secured endpoints.

---

#### 141. What is a WebSocket? How is it different from HTTP?

WebSocket is a communication protocol that provides persistent, full-duplex communication between a client and a server.
<br>
Once the connection is established, both the client and server can send messages to each other independently without creating a new request every time.
<br>
HTTP follows a request-response model, where the client sends a request and the server sends a response.
<br>
The main difference is that HTTP is generally used for normal API communication, while WebSocket is useful for real-time applications like chat applications, live notifications, and dashboards.

---

#### 142. Why did you use WebSocket and not normal REST APIs for chat?

I used WebSocket instead of only REST APIs because chat applications require real-time, two-way communication.
<br>
With REST APIs, the client has to repeatedly send requests to check for new messages, which can cause unnecessary requests and delays.

---

#### 143. How does the WebSocket connection start?

A WebSocket connection starts with an HTTP handshake and then upgrades to a WebSocket connection.

---

#### 144. What is full-duplex communication?

Full-duplex communication means both the client and server can send and receive data at the same time.
<br>
For example, in a chat application, both users can send messages to each other simultaneously without waiting for the other person to finish.
<br>
WebSocket supports full-duplex communication through a persistent connection.

---

#### 145. What are the advantages of WebSocket?

The main advantages of WebSocket are:

1. It supports real-time communication between the client and server.
2. It provides full-duplex communication, so both sides can send data simultaneously.
3. It has low latency because it uses a persistent connection.

---

#### 146. How did you implement WebSocket in Spring Boot?

I implemented WebSocket in Spring Boot using Spring WebSocket and the STOMP protocol.
<br>
First, I added the WebSocket dependency and created a configuration class using @EnableWebSocketMessageBroker.
<br>
I configured /ws as the connection endpoint, /app as the application destination prefix, and /topic as the message broker prefix.
<br>
Then, I created a controller using @MessageMapping to handle incoming messages and @SendTo to broadcast messages to subscribed clients.
<br>
On the React side, I used the STOMP client library to establish the connection, subscribe to message destinations, and send messages.

---

#### 147. What is STOMP?

STOMP stands for Simple Text Oriented Messaging Protocol.
<br>
It is a messaging protocol that works over WebSocket and provides a structured way to send, receive, and route messages.

---

#### 148. How do you send a message to one particular user, and how do you send to a group?

In Spring Boot, I use SimpMessagingTemplate to send messages to individual users and groups.
<br>
For a particular user, I use convertAndSendToUser(). It sends a message to a specific user using their username and a user-specific destination.
<br>
For group messaging, I use convertAndSend() with a group destination, such as /topic/group/1. All clients subscribed to that destination receive the message.

---

#### 149. How do you know who is online or offline?

I can track users' online and offline status using WebSocket connection events in Spring Boot. I use SessionConnectedEvent when a user connects and SessionDisconnectEvent when a user disconnects.

---

#### 150. What is SMTP?

SMTP stands for Simple Mail Transfer Protocol.
<br>
It is a communication protocol used to send emails from an application to a mail server and between mail servers.

---

#### 151. How did you send emails in Spring Boot?

In Spring Boot, I use Spring Boot Starter Mail to send emails.
<br>
First, I add the mail dependency and configure the SMTP server details, such as host, port, username, and password, in the application properties file.
<br>
Then, I inject JavaMailSender into my EmailService class.
<br>
I create a SimpleMailMessage, set the recipient, subject, and email body, and finally call the send method.

---

#### 152. What is the difference between SimpleMailMessage and MimeMessage? When do you use MimeMessageHelper?

SimpleMailMessage and MimeMessage are both used to send emails in Spring Boot.
<br>
SimpleMailMessage is used for basic plain-text emails, such as OTPs and simple notifications.
<br>
MimeMessage is used for advanced emails. It supports HTML content, attachments, and embedded images.
<br>
I use SimpleMailMessage when I need to send a basic text email, and MimeMessage when I need a rich HTML email or attachments.

---

#### 153. What is Spring Framework

Spring Framework is a Java framework used to develop enterprise and web applications.
<br>
It makes Java development easier by providing features like Inversion of Control, Dependency Injection, Spring MVC, AOP, and transaction management.
<br>
Its main feature is Dependency Injection, which helps manage objects and their dependencies automatically.
<br>
It also makes applications loosely coupled, maintainable, and easy to test.

---

#### 154. What are the key-features of Spring framework?

The key features of the Spring Framework are: IoC, Dependency Injection, Spring MVC, AOP, Transaction Management, Testability.

---

#### 155. Explain the Types of IoC Container.

Spring provides two main types of IoC containers: BeanFactory and ApplicationContext.
<br>

1. BeanFactory: BeanFactory is the basic IoC container in Spring. It creates beans, manages their lifecycle, and provides dependency injection. It generally creates beans lazily when they are requested.
2. ApplicationContext: ApplicationContext is an advanced container built on top of BeanFactory. It provides all BeanFactory features along with additional features like event handling, internationalization, and automatic AOP support.

<br>
The main difference is that ApplicationContext provides more features and is commonly used in modern Spring applications.

---

#### 156. Why IoC is called Inversion of Control?

IoC is called Inversion of Control because the control of object creation and dependency management is transferred from application code to the Spring Container.

---

#### 157. Explain Spring Application Configuration.

Spring Application Configuration means providing instructions to the Spring Container about how to create, configure, and manage beans.
<br>
Spring supports three main types of configuration:

1. XML-based Configuration: We define beans inside an XML file.
2. Annotation-based Configuration: We use annotations like @Component, @Service, and @Autowired to configure beans and their dependencies.
3. Java-based Configuration: We use @Configuration and @Bean annotations to define beans using Java classes.

---

#### 158. How is a Spring Bean Created?

A Spring Bean is created and managed by the Spring IoC Container.
<br>

1. First, we define a bean using annotations like @Component or using @Bean.
2. Spring identifies the bean through component scanning or configuration.
3. Spring creates the bean object.
4. It injects the required dependencies.
5. It performs initialization using methods like @PostConstruct.
6. Finally, the bean becomes ready to use.

---

#### 159. Difference between Java Object and Spring Bean?

A Java object is an instance of a class that we can create manually using the new keyword.
<br>
A Spring Bean is also a Java object, but it is created and managed by the Spring IoC Container.

---

#### 160. Explain the Difference between Spring and Spring Boot

Spring is a Java framework that provides features like Dependency Injection, Spring MVC, AOP, and transaction management.
<br>
Spring Boot is built on top of the Spring Framework. It simplifies application development by providing auto-configuration, starter dependencies, and embedded servers.

---

#### 161. What problems does Spring Boot solve?

Spring Boot solves several problems that developers face while working with the Spring Framework.
<br>

1. It reduces manual configuration through auto-configuration.
2. It simplifies dependency management using starter dependencies.
3. It provides embedded servers like Tomcat, so we don't need to configure an external server separately.
4. It provides production-ready features through Spring Boot Actuator, such as health checks and metrics.

---

#### 162. What is Spring Boot Starter Parent?

Spring Boot Starter Parent is a special Maven parent POM provided by Spring Boot.
<br>
It provides default configurations, dependency management, and Maven plugin configurations.
<br>
It helps us avoid specifying dependency versions manually because it manages compatible versions for us.
<br>
We can use it in our pom.xml through the parent tag.

---

#### 163. What are Stereotype Annotations in Spring?

Stereotype annotations in Spring are used to identify the role of a class and register it as a Spring Bean. The main stereotype annotations are: @Component, @Service, @Repository, @Controller, @RestController.

---

#### 164. What is Spring Boot Actuator?

Spring Boot Actuator is a Spring Boot module used to monitor and manage applications. It provides production-ready endpoints that help us check application health, view application information, monitor metrics, and inspect Spring beans.
<br>
We can add the Actuator dependency to our project and configure which endpoints should be exposed.

---

#### 165. How Spring JDBC it differ from plain JDBC?

Plain JDBC is a standard Java API used to interact with databases, but it requires us to write a lot of boilerplate code.
<br>
We need to manually manage connections, statements, result sets, resource cleanup, and exception handling.
<br>
Spring JDBC simplifies these operations using JdbcTemplate.

---

#### 166. What is the role of a JDBC Driver?

A JDBC Driver is a software component that enables communication between a Java application and a database.
<br>
When a Java application sends a SQL query through JDBC, the driver communicates with the database, executes the request, and returns the result.
<br>
For example, MySQL Connector/J is a JDBC driver used to connect Java applications with MySQL databases.

---

#### 167. What is DriverManager in JDBC?

DriverManager is a class provided by the JDBC API in the java.sql package.
<br>
Its main responsibility is to manage JDBC drivers and establish connections between Java applications and databases.

---

#### 168. What is a ResultSet in JDBC?

ResultSet is an interface in JDBC used to store and retrieve the results returned by a SQL query.
<br>
When we execute a SELECT query using JDBC, it returns a ResultSet object.

---

#### 169. What are the main JDBC components?

The main components of JDBC are: JDBC API, JDBC Driver, DriverManager, Connection, Statement and ResultSet.

---

#### 170. What is Connection in JDBC?

Connection is an interface in JDBC that represents an active connection between a Java application and a database.

---

#### 171. What is Statement in JDBC?

Statement is an interface used to execute SQL queries.

---

#### 172. What is batch processing in JDBC?

Batch processing in JDBC is a technique used to execute multiple SQL statements together instead of executing them one by one.
<br>
JDBC provides methods like addBatch() to add SQL statements and executeBatch() to execute them together.
<br>
It is commonly used when inserting, updating, or deleting a large amount of data.

---

#### 173. What is the difference between DriverManager and DataSource?

DriverManager and DataSource are two ways to obtain database connections in JDBC.
<br>
DriverManager is a built-in JDBC class that establishes connections using the getConnection() method.
<br>
DataSource is a JDBC interface that provides an alternative way to obtain database connections. It can support features like connection pooling and external configuration.
<br>
DriverManager is commonly used in simple applications, whereas DataSource is preferred in enterprise applications because it can provide better connection management and performance.

---

#### 174. CrudRepository vs. JpaRepository

CrudRepository and JpaRepository are interfaces provided by Spring Data.
<br>
CrudRepository provides basic CRUD operations such as save, findById, findAll, and deleteById.
<br>
JpaRepository extends ListCrudRepository and ListPagingAndSortingRepository and provides additional JPA-specific features like flush, batch operations, pagination, and sorting.

---

#### 175. save() vs. saveAndFlush()

Both save() and saveAndFlush() methods are provided by JpaRepository.
<br>
The save() method saves an entity, but it does not guarantee that SQL queries will execute immediately. The changes may be flushed later, usually before transaction commit.
<br>
On the other hand, saveAndFlush() saves the entity and immediately triggers a flush operation.

---

#### 176. What is MVC?

MVC stands for Model-View-Controller. It is a software architectural pattern that divides an application into three main components.

1. Model represents the application's data and business-related information.
2. View is responsible for displaying data to the user.
3. Controller handles incoming user requests and coordinates the application flow.

The main advantage of MVC is separation of concerns. It makes an application easier to maintain, test and manage.

---

#### 177. Difference between Spring Boot and Spring MVC.

Both can work together.
<br>
Spring MVC is a web framework used to develop web applications and REST APIs. It follows the Model-View-Controller architecture and handles HTTP requests and responses.
<br>
On the other hand, Spring Boot simplifies Spring application development by providing auto-configuration, starter dependencies and embedded servers.
<br>
For example, when we add the spring-boot-starter-web dependency to a Spring Boot project, it automatically includes Spring MVC.

---

#### 178. Explain Spring MVC Architecture.

Spring MVC follows the Model-View-Controller architecture to handle HTTP requests and responses.
<br>
Its main component is DispatcherServlet, which acts as a Front Controller.
<br>
When a client sends a request, DispatcherServlet receives it and asks HandlerMapping to find the appropriate controller.
<br>
Then HandlerAdapter invokes the controller method.
<br>
The controller calls the service layer, which may interact with the repository to perform database operations.
<br>
After processing, the controller returns a ModelAndView containing the model data and view name.
<br>
The ViewResolver identifies the actual view, and the View renders the response for the client.

---

#### 179. What are the Key Components of Spring MVC Architecture?

The key components of Spring MVC architecture are:

1. DispatcherServlet: It acts as the Front Controller and receives incoming HTTP requests.
2. HandlerMapping: It identifies the appropriate controller method for a request.
3. HandlerAdapter: It invokes the selected controller method.
4. Controller: It handles requests and coordinates application processing.
5. Model: It holds the data that needs to be displayed.
6. ViewResolver: It resolves the logical view name into an actual view.
7. View: It displays the data to the user.
8. HandlerExceptionResolver: It helps handle exceptions during request processing.
9. HttpMessageConverter: It converts Java objects into JSON or XML and vice versa.

---

#### 180. What is WebApplicationContext in Spring MVC?

WebApplicationContext is a specialized IoC container in Spring designed for web applications. It extends the ApplicationContext interface and provides additional support for web-specific components. In Spring MVC, it manages beans such as controllers, HandlerMappings, HandlerAdapters and ViewResolvers.

---

#### 181. Difference between ApplicationContext and WebApplicationContext in Spring MVC.

ApplicationContext and WebApplicationContext are both IoC containers in Spring.
<br>
ApplicationContext is a general-purpose container used to manage Spring beans in different types of applications.
<br>
WebApplicationContext is a specialized extension of ApplicationContext designed for web applications.
<br>
In Spring MVC, WebApplicationContext manages web-related beans such as controllers, HandlerMappings and ViewResolvers.
<br>
So, the main difference is that ApplicationContext is a general-purpose container, whereas WebApplicationContext is specifically designed for web applications.

---

#### 182. How to perform Validation in Spring MVC?

In Spring MVC, we can perform validation using Jakarta Bean Validation annotations and the @Valid annotation.
<br>
First, we add the spring-boot-starter-validation dependency.
<br>
Then, we apply annotations like @NotNull, @NotBlank, @Email, @Size and @Min to the fields of a DTO.
<br>
In the controller, we use @Valid before the request object. Spring automatically validates the incoming data.
<br>
If validation fails, Spring throws MethodArgumentNotValidException.

---

#### 183. Difference between @RequestBody and @ResponseBody Annotation in Spring MVC.

@RequestBody converts the incoming HTTP request body, usually JSON, into a Java object.
<br>
@ResponseBody converts the Java object returned by a controller method into the HTTP response body, usually JSON.
<br>
Both annotations use HttpMessageConverters for data conversion.

---

#### 184. How to enable CSRF protection in a Spring MVC Application?

We can enable CSRF protection in a Spring MVC application using Spring Security.
<br>
Spring Security provides built-in CSRF protection, which is enabled by default.
<br>
We can configure it using the csrf() method in the SecurityFilterChain.

---

#### 185. How to integrate the Database with the Spring MVC Project?

First, we add the database driver and Spring Data JPA dependencies.
<br>
Second, we configure the database URL, username, and password in the application properties file.

---

#### 186. What do you mean by Bean Validation in Spring MVC?

Bean Validation in Spring MVC is a mechanism used to validate Java objects based on predefined rules.
<br>
It helps us ensure that the incoming data is valid before processing it.

---

#### 187. What is the difference between @SpringBootTest and @WebMvcTest?

@SpringBootTest loads the full Spring application context. It is mainly used for integration testing, where we want to test multiple layers of the application together.
<br>
On the other hand, @WebMvcTest loads only the Spring MVC-related components, mainly controllers. It is used for testing controller endpoints without loading the entire application.

---

#### 188. What does @DataJpaTest do?

@DataJpaTest is a Spring Boot testing annotation used to test the JPA repository layer.
<br>
It loads only the JPA-related components instead of the full application context.

---

#### 189. How do you test REST controllers in Spring Boot?

We can test REST controllers in Spring Boot using @WebMvcTest and MockMvc.
<br>
First, we use @WebMvcTest to load the MVC-related components, mainly the controller we want to test.
<br>
Then, we inject MockMvc to simulate HTTP requests without starting an actual server.
<br>
We mock service dependencies using @MockitoBean so that we can test the controller independently.

---

#### 190. How to configure Authentication in Spring Security?

We can configure authentication in Spring Security using SecurityFilterChain, UserDetailsService, and PasswordEncoder.
<br>
First, we configure SecurityFilterChain to define which endpoints are publicly accessible and which require authentication.
<br>
Second, we implement UserDetailsService to load user details, usually from a database.
<br>
Third, we use PasswordEncoder, such as BCryptPasswordEncoder, to securely encode and verify passwords.
<br>
Spring Security uses AuthenticationManager and AuthenticationProvider to authenticate the user.
<br>
If authentication is successful, the authenticated user's information is stored in the SecurityContext.

---

#### 191. How to configure Authorization in Spring Security?

We can configure authorization in two main ways.
<br>
First, request-level authorization using SecurityFilterChain. We can use methods hasRole(), and hasAuthority() to restrict access to specific endpoints.
<br>
Second, method-level authorization using annotations like @PreAuthorize and @PostAuthorize. For this, we need to enable method security using @EnableMethodSecurity.

---

#### 192. Explain basic authentication in Spring Security.

Basic Authentication is a simple authentication mechanism provided by Spring Security.
<br>
In this approach, the client sends a username and password with every HTTP request using the Authorization header.
<br>
The credentials are combined and encoded using Base64 encoding.
<br>
Spring Security uses the BasicAuthenticationFilter to extract the credentials and authenticate the user through the AuthenticationManager.
<br>
We can enable Basic Authentication using the httpBasic() method in SecurityFilterChain.

---

#### 193. How to Enable and Disable CSRF in Spring Security?

In Spring Security, CSRF protection is enabled by default.
<br>
To explicitly enable or disable CSRF protection, we can configure it using the csrf() method in SecurityFilterChain.

---

#### 194. What is a Filter Chain in Spring Security?

A Filter Chain in Spring Security is a sequence of security filters that process incoming HTTP requests before they reach the controller.
<br>
Each filter performs a specific security task, such as authentication, CSRF protection, logout handling, or authorization.

---

#### 195. How to implement Spring Security in a simple Spring Boot application?

To implement Spring Security in a Spring Boot application, we first add the spring-boot-starter-security dependency.
<br>
After adding this dependency, Spring Boot automatically enables basic security with default configurations.
<br>
Next, we create a SecurityConfig class and define a SecurityFilterChain bean.
<br>
Inside SecurityFilterChain, we configure which endpoints are publicly accessible and which require authentication using methods like permitAll() and authenticated().

---

#### 196. How to configure Spring Security in Spring MVC application?

To configure Spring Security in a Spring MVC application, we first add the Spring Security dependencies.
<br>
Next, we create a security configuration class using @EnableWebSecurity.
<br>
We define a SecurityFilterChain bean to configure authentication, authorization, login, and logout rules.

---

#### 197. How to Get the Current Logged in User Details in Spring Security?

In Spring Security, we can get the current logged-in user's details in 2 common ways.
<br>
First, we can use SecurityContextHolder to access the current SecurityContext and get the Authentication object.
<br>
Second, we can use the @AuthenticationPrincipal annotation to directly inject the current authenticated user's details into a controller method.

---

#### 198. What is @EnableWebSecurity Annotation?

@EnableWebSecurity is an annotation provided by Spring Security that enables web security configuration in a Spring application.
<br>
We commonly use it along with @Configuration to define security rules using a SecurityFilterChain bean.

---

#### 199. What is OAuth and OAuth2 in Spring Security?

OAuth stands for Open Authorization. It is an authorization framework that allows an application to access a user's protected resources without sharing the user's password.
<br>
OAuth 2.0 is a widely used version of this framework

---

#### 200. What is the role of an AuthenticationProvider in Spring Security?

AuthenticationProvider is an important component of Spring Security responsible for verifying user credentials.
<br>
It receives an authentication request from the AuthenticationManager and validates the user's credentials.
<br>
For example, DaoAuthenticationProvider uses UserDetailsService to load user details and PasswordEncoder to verify the password.
<br>
If the credentials are valid, it returns an authenticated Authentication object. Otherwise, it throws an authentication exception.

---

#### 201. How to Secure an Endpoint in Spring Security?

We can secure an endpoint in Spring Security by configuring the SecurityFilterChain bean.
<br>
Using authorizeHttpRequests() and requestMatchers(), we can define access rules for different endpoints.
<br>
For example, we can use permitAll() to allow public access, authenticated() to allow only logged-in users, and hasRole() to restrict access to users with a specific role.

---

#### 202. What is method-level security in Spring Security?

Method-level security in Spring Security allows us to secure individual methods based on user roles and permissions.
<br>
We can enable it using the @EnableMethodSecurity annotation.
<br>
Then, we can use annotations like @PreAuthorize and @PostAuthorize to define access rules.

---

#### 203. What is the difference between AuthenticationManager and AuthenticationProvider?

AuthenticationManager and AuthenticationProvider are two important components of Spring Security.
<br>
AuthenticationManager is responsible for managing the authentication process. It receives an authentication request and delegates it to a suitable AuthenticationProvider.
<br>
AuthenticationProvider performs the actual authentication by verifying the user's credentials.
<br>
For example, ProviderManager is a common implementation of AuthenticationManager, and DaoAuthenticationProvider is an implementation of AuthenticationProvider.

---

#### 204. What is the difference between preAuthorize() and postAuthorize()?

Both @PreAuthorize and @PostAuthorize are method-level security annotations in Spring Security.
<br>
@PreAuthorize checks the user's permissions before executing the method. If the user does not have permission, the method is not executed.
<br>
On the other hand, @PostAuthorize checks authorization after the method execution. It can also check the returned object using returnObject.

---

#### 205. What is the Difference Between hasRole() and hasAnyRole() in Spring Security?

Both hasRole() and hasAnyRole() are used to check user roles in Spring Security.
<br>
The main difference is that hasRole() checks for a single specific role, whereas hasAnyRole() checks multiple roles.

---

#### 206. What is @GeneratedValue in Spring Data JPA?

The @GeneratedValue annotation in JPA is used to automatically generate primary key values for an entity.
<br>
It is generally used along with the @Id annotation.
<br>
It supports four generation strategies: IDENTITY, SEQUENCE, TABLE, and AUTO.
<br>
For example, in MySQL, we commonly use GenerationType.IDENTITY, which generates the ID using the database's auto-increment mechanism.

---

#### 207. What is Repository in Spring Data JPA?

A Repository in Spring Data JPA is an abstraction used to perform database operations.
<br>
It provides ready-made methods for common CRUD operations, such as saving, finding, updating, and deleting records.
<br>
We generally create a repository interface by extending JpaRepository or CrudRepository.

---

#### 208. What is JpaRepository?

JpaRepository is an interface provided by Spring Data JPA.
<br>
It provides ready-made methods for CRUD operations, pagination, sorting, and JPA-specific operations.
<br>
We can create a repository interface by extending JpaRepository and passing the entity class and primary key data type.

---

#### 209. What is the difference between CrudRepository and JpaRepository?

CrudRepository and JpaRepository are interfaces provided by Spring Data.
<br>
CrudRepository provides basic CRUD operations, such as saving, finding, updating, and deleting records.
<br>
On the other hand, JpaRepository provides CRUD operations along with additional features like pagination, sorting, flushing, and batch operations.

---

#### 210. What is the use of save() method?

The save() method in Spring Data JPA is used to insert or update an entity in the database. If the entity is new, it generally performs an INSERT operation. If the entity already exists, it updates the existing record. The save() method returns the saved entity.
<br>
Internally, Spring Data JPA uses the EntityManager's persist()

---

#### 211. What are derived query methods?

Derived query methods in Spring Data JPA are methods whose queries are automatically generated based on their method names.
<br>
We don't need to write SQL or JPQL queries manually.

---

#### 212. What is @Query annotation?

The @Query annotation in Spring Data JPA is used to define custom queries directly inside repository interfaces. It is useful when derived query methods are not sufficient for complex database operations.
<br>
By default, it supports JPQL. We can also write native SQL queries by setting nativeQuery to true.

---

#### 213. What is the difference between JPQL and SQL?

SQL and JPQL are both used to perform database operations, but they work differently.
<br>
SQL stands for Structured Query Language. It works directly with database tables and columns.
<br>
JPQL stands for Java Persistence Query Language. It works with entity classes and their properties instead of database tables and columns.

---

#### 214. What is nativeQuery in Spring Data JPA?

Native query in Spring Data JPA is used to execute SQL queries directly the database instead of using JPQL. We can enable it by setting nativeQuery = true in the @Query annotation.

---

#### 215. What is pagination in Spring Data JPA?

Pagination in Spring Data JPA is used to retrieve large amounts of data in smaller pages instead of fetching all records at once.
<br>
Spring Data JPA provides Pageable, PageRequest, and Page to implement pagination.

---

#### 216. What is sorting in Spring Data JPA?

Sorting in Spring Data JPA is used to arrange database records in ascending or descending order based on a particular field.
<br>
Spring Data JPA provides the Sort class to implement sorting.

---

#### 217. What is the difference between save() and saveAndFlush()?

Both save() and saveAndFlush() methods are used to save entities in Spring Data JPA.
<br>
The main difference is that save() saves the entity, but the SQL query may execute later during flushing.
<br>
On the other hand, saveAndFlush() saves the entity and immediately triggers a flush operation to synchronize pending changes with the database.

1.  What is the difference between a client and a server?
2.  What is HTTP? What is the difference between HTTP and HTTPS?
3.  What does "HTTP is stateless" mean?
4.  What are the main parts of an HTTP request and an HTTP response?
5.  PUT vs PATCH? (And when do you use GET, POST and DELETE?)
6.  Path variable vs query parameter vs request body?
7.  What are HTTP status codes?
8.  What is REST API?
9.  What is an API?
10. What is JSON? Why is it used?
11. What is the difference between an IP address and a port number?
12. What is DNS and how does it work?
13. What is Spring Initializr?
14. What is the difference between JAR and WAR packaging?
15. What is a dependency? How are dependencies managed in a Spring Boot project?
16. What is embedded Tomcat?
17. What is a fat JAR, and why does Spring Boot use it?
18. What is the classpath?
19. What is Maven and why do we need it?
20. Maven vs Gradle?
21. What is pom.xml?
22. What is a starter dependency?
23. What are transitive dependencies?
24. Where does Maven download dependencies from?
25. What is tight coupling?
26. What is Dependency Injection?
27. What is IOC? What is the relationship between IoC and DI?
28. What are the types of DI? which is better and why?
29. What is the Spring IoC Container? What is ApplicationContext?
30. ApplicationContext vs BeanFactory
31. What is a Spring bean?
32. What is autowiring? How does Spring inject a dependency into a bean?
33. What is bean scope? What is the default scope?
34. What do @Configuration and @ComponentScan do?
35. @Component vs @Bean: when do you use each?
36. What is a BeanDefinition?
37. What happens if multiple beans of the same type exist? How do @Primary and @Qualifier help, and which one wins?
38. How does Auto-configuration work?
39. What are request, session and application scopes? Where can they be used?
40. Eager vs lazy initialization. How do you make the whole application lazy?
41. Explain the Spring bean lifecycle.
42. What are @PostConstruct and @PreDestroy? Are destroy callbacks called for prototype beans?
43. What is Spring Boot?
44. What does SpringApplication.run() do?
45. What does @SpringBootApplication contain?
46. What is externalized configuration, and why do we need it?
47. application.properties vs application.yml?
48. If the same property is defined in multiple places, which one wins?
49. What are profiles?
50. @Value vs @ConfigurationProperties: when do you use which?
51. CommandLineRunner vs ApplicationRunner?
52. What is a Servlet? Why do we need it instead of handling raw HTTP with ServerSocket?
53. What is a Servlet Container?
54. External Tomcat vs embedded Tomcat: what is the difference, and why does Spring Boot use embedded Tomcat?
55. What is Spring MVC?
56. What is DispatcherServlet? and how does it get registered in Spring Boot?
57. Explain the request flow in Spring MVC.
58. What is the role of HandlerMapping, HandlerAdapter and ViewResolver?
59. @Controller vs @RestController?
60. @Component vs @Service vs @Repository: what is the difference?
61. @PathVariable vs @RequestParam vs @RequestBody?
62. What is the role of Jackson in a Spring Boot REST API?
63. What is an Entity? What does @Entity do?
64. What is a DTO? Why do we use it?
65. What is ResponseEntity? Why use it instead of returning the object directly?
66. What is global exception handling?
67. @ControllerAdvice vs @RestControllerAdvice?
68. What is a custom exception? Why do we extend RuntimeException and not Exception?
69. What is a Filter? Why do we use Filters, and what are cross-cutting concerns?
70. Where does a Filter sit in the request flow?
71. What is an Interceptor?
72. Filter vs Interceptor: what is the difference, and when do you use which?
73. How do you create and register an interceptor? (HandlerInterceptor, WebMvcConfigurer, addInterceptors())
74. What is Spring AOP?
75. What are the types of advice?
76. @After vs @AfterReturning: what is the difference?
77. What is JoinPoint and ProceedingJoinPoint?
78. What is a pointcut expression?
79. What is an annotation? How do you create a custom annotation?
80. What are meta-annotations?
81. What is a marker annotation? How is it different from an annotation?
82. What is JDBC? What is the difference between the JDBC API and a JDBC driver?
83. How does a Java application connect to MySQL?
84. What is connection pooling? and what is the default pool in Spring Boot?
85. What is Spring JDBC?
86. What is ORM? What are the responsibilities of an ORM framework?
87. What is Hibernate?
88. What is JPA? What is the difference between JPA and Hibernate?
89. What are @Entity, @Id, EntityManager and EntityManagerFactory?
90. What is the difference between Spring ORM and Spring Data JPA?
91. What is a persistence context? What is the first-level cache?
92. What is dirty checking? How does Hibernate detect a change and run an UPDATE without you calling update()?
93. What is a transaction?
94. How does @Transactional work?
95. When does Spring roll back a transaction by default?
96. What is @PersistenceContext?
97. Explain @OneToOne @OneToMany, @ManyToOne and @ManyToMany.
98. What is the owning side vs the inverse side of a relationship?
99. What does mappedBy do?
100.  What is the difference between Unidirectional and bidirectional relationship?
101.  What is cascade in JPA?
102.  What is the difference between LAZY vs EAGER?
103.  What is the default fetch type for @OneToMany, @ManyToMany, @ManyToOne and @OneToOne? Why are they different?
104.  What is the N+1 problem?
105.  What is Spring Data JPA? What problem does it solve?
106.  What is a repository proxy?
107.  What is the repository hierarchy?
108.  What is query derivation?
109.  What is pagination and sorting?
110.  What is Spring Security, and what happens when you just add its dependency?
111.  What is authentication vs authorization? Which one happens first?
112.  What is the Authentication object? What is the difference between its two stages?
113.  What are SecurityContextHolder and SecurityContext?
114.  Stateful vs stateless authentication: what is the difference, and when do you use which?
115.  JWT vs opaque token: what is the difference?
116.  What is a bearer token?
117.  What is UserDetails? Why does Spring Security need it, and what does it contain?
118.  What is UserDetailsService?
119.  How do you configure security in modern Spring Boot?
120.  Why is PasswordEncoder required, and which one should you use?
121.  What is CSRF, and when should you disable it?
122.  What is a salt?
123.  What is SecurityFilterChain?
124.  Explain the flow of a login request in Spring Security.
125.  Role vs authority: what is the difference?
126.  What is JWT? What does a JWT contain?
127.  Where do you store the JWT on the client, and what are the risks?
128.  What is a signature in JWT?
129.  What is OAuth 2.0?
130.  OAuth 2.0 vs OpenID Connect: what is the difference?
131.  Access token vs ID token vs refresh token: what is the difference, and who uses each one?
132.  How does JWT authentication work on every request?
133.  What is JUnit?
134.  Unit test vs integration test: what is the difference?
135.  What are test doubles?
136.  Stubbing vs assertion vs verification: what is the difference?
137.  How do you unit test a service layer using Mockito? Why do we mock the repository?
138.  What is @WebMvcTest?
139.  What is MockMvc?
140.  @Mock vs @MockitoBean vs @WithMockUser: What is the difference?
141.  What is a WebSocket? How is it different from HTTP?
142.  Why did you use WebSocket and not normal REST APIs for chat?
143.  How does the WebSocket connection start?
144.  What is full-duplex communication?
145.  What are the advantages of WebSocket?
146.  How did you implement WebSocket in Spring Boot?
147.  What is STOMP?
148.  How do you send a message to one particular user, and how do you send to a group?
149.  How do you know who is online or offline?
150.  What is SMTP?
151.  How did you send emails in Spring Boot?
152.  What is the difference between SimpleMailMessage and MimeMessage? When do you use MimeMessageHelper?

153.  What is CORS, and how do you configure it in Spring Boot?
154.  What is Spring Framework
155.  What are the key-features of Spring framework
156.  Explain the Types of IoC Container
157.  Why IoC is called Inversion of Control?
158.  Explain Spring Application Configuration
159.  What are the different ways to configure a Spring application
160.  How is a Spring Bean Created?
161.  Difference between Java Object and Spring Bean?
162.  Explain the Difference between Spring and Spring Boot
163.  What problems does Spring Boot solve?
164.  What is the flow of a Spring Boot application?
165.  What is Spring Boot Starter Parent?
166.  What are Stereotype Annotations in Spring?
167.  What is Spring Boot Actuator?
168.  Spring AOP vs AspectJ AOP
169.  How does Spring JDBC handle exceptions?
170.  How Spring JDBC it differ from plain JDBC?
171.  What is the role of a JDBC Driver?
172.  What is DriverManager in JDBC?
173.  What is a ResultSet in JDBC?
174.  What are the main JDBC components?
175.  What is Connection in JDBC?
176.  What is Statement in JDBC?
177.  What is batch processing in JDBC?
178.  What is the difference between DriverManager and DataSource?
179.  CrudRepository vs. JpaRepository
180.  save() vs. saveAndFlush()
181.  What is MVC?
182.  Difference between Spring Boot and Spring MVC
183.  Explain Spring MVC Architecture.
184.  What are the Key Components of Spring MVC Architecture?
185.  Explain the Model-View-Controller (MVC) Design Pattern.
186.  What is WebApplicationContext in Spring MVC?
187.  Difference between ApplicationContext and WebApplicationContext in Spring MVC
188.  How to perform Validation in Spring MVC?
189.  How to perform Exception Handling in Spring MVC?
190.  Difference between @RequestBody and @ResponseBody Annotation in Spring MVC
191.  Explain the Multi Action Controller in Spring MVC.
192.  How to enable CSRF protection in a Spring MVC Application?
193.  How to integrate the Database with the Spring MVC Project?
194.  How to integrate the Database with the Spring MVC Project?
195.  What do you mean by Bean Validation in Spring MVC?
196.  What is the difference between @SpringBootTest and @WebMvcTest?
197.  What does @DataJpaTest do?
198.  How do you test REST controllers in Spring Boot?
199.  How to configure Authentication in Spring Security?
200.  How to configure Authorization in Spring Security?
201.  Explain basic authentication in Spring Security.
202.  How to Enable and Disable CSRF in Spring Security?
203.  What is a Filter Chain in Spring Security?
204.  When to Use requestMatchers() in Spring Security?
205.  How to implement Spring Security in a simple Spring Boot application?
206.  How to configure Spring Security in Spring MVC application?
207.  How to Get the Current Logged in User Details in Spring Security?
208.  What is @EnableWebSecurity Annotation?
209.  What is OAuth and OAuth2 in Spring Security?
210.  What is the role of an AuthenticationProvider in Spring Security?
211.  How to Secure an Endpoint in Spring Security?
212.  What is method-level security in Spring Security?
213.  What is the Difference Between Authentication and AuthenticationManager?
214.  What is the Difference Between hasRole() and hasAnyRole() in Spring Security?
215.  What is @GeneratedValue in Spring Data JPA?
216.  What is the use of @Id in JPA?
217.  What is Repository in Spring Data JPA?
218.  What is JpaRepository?
219.  What is the difference between CrudRepository and JpaRepository?
220.  What is the use of save() method?
221.  What are derived query methods?
222.  What is @Query annotation?
223.  What is the difference between JPQL and SQL?
224.  What is nativeQuery in Spring Data JPA?
225.  What is pagination in Spring Data JPA?
226.  What is sorting in Spring Data JPA?
227.  What is the difference between save() and saveAndFlush()?

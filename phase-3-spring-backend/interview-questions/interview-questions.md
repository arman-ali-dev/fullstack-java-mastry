1. What is the difference between a client and a server?
2. What is HTTP? What is the difference between HTTP and HTTPS?
3. What does "HTTP is stateless" mean?
4. What are the main parts of an HTTP request and an HTTP response?
5. PUT vs PATCH? (And when do you use GET, POST and DELETE?)
6. Path variable vs query parameter vs request body?
7. What are HTTP status codes?
8. What is REST API?
9. What is an API?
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
100. What is the difference between Unidirectional and bidirectional relationship?
101. What is cascade in JPA?
102. What is the difference between LAZY vs EAGER?
103. What is the default fetch type for @OneToMany, @ManyToMany, @ManyToOne and @OneToOne? Why are they different?
104. What is the N+1 problem?
105. What is Spring Data JPA? What problem does it solve?
106. What is a repository proxy?
107. What is the repository hierarchy?
108. What is query derivation?
109. What is pagination and sorting?

110. What is authentication vs authorization? Which one happens first?
111. What is the Authentication object? What is the difference between its two stages?
112. What are SecurityContext and SecurityContextHolder? Why is the context cleared at the end of every request?
113. Stateful (session) vs stateless (token) authentication: what is the difference, and when do you use which?
114. JWT vs opaque token: what is the difference?
115. What is a bearer token?
116. What is UserDetails? Why does Spring Security need it, and what does it contain?
117. What is UserDetailsService?
118. Why should we never store a raw password? Why is encryption not the right fix, and what is hashing?
119. What is a salt? How does matches() work even though the salt is random each time?
120. What is SecurityFilterChain? How do you configure which endpoints are public and which are protected?
121. Explain the flow of a login request in Spring Security.
122. How does JWT authentication work on every request?
123. What is CSRF?
124. What is CORS, and how do you configure it in Spring Boot?
125. Role vs authority: what is the difference?
126. Where do you store the JWT on the client, and what are the risks?
127. What is JWT? What does a JWT contain?
128. What is a signature in JWT?
129. JWT vs JWE: what is the difference, and why is JWT (signature) used more often?
130. What is OAuth 2.0?
131. OAuth 2.0 vs OpenID Connect: what is the difference?
132. Access token vs ID token vs refresh token: what is the difference, and who uses each one?
133. How does Spring Boot handle Google login?
134. Why do we need automated testing instead of manual testing? What are Arrange, Act and Assert?
135. Unit test vs integration test: what is the difference?
136. What are test doubles?
137. Stubbing vs assertion vs verification: what is the difference?
138. How do you unit test a service layer using Mockito? Why do we mock the repository?
139. What is @WebMvcTest? What is MockMvc, and why do we not call the controller method directly?
140. @Mock vs @MockitoBean vs @WithMockUser: What is the difference?
141. What is a WebSocket? How is it different from HTTP?
142. Why did you use WebSocket and not normal REST APIs for chat?
143. How does the WebSocket connection start?
144. What is full-duplex communication?
145. What are the disadvantages of WebSocket?
146. How did you implement WebSocket in Spring Boot?
147. What is STOMP?
148. How do you send a message to one particular user, and how do you send to a group?
149. How do you know who is online or offline?
150. What is SMTP?
151. How did you send emails in Spring Boot?
152. What is the difference between SimpleMailMessage and MimeMessage? When do you use MimeMessageHelper?

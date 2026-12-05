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

110. What is Spring Security, and what happens when you just add its dependency?
111. What is authentication vs authorization? Which one happens first?
112. What is the Authentication object? What is the difference between its two stages?
113. What are SecurityContextHolder and SecurityContext?
114. Stateful vs stateless authentication: what is the difference, and when do you use which?
115. JWT vs opaque token: what is the difference?
116. What is a bearer token?
117. What is UserDetails? Why does Spring Security need it, and what does it contain?
118. What is UserDetailsService?
119. How do you configure security in modern Spring Boot?
120. Why is PasswordEncoder required, and which one should you use?
121. What is CSRF, and when should you disable it?
122. What is a salt?
123. What is SecurityFilterChain?
124. Explain the flow of a login request in Spring Security.
125. Role vs authority: what is the difference?
126. What is CORS, and how do you configure it in Spring Boot?

127. What is a WebSocket? How is it different from HTTP?
128. Why did you use WebSocket and not normal REST APIs for chat?
129. How does the WebSocket connection start?
130. What is full-duplex communication?

131. What are the disadvantages of WebSocket?
132. How did you implement WebSocket in Spring Boot?
133. What is STOMP?
134. How do you send a message to one particular user, and how do you send to a group?
135. How do you know who is online or offline?
136. What is SMTP?
137. How did you send emails in Spring Boot?
138. What is the difference between SimpleMailMessage and MimeMessage? When do you use MimeMessageHelper?

139. Where do you store the JWT on the client, and what are the risks?
140. What is JWT? What does a JWT contain?
141. What is a signature in JWT?
142. JWT vs JWE: what is the difference, and why is JWT (signature) used more often?
143. What is OAuth 2.0?
144. How does JWT authentication work on every request?
145. OAuth 2.0 vs OpenID Connect: what is the difference?
146. Access token vs ID token vs refresh token: what is the difference, and who uses each one?
147. How does Spring Boot handle Google login?
148. Why do we need automated testing instead of manual testing? What are Arrange, Act and Assert?
149. Unit test vs integration test: what is the difference?
150. What are test doubles?
151. Stubbing vs assertion vs verification: what is the difference?
152. How do you unit test a service layer using Mockito? Why do we mock the repository?
153. What is @WebMvcTest? What is MockMvc, and why do we not call the controller method directly?
154. @Mock vs @MockitoBean vs @WithMockUser: What is the difference?

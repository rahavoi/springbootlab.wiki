The most simple security config for Spring Boot:

Just add this dependency to your gradle build script:
`compile("org.springframework.boot:spring-boot-starter-security")`


That's it. Spring will enable a basic security for your app.
Default login: user
Every time the app is started the random password will be generated and logged:
`Using default security password: c7ba09db-8a66-43f2-ac0b-dec63e3bd9a4`
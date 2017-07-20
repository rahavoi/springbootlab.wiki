This will create an app with the listed facets. Springboot uses transitive starter dependencies for each facet. build param supports either gradle or maven. 
`spring init -dweb,data-jpa,h2,thymeleaf --build gradle readinglist`

After the app is generated, you can check the list of dependencies that were used:

Gradle:
`gradle dependencies`

Maven:
`mvn dependency:tree`

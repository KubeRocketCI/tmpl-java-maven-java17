# tmpl-java-maven-java17

KubeRocketCI template for a Spring Boot web application built with Maven on Java 17.

It is a minimal REST service with one endpoint, tests, JaCoCo coverage and Checkstyle.

## Stack

| Component     | Version                                                   |
| ------------- | --------------------------------------------------------- |
| Java          | 17                                                        |
| Spring Boot   | 4.0.6                                                     |
| Build tool    | Maven, wrapper included (`./mvnw`)                        |
| Coverage      | JaCoCo 0.8.14, 50% line coverage minimum per package      |
| Code style    | Checkstyle with `google_checks.xml`, runs in `validate`   |
| Runtime image | `eclipse-temurin:17-jre-alpine`, runs as `nobody:nogroup` |

## Build, test and run

```bash
./mvnw clean verify       # checkstyle, tests, JaCoCo report in target/site/jacoco
./mvnw spring-boot:run    # start on http://localhost:8080
curl localhost:8080/api/hello
```

## Docker

The Dockerfile copies the jar built by Maven, so build first. JVM options come from `JAVA_OPTS`.

```bash
./mvnw clean package
docker build -t tmpl-java-maven-java17 .
docker run --rm -p 8080:8080 -e JAVA_OPTS="-Xmx512m -Xms256m" tmpl-java-maven-java17
```

## Layout

```
pom.xml
Dockerfile
src/main/java/io/kuberocketci/demo/   application and controller
src/test/java/io/kuberocketci/demo/   tests
```

## License

Apache License 2.0, see [LICENSE](LICENSE).

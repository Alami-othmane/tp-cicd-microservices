FROM maven:3.9.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY ./pom.xml ./
COPY ./src ./src
RUN mvn -B clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
ARG JAR_FILE=target/*.jar
COPY --from=builder /app/${JAR_FILE} client-service.jar
ENTRYPOINT ["java", "-jar", "/app/client-service.jar"]

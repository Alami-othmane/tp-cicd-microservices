FROM maven:3.9.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY ./pom.xml ./
COPY ./src ./src
RUN mvn -B clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar gateway-service.jar
ENTRYPOINT ["java", "-jar", "/app/gateway-service.jar"]

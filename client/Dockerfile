FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/*.jar client-service.jar
ENTRYPOINT ["java", "-jar", "/app/client-service.jar"]

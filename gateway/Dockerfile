FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/*.jar gateway-service.jar
ENTRYPOINT ["java", "-jar", "/app/gateway-service.jar"]

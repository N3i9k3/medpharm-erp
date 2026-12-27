FROM eclipse-temurin:21-jre-alpine
WORKDIR /opt
COPY target/user-service-1.0.0.jar user-app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "user-app.jar"]

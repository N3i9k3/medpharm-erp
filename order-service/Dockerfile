FROM eclipse-temurin:21-jre-alpine
WORKDIR /opt
COPY target/order-service-1.0.0.jar order-app.jar
EXPOSE 8083
ENTRYPOINT ["java", "-jar", "order-app.jar"]

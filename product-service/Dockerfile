FROM eclipse-temurin:21-jre-alpine
WORKDIR /opt
COPY target/product-service-1.0.0.jar product-app.jar
EXPOSE 8082
ENTRYPOINT ["java", "-jar", "product-app.jar"]

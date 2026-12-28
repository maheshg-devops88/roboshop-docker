FROM maven:3.5.0-jdk-8-alpine
WORKDIR /app 
COPY src /app/src/
COPY pom.xml /app/
RUN mvn clean package
RUN mv target/shipping-1.0.jar shipping.jar
ENV CART_ENDPOINT=cart:8080
ENV DB_HOST=mysql
CMD ["/bin/java", "-jar", "/app/shipping.jar"]
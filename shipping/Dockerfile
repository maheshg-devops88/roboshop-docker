FROM maven: 3.5.0-jdk-7-alpine
WORKDIR /app 
COPY src /tmp/
COPY pom.xml /tmp/
RUN mvn clean package
RUN target/shipping-1.0.jar shipping.jar
ENV CART_ENDPOINT=cart:8080
ENV DB_HOST=mysql
CMD ["/bin/java", "-jar", "/app/shipping.jar"]
FROM maven:3.9.11 AS builder
WORKDIR /opt/server
COPY src /opt/server/src
COPY *.xml /opt/server/
RUN mvn clean package && \
    mv target/shipping-1.0.jar shipping.jar




FROM eclipse-temurin:17-jre-alpine
EXPOSE 8080
WORKDIR /opt/server
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
LABEL created_by="amaranath" \
      pom.application="java"
COPY --from=builder --chown=roboshop:roboshop /opt/server/shipping.jar /opt/server
ENV CART_ENDPOINT="cart:8080" \ 
    DB_HOST="mysql"
USER roboshop
CMD ["sh", "-c", "sleep 30 && java -jar shipping.jar"]










# FROM maven:3.9.11
# WORKDIR /opt/server
# COPY src /opt/server/src
# COPY *.xml /opt/server/
# RUN mvn clean package
# RUN mv target/shipping-1.0.jar shipping.jar
# ENV CART_ENDPOINT="cart:8080" \ 
#     DB_HOST="mysql"
# CMD ["java" , "-jar" , "shipping.jar"]

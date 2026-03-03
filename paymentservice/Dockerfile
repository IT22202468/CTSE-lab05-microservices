#FROM ubuntu:latest
#LABEL authors="nipun"
#
#ENTRYPOINT ["top", "-b"]

FROM eclipse-temurin:21-jdk
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8083
ENTRYPOINT ["java","-jar","app.jar"]
# Stage 1: Build JAR bang Maven + JDK 17
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app

# Copy pom.xml truoc de tan dung Docker layer cache cho dependencies
COPY pom.xml .
RUN mvn -B -ntp dependency:go-offline

# Copy source code va dong goi file .jar (bo qua test vi test can MySQL dang chay)
COPY src ./src
RUN mvn -B -ntp package -DskipTests

# Stage 2: Chay ung dung bang JRE 17 gon nhe
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tao thu muc uploads va copy file jar tu stage build
RUN mkdir -p /app/uploads
COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]

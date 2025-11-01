# syntax=docker/dockerfile:1

# ==============================
# Build stage (compile JAR)
# ==============================
FROM eclipse-temurin:17-jdk AS build
WORKDIR /app

# Copy POM first (for dependency caching)
COPY pom.xml ./
RUN mvn -q -B -DskipTests dependency:go-offline

# Copy source code and build
COPY src ./src
RUN mvn -q -B -DskipTests clean package

# ==============================
# Runtime stage (run JAR)
# ==============================
FROM eclipse-temurin:17-jre
WORKDIR /app

# Set timezone and default JVM options
ENV TZ=Asia/Jakarta
ENV JAVA_OPTS=""

# Copy compiled JAR from build stage
COPY --from=build /app/target/*-1.0.0.jar /app/app.jar

# Copy DB config (sensorbackend.properties)
COPY sensorbackend.properties /app/sensorbackend.properties

# Expose backend port
EXPOSE 8080

# Run the application
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]

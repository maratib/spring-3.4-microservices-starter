# Use the java 
FROM eclipse-temurin:21

# Maintainer 
LABEL org.opencontainers.image.authors="maratib@gmail.com"

# Set the working directory
WORKDIR /app

# Copy the jar file
COPY target/*.jar /app/gateway-server.jar

# Run the jar
ENTRYPOINT ["java", "-jar", "gateway-server.jar"]
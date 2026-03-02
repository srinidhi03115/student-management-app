FROM eclipse-temurin:17-jre-alpine
WORKDIR /app    
COPY .  .
RUN ./mvnw clean package -DskipTests
EXPOSE 8008
CMD ["java", "-jar", "target/*.jar"]
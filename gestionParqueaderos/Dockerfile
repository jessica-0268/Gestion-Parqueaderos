
# Imagen base con Java 21
FROM eclipse-temurin:21-jre

# Carpeta de trabajo dentro del contenedor
WORKDIR /app

# Copiar nuestro JAR de Spring Boot
COPY target/gestionParqueaderos-0.0.1-SNAPSHOT.jar app.jar

# Puerto de nuestra API
EXPOSE 8080

# Ejecutar nuestra aplicación
ENTRYPOINT ["java", "-jar", "app.jar"]

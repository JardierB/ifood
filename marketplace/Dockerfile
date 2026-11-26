
# ETAPA 1 - BUILD
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

COPY pom.xml .
COPY src ./src

RUN mvn package -DskipTests

# ETAPA 2 - RUNTIME
FROM eclipse-temurin:21-jre

WORKDIR /work

COPY --from=build --chown=1001:0 /workspace/target/quarkus-app/lib/ ./lib/
COPY --from=build --chown=1001:0 /workspace/target/quarkus-app/*.jar ./
COPY --from=build --chown=1001:0 /workspace/target/quarkus-app/app/ ./app/
COPY --from=build --chown=1001:0 /workspace/target/quarkus-app/quarkus/ ./quarkus/

EXPOSE 8081

ENV QUARKUS_HTTP_HOST=0.0.0.0

USER 1001

ENTRYPOINT ["java", "-jar", "quarkus-run.jar"]

# syntax=docker/dockerfile:1.7
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY mvnw pom.xml ./
COPY .mvn .mvn
COPY jburrow-protocol/pom.xml jburrow-protocol/
COPY jburrow-server-core/pom.xml jburrow-server-core/
COPY jburrow-server-api/pom.xml jburrow-server-api/
COPY jburrow-server/pom.xml jburrow-server/
COPY jburrow-client-core/pom.xml jburrow-client-core/
COPY jburrow-cli/pom.xml jburrow-cli/
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q -pl jburrow-server -am dependency:go-offline
COPY . .
ARG GIT_COMMIT=unknown
# The build context has no .git, so the commit arrives as a build argument and lands in build-info.properties.
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q -pl jburrow-server -am package \
      -DskipTests -Dspotless.check.skip=true -Dmaven.gitcommitid.skip=true \
      -Djburrow.git.commit=${GIT_COMMIT}
# A plain jar with its lib/ beside it, not the launcher layout: the class data sharing archive only holds classes
# from the JDK's own class loaders, and the launcher loads the application through one of its own.
RUN java -Djarmode=tools -jar jburrow-server/target/jburrow-server-*.jar extract --layers --destination /extracted \
 && mv /extracted/application/jburrow-server-*.jar /extracted/application/jburrow-server.jar

FROM eclipse-temurin:21-jre
ARG GIT_COMMIT=unknown
ARG VERSION=unknown
LABEL org.opencontainers.image.title="jburrow-server" \
      org.opencontainers.image.source="https://github.com/Wamitinewton/jburrow" \
      org.opencontainers.image.description="JBurrow tunneling server" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.revision="${GIT_COMMIT}" \
      org.opencontainers.image.version="${VERSION}"
ENV TZ=UTC
RUN groupadd --system --gid 10001 jburrow && useradd --system --uid 10001 --gid jburrow --no-create-home jburrow
WORKDIR /app
COPY --from=build /extracted/dependencies/ ./
COPY --from=build /extracted/spring-boot-loader/ ./
COPY --from=build /extracted/snapshot-dependencies/ ./
COPY --from=build /extracted/application/ ./
# Startup is part of the gap a deploy leaves in every tunnel. The training run refreshes the context with the cds
# profile (no database, nothing bound), exits before any lifecycle starts, and archives every class it loaded, so
# the real start maps them instead of loading and verifying them again.
RUN java -XX:ArchiveClassesAtExit=application.jsa -Dspring.context.exit=onRefresh \
      -Dspring.profiles.active=prod,cds -jar jburrow-server.jar > /dev/null
USER 10001
EXPOSE 7080 7090 7091
ENTRYPOINT ["java", "-XX:SharedArchiveFile=application.jsa", "-jar", "jburrow-server.jar"]

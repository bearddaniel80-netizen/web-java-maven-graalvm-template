# syntax=docker/dockerfile:1.7
# ---------- Common Git Stage ----------
FROM alpine:latest AS git-base

RUN --mount=type=cache,target=/var/cache/apk \
    apk update && \
    apk add git

# ------- assembly ---------------
FROM git-base AS assembly

ARG DOMAIN
ARG APP_LANG
ARG BUILD_FILE
ARG EXT

ENV BUILD_FILE=${BUILD_FILE}

ENV APP_LANG=${APP_LANG}

ENV EXT=${EXT}

ENV DOMAIN=${DOMAIN}

ENV BUILD_DIR=/build-downloads
ENV COMMON_DIR=/common-downloads
ENV DOMAIN_DIR=/${DOMAIN}-downloads

ENV GIT_REPO=web-${APP_LANG}-lib

ENV GIT_URL=https://github.com/bearddaniel80-netizen/${GIT_REPO}.git

RUN git clone -b build --single-branch ${GIT_URL} ${BUILD_DIR}

RUN git clone -b common --single-branch ${GIT_URL} ${COMMON_DIR}

RUN git clone -b ${DOMAIN} --single-branch ${GIT_URL} ${DOMAIN_DIR}

# ........ build file ..........
WORKDIR /app/build

RUN cp ${BUILD_DIR}/${BUILD_FILE} .
RUN mv ${BUILD_FILE} pom.xml

# ........ actual code ..........
WORKDIR /app/${APP_LANG}/src/main/${APP_LANG}/example

RUN cp ${COMMON_DIR}/Application.${EXT} .
RUN cp -R ${COMMON_DIR}/config .
RUN cp -R ${COMMON_DIR}/web .
RUN cp -R ${DOMAIN_DIR}/config .
RUN cp -R ${DOMAIN_DIR}/dto .
RUN cp -R ${DOMAIN_DIR}/security .
RUN cp -R ${DOMAIN_DIR}/service .

# ........ resources ..............
WORKDIR /app/${APP_LANG}/src/main

RUN cp -R ${DOMAIN_DIR}/resources .

# ---------- Maven distribution ----------
# Reuse Maven from the official image so we don't hardcode a version/URL
FROM maven:3-eclipse-temurin-21 AS maven-dist

# -------- build (GraalVM native image) ----------------
FROM ghcr.io/graalvm/native-image-community:21 AS build

ARG APP_LANG
ENV APP_LANG=${APP_LANG}

# Maven's start script uses standard unix tools; findutils is harmless if present
RUN microdnf install -y findutils && microdnf clean all

COPY --from=maven-dist /usr/share/maven /opt/maven
ENV MAVEN_HOME=/opt/maven
ENV PATH="${MAVEN_HOME}/bin:${PATH}"

WORKDIR /app

COPY --from=assembly /app/build ./

# Pre-fetch dependencies (cached until pom.xml changes)
RUN --mount=type=cache,target=/root/.m2,sharing=locked \
    mvn -B -q -Pnative dependency:go-offline

COPY ${APP_LANG}/ .

COPY --from=assembly /app/${APP_LANG} .

# Remove -DskipTests to run spring test
# Output binary: /app/target/aql
RUN --mount=type=cache,target=/root/.m2,sharing=locked \
    mvn -B -Pnative -DskipTests native:compile

# ---------- Native runtime ----------
# No JRE needed. Binary is dynamically linked against glibc, so use a glibc base.
FROM debian:bookworm-slim AS runtime
WORKDIR /app
COPY --from=build /app/build/target/aql ./aql
ENTRYPOINT ["./aql"]
# Base image (Java 21 example — adjust as needed)
FROM mcr.microsoft.com/devcontainers/java:1-21

# Install Gradle 10
RUN apt update \
    && apt install -y wget unzip \
    && wget https://services.gradle.org/distributions/gradle-9.2.1-bin.zip -O /tmp/gradle.zip \
    && unzip /tmp/gradle.zip -d /opt/gradle \
    && ln -s /opt/gradle/gradle-9.2.1/bin/gradle /usr/local/bin/gradle \
    && rm /tmp/gradle.zip

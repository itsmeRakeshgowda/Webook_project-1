FROM ubuntu:22.04
ARG TOMCAT_VERSION=9.0.96

RUN apt-get update && apt-get install -y --no-install-recommends openjdk-17-jre-headless curl \
    && rm -rf /var/lib/apt/lists/*

ADD https://archive.apache.org/dist/tomcat/tomcat-9/v${TOMCAT_VERSION}/bin/apache-tomcat-${TOMCAT_VERSION}.tar.gz /tmp/tomcat.tar.gz
RUN mkdir /opt/tomcat && tar -xzf /tmp/tomcat.tar.gz -C /opt/tomcat --strip-components=1 && rm /tmp/tomcat.tar.gz

COPY addressbook.war /opt/tomcat/webapps/
EXPOSE 8080
CMD ["/opt/tomcat/bin/catalina.sh", "run"]

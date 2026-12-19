# Local-demo build of the same content the cluster serves via ConfigMap.
#
#   docker build -t tomcat-demo tomcat-demo/
#   docker run -p 8080:8080 tomcat-demo
#
# The Chainguard tomcat image (via the internal mirror, no auth) is a drop-in
# replacement for the official image: CATALINA_HOME=/usr/local/tomcat, ships an
# empty webapps/, runs as uid 65532.
FROM fastcast-dev.self-hosted.io/cgr/tomcat:10-jdk11@sha256:43f3b191a0970f0fafdffe2d892811e1d0600ef68e0c9478bcc5c2c229cd1f3a

COPY webapp/ /usr/local/tomcat/webapps/ROOT/

EXPOSE 8080

# Subir uma aplicação em debug

java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=3434 -jar ./energy-generation-1.0.99-SNAPSHOT.jar
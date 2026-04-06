# Comandos docker

## Entrar no container
docker exec -it 2175f3099504 bash

## Copiar para dentro do docker: 
docker cp ./invoice-generate-2.10.1-SNAPSHOT.jar 2175f3099504:/app/invoice-generate.jar

## Reiniciar
docker restart 2175f3099504


# Exemplo
no diretório: /home/ce01/scripts/arl/docker

docker cp ./invoice-generate-2.10.1-SNAPSHOT.jar 9b1bf734b93c:/app/invoice-generate.jar
docker restart 9b1bf734b93c


no diretório: ~/cpqd/rep/invoice-generate/api

mvn clean install
scp target/invoice-generate-2.10.1-SNAPSHOT.jar ce01@bm4eapp01:/home/ce01/scripts/arl/docker/.

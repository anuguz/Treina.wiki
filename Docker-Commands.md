Ubicação do docker no host:
/var/lib/docker/

Habilitando no boot:
[root@localhost ~]# systemctl enable docker.service

Star serviço docker
[root@localhost ~]# systemctl start docker

Verificando o status:
[root@localhost ~]# systemctl status docker.service

Accesar e trabalhar dentro container
[root@localhost ~]# docker run -t -i <imagem> </bin/bash>

sudo systemctl restart docker
sudo systemctl docker start
docker ps -a

Para listar as imagens que você tem: docker images
#Para remover containers: docker rm
#Para remover imagens: docker rmi
#Parar e reiniciar container: docker start / docker stop 

Rodar comandos dentro do container
#docker run -d --net host -d --restart=always -p 8080:8080 -p 50000:50000 -u 0 -v jenkins-shared-volume:/var/jenkins_home -t --name jenkins jenkins
#docker exec -ti -u root 904a4fc1057b bash
#docker exec 1330ef2146c4 cat /var/jenkins_home/secrets/initialAdminPassword

Sair do container
Ctl+p + Ctl+q

##########################################################################
docker run -d \
  -it \
  --name <container> \
  -v source=<volume>,target=/app \
  <image>:latest


######################-Storage-#########################################
docker system df
docker system df -v
######################-Volumens-#########################################
Listar volumens
#docker volume ls

Mostra as configurações de alocação do container
#docker inspect 8b71d94b7b95

Determinar um volume somente para leitura
#docker run -d --name 8b71d94b7b95 -v /var/app:ro jenkins

Mapear uma pasta do container a um host
#docker run -d --name 8b71d94b7b95 -v /var/app:/var/www/html jenkins

##################-Volume entre containers-###########################
#docker stop 8b71d94b7b95 (caso o container esteja ativo)
#docker create -v /dados --name 8b71d94b7b95 jenkins /bin/true

Novo containeer apontando ao volumen dados
#docker run -d --volumes-from dados--name 8b71d94b7b95 jenkins

**Caso precise apontar outro container ao volumen, so preciso apontar ao container
   com volumen(Caso remover o qq container, ele nao perde dados no segundo cont.)
#docker run -d --volumes-from 8b71d94b7b95 --name 1ce324a09c52 jenkins

**Apaga todos os volumenes que não estan sendo utilizados
#docker volume prune

#####################-Backups-#################################
Salva um backup .tar
docker save -o bkp_jenkins.tar anuguz/bkp_8b71d94b7b95
##########################################################################

docker attach  – Acessar dentro do container e trabalhar a partir dele.
docker build   – A partir de instruções de um arquivo Dockerfile eu possa criar uma imagem.
docker commit  – Cria uma imagem a partir de um container.
docker cp      – Copia arquivos ou diretórios do container para o host.
docker create  – Cria um novo container.
docker diff    – Exibe as alterações feitas no filesystem do container.
docker events  – Exibe os eventos do container em tempo real.
docker exec    – Executa uma instrução dentro do container que está rodando sem precisar atachar nele.
docker export  – Exporta um container para um arquivo .tar.
docker history – Exibe o histórico de comandos que foram executados dentro do container.
docker images  – Lista as imagens disponíveis no host.
docker import  – Importa uma imagem .tar para o host.
docker info    – Exibe as informações sobre o host.
docker inspect – Exibe r o json com todas as configurações do container.
docker kill    – Da Poweroff no container.
docker load    – Carrega a imagem de um arquivo .tar.
docker login   – Registra ou faz o login em um servidor de registry.
docker logout  – Faz o logout de um servidor de registry.
docker logs    – Exibe os logs de um container.
docker port    – Abre uma porta do host e do container.
docker network – Gerenciamento das redes do Docker.
docker node    – Gerenciamento dos nodes do Docker Swarm.
docker pause   – Pausa o container.
docker port    – Lista as portas mapeadas de um container.
docker ps      – Lista todos os containers.
docker pull    – Faz o pull de uma imagem a partir de um servidor de registry.
docker push    – Faz o push de uma imagem a partir de um servidor de registry.
docker rename  – Renomeia um container existente.
docker restart – Restarta um container que está rodando ou parado.
docker rm      – Remove um ou mais containeres.
docker rmi     – Remove uma ou mais imagens.
docker run     – Executa um comando em um novo container.
docker save    – Salva a imagem em um arquivo .tar.
docker search  – Procura por uma imagem no Docker Hub.
docker service – Gernciamento dos serviços do Docker.
docker start   – Inicia um container que esteja parado.
docker stats   – Exibe informações de uso de CPU, memória e rede.
docker stop    – Para um container que esteja rodando.
docker swarm   – Clusterização das aplicações em uma orquestração de várias containers, aplicações junto.
docker tag     – Coloca tag em uma imagem para o repositorio.
docker top     – Exibe os processos rodando em um container.
docker unpause – Inicia um container que está em pause.
docker update  – Atualiza a configuração de um ou mais containers.
docker version – Exibe as versões de API, Client e Server do host.
docker volume  – Gerenciamento dos volumes no Docker.
docker wait    – Aguarda o retorno da execução de um container para iniciar esse container.


#######################################################################

************Docker push**************
-Upload de imagens no DOckerHub

1, Renomear tag das imagens criadas (para nao ter duplicidades - boa pratica/precise ter o caminho do usuario: /anuguz/..)
#docker tag 5b117edd0b76 anuguz/alm/ubuntu:1.01

2, Fazer login 
#docker login --username=xxxx
password: yyy
**xxx:username
**yyy:senha

3, Fazer o upload
docker push <usuario>/<nome da imagem>

#######################################################3

*********Conf do Firewall*******************
https://www.linode.com/docs/security/firewalls/configure-firewall-with-ufw

export https_proxy=https://<user>:<pass>@<ip proxy>:<port>/
export http_proxy=http://<user>:<pass>@<ip proxy>:<port>/
export ftp_proxy=http://<user>:<pass>@<ip proxy>:<port>/
//for curl instruction!!!

https://www.ivankrizsan.se/2016/06/09/create-a-private-docker-registry/
//Docker + Sonar

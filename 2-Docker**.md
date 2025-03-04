
**1. Docker**

[Doc Docker](https://docs.docker.com/reference/) <br>


**Treinamentos**

0 - [How to Install Docker and Docker compose on CentOS 8](https://serverspace.io/support/help/how-to-install-docker-on-centos-8/) - OK <br>
0 - [Docker - Instalação, Configuração e Primeiros Passos](https://balta.io/blog/docker-instalacao-configuracao-e-primeiros-passos) <br>

0 - [Docker e Docker Compose do zero ao Deploy](https://www.youtube.com/watch?v=yb2udL9GG2U) - **OK** <br>
1 - [TUDO O QUE VOCÊ PRECISA SABER SOBRE DOCKER EM 2022](https://www.youtube.com/watch?v=MeFyp4VnNx0) - **OK** <br>
2 - [Seus primeiros passos no universo DevOps + Docker](https://www.youtube.com/watch?v=GqWL46dIvac&list=RDCMUCUy0NlW6WlVFj8V3xhXegYQ&start_radio=1&rv=GqWL46dIvac&t=5502) - OK // [[O lab estar na VM SRV-UBUNTU-SERVER - TOP]]<br>
3.0 - [O mínimo de Docker pro profissional DevOps ](https://www.youtube.com/watch?v=n2UQ-HtfM0g) - OK // [[Base de projeto]] <br>
3.1 - [Introdução ao docker](https://www.youtube.com/watch?v=ScmgXebitlQ&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT) - [[BASE]] - Aula 04 - 3:17 <br>

3.2 - [Docker do Zero a Produção](https://www.youtube.com/watch?v=62jN36WLBLk) - OK<br>
5 - [Docker: Compreendendo e utilizando !](https://www.udemy.com/course/docker-compreendendo-e-utilizando/)<br>
6 - [Docker para Sysadmins e Developers](https://www.udemy.com/course/docker-para-sysadmins-e-developers/) <br>
7 - [Docker para DEV e Administradores de Redes](https://www.udemy.com/course/docker-para-desenvolvedores-e-administradores-de-redes/?gclid=CjwKCAiAhKycBhAQEiwAgf19ese_3Lff5m2Vt3SylKas1LZL_MoOUHhT1TXCEeZ-bKeqWfJFsZvVnxoC-zQQAvD_BwE) <br>
8 - [Mastering Docker the devops way by School of Devops®](https://www.udemy.com/course/zero-to-docker/) <br>

Associado a [DevOps-Docker](https://github.com/Wanderson304/DevOps-Docker/wiki/1---Treinamentos) <br>

**Outros**

[Um guia para iniciantes em Docker — como criar sua primeira aplicação com o Docker](https://www.freecodecamp.org/portuguese/news/um-guia-para-iniciantes-em-docker-como-criar-sua-primeira-aplicacao-com-o-docker/) <br>
[Docker - Como instala-lo, baixar imagens, inicializar contêineres, criar banco de dados e volumes](https://www.dio.me/articles/docker-como-instala-lo-baixar-imagens-inicializar-conteineres-criar-banco-de-dados-e-volumes) <br>
[Comandos básicos](https://medium.com/xp-inc/principais-comandos-docker-f9b02e6944cd) <br>
[Comandos mais utilizados no Docker](https://woliveiras.com.br/posts/comandos-mais-utilizados-no-docker/) <br>
[Docker - Dica Rápida: conectando a um container em execução](https://renatogroffe.medium.com/docker-dica-r%C3%A1pida-conectando-a-um-container-em-execu%C3%A7%C3%A3o-5648e5a90161) <br>
[Brincando com a listagem de containers Docker](https://jtemporal.com/brincando-com-a-listagem-de-containers-docker/) <br>
[Iniciar container e utilizar terminal em um container terminado](https://cursos.alura.com.br/forum/topico-iniciar-container-e-utilizar-terminal-em-um-container-terminado-46535) <br>

[Mysql on Docker : On-Premise & AWS Cloud](https://www.udemy.com/course/foundation-to-mysql-database-on-docker-on-prem-aws-cloud/) <br>
[Gerenciando containers Docker – Parte 1](https://www.jlcp.com.br/gerenciado-containers-docker-parte1/) <br>
[Gerenciando containers Docker – Parte 2](https://www.jlcp.com.br/gerenciando-containers-docker-parte-2/) <br>
[Conceitos redes Docker](https://www.jlcp.com.br/conceitos-redes-docker/) <br>
[Gerenciamento de redes Docker](https://www.jlcp.com.br/gerenciamento-de-redes-docker/) <br>
[Como usar DNS em containers Docker](https://www.jlcp.com.br/como-usar-dns-em-containers-docker-2/) <br>

[CONFIGURANDO O NGINX COMO PROXY REVERSO NO DOCKER](https://conzatech.com/configurando-o-nginx-como-proxy-reverso-no-docker/) <br>
[Como Provisionar e Gerenciar Hosts Remotos do Docker com Docker Machine no Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/como-provisionar-e-gerenciar-hosts-remotos-do-docker-com-docker-machine-no-ubuntu-18-04-pt) <br>
[Docker – Gerenciamento avançado de recursos](https://www.linuxnaweb.com/docker-gerenciamento-avancado-de-recursos/) <br>

**Comandos Úteis**

- Pesquisar por uma imagem: _docker search [nome da sua imagem]_ <br>
- Baixar uma imagem: docker _image pull [nome da imagem]_ <br>
- listar imagens: _docker container ls_ <br>
- listar networks: _docker network ls_ <br>
- listar volumes: _docker volume ls_ <br>
- Listar todos os containers que estão rodando: _docker container ls_ <br>
- Listar todos os containers Up e parados: _docker ps -a_ <br>
- Listar todos os containers que estão [[rodando]] ou [[parados]]: _docker container ls -a_ <br>
- Listar o ID de todos os containers que estão [[rodando]] ou [[parados]]: _docker container ls -aq_
- Listar container que não estão sendo mais usados/parados: _docker container ls -a_ <br>
- Listar fazer pesquisa por um container especifico: _docker ps -a | grep nginx_ <br>
- Criar um container no modo iterativo: _docker container run -it ubuntu /bin/bash_  - [[Já inicia dentro do S.O]] <br>
- Iniciar um container no modo shell (acessar o container): docker start -ai [Id_container] - [[Já inicia dentro do S.O]]<br>
- Iniciar um container: _docker run -it -d nome_do_container_ // [[ -it e -d roda em segundo plano e não ficamos preso no container. Pode resumer assim -dit ]] <br>
- Iniciar um container e depois matar: _docker run --rm -it nome_do_container_ // [[ --it mata o conteiner depois que ele realizar seu proposito ]] <br>
- Rodar um container definindo o nome e hostname: _docker container run -dit --name debian1 --hostname c1 debian_
- Rodar um container super Mário: docker container run -it -p 8080:8080 pengbai/docker-supermario <br>
- Rodar um container: _docker start [id_do_container]_ <br>
- Rodar um container em execução com segundo plano: _docker container run -d [ Nome da imagem]_ - [[Fica rodando]] <br>
- Rodar um comando dentro de um container sem precisar etsar dentro dele: docker container exec [nome_do_conteiner] [comando_linux] <br>
- [[Iniciar]] um container: _docker start [id_do_container]_ <br>
- [[Iniciar um container]] em modo interativo: docker start -ai [ID_CONTAINER]] - [[Acessar o sistema do container]] <br>
- [[Iniciar todos os containers]] do servidor: [[docker container start  $(docker container ls -aq)]] <br>
- [[Parar]] um container: _docker stop [id_do_container]_ <br>
- [[Parar todos os containers]] do servidor: [[docker container stop  $(docker container ls -aq)]] <br>
- Acessar um container: _docker attach (id_container ou nome_container)_** <br>
- Acessar um container em modo interativo: _docker exec -it CONTAINER_ID /bin/bash_ - [[Com bash]]<br>
- Acessar um container em modo interativo: _docker exec -it CONTAINER_ID /bin/sh_ - [[Com sh]]<br>
- Acessar um container em modo interativo sem permissão de root: _docker exec -u [usuario] -it CONTAINER_ID /bin/bash _ - [[bash ou sh]]<br>
- Sair de dentro de um container: _ctrl+d ou digitar exit_<br>

- Excluir imagens não utilizadas: _docker image prune_ <br>
- Excluir imagem docker rmi [NOME_IMAGEM] <br>
- Excluir todas as imagens: _docker image rm $(docker image ls -q)_ <br>
- Excluir todas as imagens de forma forçada: _docker image rm -f $(docker image ls -q)_ <br>
- Excluir todos os conitainer de forma forçada: _docker container  rm -f $(docker container  ls -aq)_ <br>
- Excluir um container: docker container rm [nome] ou [ID] do container <br>
- Excluir todos os container que estão [[rodando]] ou [[parados]] // [[Opção 01]]: docker container rm $(docker container ls -aq)   <br>
- Excluir todos os container que estão [[rodando]] ou [[parados]] // [[Opção 02]]: docker container ls -aq | xargs docker container rm <br>
- Exibir logs do container: _docker container logs [nome_do_container]_ <br>
- Exibir o histórico de criação de uma imagem: _docker image history [nome_da_imagem]_ <br>
- Exibir detalhes de uma imagem inspecionar informações de uma imagem: _docker image inspect [nome_da_imagem]_ <br>
- Construir uma imagem a partir do Dockerfile: _docker build -t [nome-da-imagem] ._ (O ponto significa diretório atual) <br>
- Construir criar uma imagem a partir de outra imagem: <br>
  _docker container commit [nome_imagem_existente] [nome_imagem_que_sera_gerada]_ <br>
- Salvar e impacotar uma imagem criada: <br>
  _docker image save [nome_da_imagem_que_quer_salvar] -o [caiminho_onde_será_salva/nome_atribuido].tar
- Carregar uma imagem local: _docker image load -i [nome_da_imagem_local]_ <br>
- Pesquisrar item usando o inspect: 
  _docker image inspect debian -f "{{ json .[NOme_do_item_dentro_do_espect }}" | jq_  // [[ Verificar se o jq estar instalado ]] <br>
- Exibir o local onde ficam as imagem (No Ubuntu) <br>
  _ls -l /var/lib/docker/image/overlay2/layerdb/sha256 <br>
- Filtrar imgens pelo repositório [[Opção 01]]<br>
  _docker image ls | head -n1; docker image ls | grep [nome_do_repositorio_local] // [[ O head -n1 retorna o cabeçario da lista de imagens ]] <br> 
- Filtrar imgens pelo repositório [[Opção 02]]<br>
_docker image ls | egrep "REPOSITORY|[nome_do_repositorio_local]"
  
**Projetos**

[Projeto PHP e MySQL](https://www.youtube.com/watch?v=gZRMWIX2P-I&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=7) - [[TOP]] - OK<br>
[CRIANDO UM CLUSTER DOCKER EM ALTA DISPONIBILIDADE](https://www.youtube.com/watch?v=KcchpghyrMQ&t=21s) <br>
[Como rodar MySQL com Docker?](https://www.youtube.com/watch?v=S9BbUxmFaQI) <br>
[MySQL no Docker para desenvolvedores](https://www.youtube.com/watch?v=NB90MurXiQo&t=13s) <br>
[Como fazer deploy do MySQL em Docker](https://www.youtube.com/watch?v=YpoWbngIBoM) <br>

[COMO UTILIZAR POSTGRES NO DOCKER](https://www.youtube.com/watch?v=sDXGVGqBNXw) <br>
[Postgres e PGAdmin diretamente pelo Docker](https://www.youtube.com/watch?v=CdoBvd_bPdk&t=75s) <br>
[[TUTORIAL] Como rodar um banco de dados Postgres no Docker](https://www.youtube.com/watch?v=WzMpOnyLAU4&t=4s) <br>

[Construção de um Cluster de Docker Swarm | Do zero até a Aplicação no AR!](https://www.youtube.com/watch?v=W7o30oi70Jk&t=13s) <br>
[Curso de Docker - 16 Nginx](https://www.youtube.com/watch?v=pLXLA-r1OsE&t=21s) <br>
[Deploy Nginx com HTTPS - Site Seguro Grátis! Nginx com Docker](https://www.youtube.com/watch?v=ltwt2WcH_S8&t=523s) <br>




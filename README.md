# Projeto do Módulo de Docker - FullCycle 3.0

Este repositório contém o projeto desenvolvido durante o módulo de Docker do curso FullCycle 3.0.

## O que foi aprendido:

Neste módulo, aprendi a utilizar o Docker para criar e gerenciar ambientes de desenvolvimento e produção conteinerizados. Os principais conceitos abordados foram:

- **Criação de Imagens Docker:** Escrever `Dockerfile` para diferentes serviços, como:
    - **Node.js:** Uma aplicação simples "Hello FullCycle".
    - **Nginx:** Atuando como um reverse proxy para a aplicação Node.js.
    - **Laravel:** Configurando um ambiente completo para uma aplicação Laravel.
- **Orquestração de Contêineres com Docker Compose:** Utilizar o `docker-compose.yml` para definir e executar uma aplicação multi-contêiner, incluindo:
    - Um serviço `web` (Nginx).
    - Um serviço `app` (Node.js).
    - Um serviço `db` (MySQL).
- **Comunicação entre Contêineres:** Configurar a rede para que os contêineres (Nginx, Node, Laravel, MySQL) pudessem se comunicar entre si.
- **Persistência de Dados:** Utilizar volumes para persistir os dados do banco de dados MySQL, garantindo que os dados não sejam perdidos quando o contêiner é reiniciado.
- **Otimização de Imagens:** Criar imagens de produção menores e mais seguras (ex: `Dockerfile.prod`).
- **Gerenciamento do Ciclo de Vida:** Comandos essenciais do Docker para construir, executar, parar e remover contêineres e imagens.

## Estrutura do Projeto

- `/html`: Arquivos HTML simples servidos pelo Nginx.
- `/laravel`: Aplicação Laravel com seu `Dockerfile`.
- `/mysql`: Arquivos de dados do MySQL (ignorado pelo git).
- `/nginx`: Configuração do Nginx e `Dockerfile`.
- `/node`: Aplicação Node.js com seu `Dockerfile`.
- `docker-compose.yml`: Arquivo principal do Docker Compose para orquestrar os serviços de Node.js, Nginx e MySQL.
- `docker-compose.laravel.yml`: Arquivo Docker Compose específico para o ambiente Laravel.

Este projeto demonstra a capacidade de criar um ambiente de desenvolvimento complexo e isolado utilizando as principais ferramentas do ecossistema Docker.

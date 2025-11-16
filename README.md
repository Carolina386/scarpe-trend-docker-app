# Landing Page de Tênis com Docker Compose

Este projeto demonstra a utilização de uma aplicação web estática (Landing Page) e um banco de dados PostgreSQL usando o Docker Compose.

## 🚀 Tecnologias

* **Frontend:** HTML5, CSS3 (Landing Page)
* **Servidor Web:** Nginx (servindo o frontend)
* **Orquestração:** Docker Compose
* **Banco de Dados (Exemplo):** PostgreSQL (pronto para integração com Backend futuramente)

---

## 🏗️ Estrutura do Projeto

A estrutura do ambiente Docker está da seguinte forma: 

portfolio-app/
├── frontend/             # Contém o index.html, CSS, e imagens do site.
├── nginx/                # Contém o arquivo de configuração customizado do Nginx (nginx.conf).
├── docker-compose.yml    # Define os serviços (web_server e db).
├── Dockerfile.frontend   # Instruções para construir a imagem do Nginx.
└── README.md             # Este arquivo.




⚙️ Como Rodar o Projeto

Siga os passos abaixo para iniciar o ambiente completo de desenvolvimento.

Pré-requisitos:

Você precisa ter o Docker e o Docker Compose instalados na sua máquina.

1. Clonar o Repositório do Docker Compose
Primeiro, clone este repositório que contém os arquivos de configuração do Docker:


git clone https://github.com/Carolina386/scarpe-trend-docker-app.git
cd scarpe-trend-docker-app

2. Baixar o Código da Landing Page:

Execute o comando para que você possa construir a imagem e iniciar os serviços:

docker compose up -d --build

3. Acessar a Aplicação:

Acesse no seu navegador. O Nginx está configurado para expor a porta 8080:


http://localhost:8080

4. Como parar o projeto:

Para poder desligar e remover todos os contêineres e a rede definida pelo docker-compose.yml

docker compose down

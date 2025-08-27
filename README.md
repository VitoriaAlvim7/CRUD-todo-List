
# Projeto Todo-List (Full-Stack Multiplataforma)

## 🎯 Objetivo

Desenvolver uma aplicação completa para gerenciar uma lista de tarefas (Todo List), O projeto consiste em:

1.  **Backend REST API**: Um servidor robusto feito em Spring Boot que centraliza todas as regras de negócio e o acesso aos dados.
2.  **Cliente Web**: Uma aplicação moderna e reativa (SPA) feita em Angular.

## ✨ Features

* **Gerenciamento de Tarefas**: Funcionalidades completas de CRUD (Criar, Ler, Atualizar, Deletar).
* **API RESTful**: Backend desacoplado que serve os dados para múltiplos clientes de forma consistente.
* **Cliente Web Reativo**: Interface web fluida, sem recarregamento de página.

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologia | Descrição |
| :--- | :--- | :--- |
| **Backend (API)** | Java 21, Spring Boot | Criação da API REST e regras de negócio. |
| | Spring Data JPA | Persistência de dados de forma simplificada. |
| | H2 Database | Banco de dados em memória para desenvolvimento. |
| | Maven | Gerenciador de dependências e build do projeto Java. |
| **Frontend (Web)** | Angular, TypeScript | Construção da interface de usuário (SPA). |
| | HTML & CSS | Estrutura e estilização da aplicação. |

## 📁 Estrutura do Projeto

O projeto é dividido em duas pastas principais, cada uma representando uma parte da aplicação:

1.  `todo-list-api/`: Contém todo o código-fonte do backend (servidor).
2.  `todo-list-web/`: Contém todo o código-fonte do cliente web.

## 🚀 Como Executar a Aplicação Completa

Siga os passos abaixo para executar todo o ecossistema do projeto em seu ambiente local.

### Pré-requisitos

Antes de começar, garanta que você tenha as seguintes ferramentas instaladas:
* [Java JDK](https://www.oracle.com/java/technologies/downloads/) (versão 21 ou superior)
* [Apache Maven](https://maven.apache.org/download.cgi)
* [Node.js e npm](https://nodejs.org/en/) (para o cliente web)
* [Angular CLI](https://angular.io/cli) (`npm install -g @angular/cli`) (para o cliente web)
* Uma IDE Java como [IntelliJ IDEA](https://www.jetbrains.com/idea/) ou [Eclipse](https://www.eclipse.org/downloads/) (recomendado para o cliente desktop)

---

### Passo a Passo

**1. Clone o Repositório**
```
git clone https://github.com/VitoriaAlvim7/CRUD-todo-List.git
cd todo-list
```
2. Execute o Backend (API)
O backend deve estar em execução para que o cliente web funcione.

Abra um terminal na pasta do projeto.

```

# Navegue até o diretório da API
cd todo-list-api

# Compile o projeto e inicie o servidor Spring Boot
mvn spring-boot:run

```
O backend estará em execução em http://localhost:8080. Mantenha este terminal aberto.

3. Execute o Cliente Web (Angular)

Abra um novo terminal.
```
# Navegue até o diretório da aplicação web
cd todo-list-web

# Instale as dependências
npm install

# Inicie o servidor de desenvolvimento
ng serve
A aplicação web estará acessível no seu navegador em http://localhost:4200.
```

👨‍💻 Desenvolvido por
Vitoria Alvim

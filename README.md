# StockCare – Backend(JAVA)

Sistema de gerenciamento de estoque para insumos médicos, desenvolvido em **Java com Spring Boot**, com **autenticação JWT**, **controle de usuários** e **auditoria de movimentações**.

---

## 🚑 O que o sistema resolve?

O StockCare resolve o problema de **controle e rastreabilidade de insumos médicos**, permitindo que instituições tenham uma visão clara sobre:

* Quantidade de insumos disponíveis
* Entradas e saídas de estoque
* Fornecedores vinculados
* Usuários responsáveis por cada movimentação

O sistema evita perdas, inconsistências de estoque e falhas de auditoria, garantindo **segurança, organização e confiabilidade**.

---

## 🧪 Tecnologias utilizadas

* **Java 17**
* **Spring Boot**
* Spring Web (API REST)
* Spring Data JPA
* Spring Security
* **JWT (JSON Web Token)**
* **PostgreSQL**
* Bean Validation
* Swagger / OpenAPI

---

## ▶️ Como rodar o projeto localmente

### Pré-requisitos

* Java 17+
* Maven
* PostgreSQL

### Passos

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/stockcare-backend.git
```

2. Configure o banco de dados no `application.yml`:

```yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/stockcare
    username: postgres
    password: postgres
```

3. Execute o projeto:

```bash
mvn spring-boot:run
```

4. Acesse a documentação da API:

```
http://localhost:8080/swagger-ui.html
```

---

## ⚙️ Funcionalidades

* Autenticação de usuários com JWT
* Cadastro e gerenciamento de usuários
* Cadastro de insumos médicos
* Cadastro de fornecedores
* Controle de movimentações de estoque (entrada e saída)
* Auditoria completa (usuário, data e ação)
* Validações de dados com Bean Validation
* API documentada com Swagger

---

## 🧱 Arquitetura do projeto

```
src/main/java/br/com/stockcare
├── controller
├── service
├── repository
├── dto
├── model
├── exception
├── security
└── config
```

Arquitetura em camadas, seguindo boas práticas de desenvolvimento backend e padrões utilizados no mercado.

---

## 🎯 Objetivo do projeto

Projeto desenvolvido com foco em **qualidade de código**, **boas práticas**, **segurança** e **preparação para o mercado**, podendo ser utilizado como **Trabalho de Conclusão de Curso (TCC)** e **portfólio profissional**.

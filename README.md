# 🚗 Parking Control API

API REST desenvolvida com Spring Boot para gerenciamento de vagas de estacionamento em condomínios.

## 📌 Funcionalidades

- ✅ Cadastro de vagas de estacionamento
- ✅ Validação de dados únicos:
  - Placa do carro
  - Número da vaga
  - Apartamento + bloco
- ✅ Listagem paginada de vagas
- ✅ Busca por ID
- ✅ Atualização de registros
- ✅ Exclusão de vagas

## 🛠️ Tecnologias utilizadas

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- PostgreSQL
- Maven

## 📂 Estrutura

- `Controller` → Camada de entrada (requisições HTTP)
- `Service` → Regras de negócio
- `Repository` → Acesso ao banco de dados
- `Model` → Entidade da aplicação
- `DTO` → Transferência de dados

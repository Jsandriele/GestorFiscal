# GestorFiscal

**Sistema Full Stack de Gestão de Clientes, Empresas e Documentos Fiscais**

O GestorFiscal é uma aplicação Full Stack desenvolvida para facilitar o gerenciamento de clientes, empresas e documentos fiscais em um ambiente centralizado.

O sistema tem como objetivo oferecer organização das informações, acompanhamento dos documentos e controle das operações, utilizando Java com Spring Boot no backend, React com TypeScript no frontend e SQL Server como banco de dados.

> **Status:** Em desenvolvimento 🚧

## 🎯 Objetivo

Desenvolver uma aplicação web para centralizar o gerenciamento de clientes, empresas e documentos fiscais, aplicando boas práticas de programação, arquitetura em camadas, APIs REST e modelagem relacional de dados.

## 🚀 Funcionalidades

### Dashboard
- Indicadores de clientes ativos.
- Quantidade de empresas cadastradas.
- Total de documentos cadastrados e processados.
- Acompanhamento dos status.
- Gráficos e indicadores.

### Clientes
- Cadastro, consulta, edição e exclusão.
- Pesquisa e filtros.
- Gerenciamento dos dados cadastrais.

### Empresas
- Cadastro de empresas.
- Associação de empresas aos clientes.
- Consulta e atualização dos dados.
- Controle de situação no sistema.

### Documentos fiscais
- Cadastro de documentos.
- Associação com clientes e empresas.
- Classificação por tipo.
- Controle de status: pendente, processado e concluído.
- Pesquisa e filtros.
- Histórico de alterações.

### Relatórios
- Relatórios de clientes.
- Relatórios de empresas.
- Relatórios de documentos.
- Filtros por período e status.

### Usuários
- Cadastro e gerenciamento de usuários.
- Autenticação.
- Controle de perfis de acesso.

## 🛠️ Tecnologias

### Backend
- Java 21
- Spring Boot 3.4
- Spring Web
- Spring Data JPA
- Hibernate
- Spring Security
- JWT
- Bean Validation
- Gradle
- JUnit 5
- Mockito

### Banco de dados
- Microsoft SQL Server
- SQL
- Entity Mapping com JPA

### Frontend
- React
- TypeScript
- Material UI (MUI)
- Axios
- React Router

### Ferramentas
- Git e GitHub
- IntelliJ IDEA / Visual Studio Code
- SQL Server Management Studio
- Swagger / OpenAPI

## 🗄️ Modelagem do banco de dados

O banco será desenvolvido no SQL Server, utilizando relacionamentos, chaves primárias, chaves estrangeiras e restrições de integridade.

Tabelas previstas:

| Tabela | Descrição |
|---|---|
| Usuarios | Dados dos usuários do sistema. |
| Clientes | Informações dos clientes. |
| Empresas | Empresas vinculadas aos clientes. |
| DocumentosFiscais | Documentos cadastrados. |
| HistoricoDocumentos | Histórico de alterações dos documentos. |

## 🏗️ Arquitetura do backend

O backend será desenvolvido com Spring Boot, utilizando arquitetura em camadas:

- **Controller:** recebe e responde às requisições HTTP.
- **Service:** concentra as regras de negócio.
- **Repository:** realiza o acesso aos dados com Spring Data JPA.
- **Entity:** representa as entidades persistidas no banco.
- **DTO:** define os objetos de entrada e saída da API.
- **Config:** concentra configurações de segurança e infraestrutura.

## 📂 Estrutura prevista

```text
GestorFiscal/
│
├── backend/
│   └── gestor-fiscal/
│       └── src/main/java/
│           └── br/com/gestorfiscal/
│               ├── controller/
│               ├── service/
│               ├── repository/
│               ├── entity/
│               ├── dto/
│               ├── config/
│               └── exception/
│
├── frontend/
│   └── gestor-fiscal/
│       └── src/
│           ├── components/
│           ├── pages/
│           ├── services/
│           ├── routes/
│           └── types/
│
└── README.md
```

## ▶️ Como executar

### Pré-requisitos
- JDK 21.
- Gradle.
- SQL Server.
- Node.js e npm.

### Backend

```bash
cd backend/gestor-fiscal
./gradlew bootRun
```

No Windows, utilize:

```bash
gradlew.bat bootRun
```

### Frontend

```bash
cd frontend/gestor-fiscal
npm install
npm run dev
```

As configurações de conexão com o banco e as variáveis de ambiente serão documentadas durante a implementação.

## 🔐 Segurança

O projeto prevê:
- Autenticação com Spring Security.
- Autorização por perfil.
- Autenticação baseada em JWT.
- Validação de dados.
- Proteção de informações sensíveis.

## 📚 Conhecimentos aplicados

- Programação Orientada a Objetos com Java.
- Desenvolvimento de APIs REST.
- Spring Boot e injeção de dependências.
- Persistência de dados com Spring Data JPA.
- Consultas e relacionamentos SQL.
- Arquitetura em camadas.
- Validação e tratamento de exceções.
- Testes unitários com JUnit e Mockito.
- Integração entre React e APIs REST.
- Versionamento com Git.

## 👩‍💻 Desenvolvedora

**Jaqueline Oliveira**

Analista de Sistemas | Desenvolvedora Full Stack.

[LinkedIn](https://linkedin.com/in/jaqueline-oliveira-devfrontend/)

---

Projeto desenvolvido para fins de aprendizado, prática de desenvolvimento Full Stack e construção de portfólio profissional.

**Observação:** O GestorFiscal é um sistema demonstrativo de gerenciamento de documentos. Não realiza emissão, transmissão ou validação oficial de documentos fiscais junto aos órgãos governamentais.

# 💼 Sistema de Faturas com Microserviços

Sistema completo de gestão de faturas desenvolvido com arquitetura de microserviços, demonstrando integração entre diferentes tecnologias e boas práticas de desenvolvimento. 

## 🏗️ Arquitetura

O sistema foi desenvolvido seguindo os princípios de microserviços, com separação clara de responsabilidades:

### Frontend
- **Angular** - Interface moderna e responsiva para gestão de faturas
- **Porta**: 4200

### Backend Services
- **Invoice API** (.NET) - Gerenciamento de faturas e transações
- **Inventory Service** (Go) - Controle de estoque e produtos
- **Portas**: 8080 e 8081 respectivamente

### Banco de Dados
- **PostgreSQL** - Dois bancos isolados por serviço
- **Inventory DB**: porta 5433
- **Invoice DB**: porta 5432

## 🚀 Tecnologias Utilizadas

- **Frontend**: Angular, TypeScript, HTML5, CSS3
- **Backend**: .NET Core, Go (Gin framework)
- **Banco de Dados**: PostgreSQL
- **Containerização**: Docker & Docker Compose
- **Arquitetura**: Microserviços com comunicação HTTP

## 🛠️ Instalação e Execução

O projeto utiliza Docker Compose para orquestração completa dos serviços:

```bash
# Clone o repositório e navegue até a pasta
cd /home/davi/projects/microservices-invoice-system

# Inicie todos os serviços
docker compose up --build

# Para parar os serviços
docker compose down
```

## 🌐 Acesso aos Serviços

Após a execução, os serviços estarão disponíveis em:

- **Frontend**: http://localhost:4200
- **Invoice API**: http://localhost:8080
- **Inventory Service**: http://localhost:8081

## 📁 Estrutura do Projeto

```
microservices-invoice-system/
├── invoice-frontend/       # Aplicação Angular
├── invoice-api/           # API .NET Core
├── inventory-service/     # Serviço Go
└── docker-compose.yml     # Orquestração dos containers
```

## ✨ Funcionalidades Implementadas

- **Gestão de Faturas**: Criação, edição e listagem de faturas
- **Controle de Estoque**: Gerenciamento de produtos e inventário
- **Interface Responsiva**: Frontend moderno com Angular
- **APIs RESTful**: Endpoints bem estruturados e documentados
- **Isolamento de Dados**: Bancos separados por domínio
- **Containerização**: Deploy simplificado com Docker

## 🔧 Configuração de Desenvolvimento

O ambiente foi configurado para facilitar o desenvolvimento:

- **Hot Reload**: Alterações refletidas automaticamente
- **Imagens Otimizadas**: Base Alpine para containers leves
- **Logs Centralizados**: Monitoramento facilitado via Docker Compose
- **Ambiente Isolado**: Cada serviço em seu próprio container
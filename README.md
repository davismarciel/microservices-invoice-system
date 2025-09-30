# 🚀 Projeto de Teste - Microserviços

Sistema simples de microserviços para teste de vaga de emprego.

## 📋 Serviços

- **Frontend**: Angular (porta 4200)
- **Invoice API**: .NET (porta 8080) 
- **Inventory Service**: Go (porta 8081)
- **PostgreSQL Inventory**: porta 5433
- **PostgreSQL Invoice**: porta 5432

## 🛠️ Como Executar

```bash
# Na pasta raiz dos projetos
cd /home/davi/projects

# Iniciar todos os serviços
docker compose up --build

# Para parar
docker compose down
```

## 🌐 URLs

- Frontend: http://localhost:4200
- Invoice API: http://localhost:8080
- Inventory Service: http://localhost:8081

## 📁 Estrutura

```
projects/
├── invoice-frontend/       # Angular
├── invoice-api/           # .NET API
├── inventory-service/     # Go API
└── docker-compose.yml     # Orquestração
```

## ⚡ Desenvolvimento

Todos os Dockerfiles estão otimizados para desenvolvimento:
- Hot reload habilitado
- Imagens leves (Alpine)
- Sem multi-stage builds
- Configuração simples
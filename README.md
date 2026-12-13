# Meu sistema com Docker

Aplicação web simples de contador de visitas com arquitetura em três camadas orquestrada pelo Docker Compose.

## Serviços
- **frontend (Nginx):** Serve a página na porta 8080 e encaminha as chamadas /api/ para a API.
- **api (Flask):** Registra cada visita no banco de dados e retorna o total acumulado na porta interna 3000.
- **db (PostgreSQL 16):** Armazena os registros de visitas de forma persistente em um volume Docker.

## Como rodar
Suba o sistema com: docker compose up -d --build
Acesse no navegador: http://localhost:8080

## Como desligar
Para parar e remover os containers: docker compose down
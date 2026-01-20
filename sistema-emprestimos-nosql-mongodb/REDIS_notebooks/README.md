# Fundamentos de Redis — Sistema de Empréstimos (NoSQL)

Este repositório faz parte do projeto Sistema de Empréstimos e contém o módulo de Fundamentos de Redis. O objetivo é demonstrar o uso do Redis como cache, armazenamento em memória e mensageria (Pub/Sub), integrando com MongoDB para simular um cenário real de aplicação.

## Estrutura

- 01_fundamentos_redis.ipynb
- 02_cache_com_mongodb.ipynb
- 03_redis_avancado.ipynb
- README.md

## Objetivo do módulo

O módulo foi desenvolvido para ensinar e aplicar os principais conceitos do Redis, com foco em:

- Conexão e configuração
- Estruturas de dados básicas (strings, hashes, lists, sets)
- Cache com TTL (tempo de expiração)
- Integração com MongoDB para reduzir latência de consultas
- Métricas de cache (hits, misses, sets)
- Pub/Sub para eventos e comunicação entre serviços
- Boas práticas de serialização e uso de cache

## Pré-requisitos

- Docker
- Python 3.12+
- JupyterLab

## Como executar

1) Rodar Redis via Docker:
docker run -d --name redis -p 6379:6379 redis:7

2) Rodar MongoDB via Docker (opcional):
docker run -d --name mongodb -p 27017:27017 mongo:7

3) Instalar dependências:
pip install redis pymongo

## Conteúdo dos notebooks

### 01_fundamentos_redis.ipynb
- Introdução ao Redis
- Conexão com o banco
- Testes de CRUD com Redis
- Estruturas de dados básicas (string, hash, list, set)

### 02_cache_com_mongodb.ipynb
- Integração MongoDB + Redis
- Implementação de cache para consultas MongoDB
- TTL e expiração de cache
- Conversão de ObjectId para string para serialização
- Validação e testes de cache

### 03_redis_avancado.ipynb
- Métricas de cache (hits, misses, sets)
- Implementação de logs e contadores no Redis
- Pub/Sub para publicação e escuta de eventos
- Boas práticas de uso do Redis em produção

## Resultados esperados

Ao final do módulo, o estudante deve ser capaz de:

- Implementar cache com TTL em aplicações reais
- Reduzir latência de consultas usando Redis como cache
- Monitorar a eficiência do cache com métricas
- Utilizar Redis como broker simples de eventos (Pub/Sub)
- Integrar Redis com MongoDB em um fluxo real de dados
- Aplicar boas práticas de serialização e estruturação de dados em Redis

## Observações

- O Redis é um banco em memória e não deve ser usado como banco primário de dados críticos.
- O objetivo deste módulo é demonstrar fundamentos e boas práticas, não uma solução completa de produção.
- Os notebooks são feitos para execução em JupyterLab e podem ser adaptados para aplicações reais.

## Autor

João Henrique Pereira da Penha  
https://github.com/joaohppenha

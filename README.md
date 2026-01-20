# Sistema de Emprestimos Consignados (NoSQL Multi-Banco)

## Visao Geral
Este projeto e um laboratorio completo de engenharia de dados NoSQL, aplicado a um sistema de emprestimos consignados. O objetivo e demonstrar o uso de diferentes bancos NoSQL para resolver problemas reais de dados, seguindo boas praticas de modelagem, performance e arquitetura distribuida.

O projeto foi desenvolvido em JupyterLab, com notebooks que documentam todo o processo: modelagem, ingestao, consultas, otimizacao e operacoes CRUD. O foco e criar um portfolio robusto, com entregaveis claros e aplicaveis ao mundo real.

---

## Objetivo do Projeto
Construir um sistema de emprestimos consignados usando tres bancos NoSQL diferentes, cada um com um proposito especifico:

* **MongoDB**: armazenamento principal dos dados (document store).
* **Redis**: cache e metricas (in-memory data store).
* **Cassandra**: consultas rapidas e escalaveis por cliente (distributed wide-column store).

O projeto demonstra como escolher a tecnologia certa para cada necessidade, alem de integrar os componentes em um fluxo de dados consistente.

---

## Arquitetura do Sistema
O sistema simula o ciclo de vida de um emprestimo consignado atraves das seguintes funcionalidades:

* Cadastro de clientes.
* Criacao de emprestimos.
* Consultas por cliente.
* Atualizacoes de status.
* Metricas de acesso e performance.
* Cache para otimizar consultas recorrentes.
* Consultas analiticas com agregacoes.

Cada componente e executado via Docker, e o desenvolvimento foi feito dentro de JupyterLab, garantindo rastreabilidade e documentacao completa.

---

## Tecnologias e Ferramentas Utilizadas

### Linguagens
* **Python**: Principal linguagem para scripts, queries e automacoes.
* **CQL (Cassandra Query Language)**: Linguagem de consulta do Cassandra.

### Ferramentas
* **JupyterLab**: Ambiente de desenvolvimento e documentacao.
* **Docker**: Orquestracao dos servicos de banco de dados.

---

## Proximos Passos
* Implementar testes automatizados utilizando **pytest**.
* Configurar esteira de **CI/CD** para validacao dos notebooks e scripts.

# Fundamentos de Cassandra (Sistema de Empréstimos Consignados)

## Descricao
Este repositorio contem os notebooks de fundamentos de Cassandra aplicados ao projeto de sistema de emprestimos consignados. O objetivo e demonstrar a modelagem orientada a consultas, criacao de keyspace e tabelas, insercao de dados e operacoes CRUD usando Cassandra em JupyterLab.

---

## Estrutura do Projeto

* **01_modelagem_e_insercao_cassandra.ipynb**: Caderno com modelagem, criacao de keyspace e tabela, e insercao de 30 registros simulados.
* **02_crud_cassandra.ipynb**: Caderno com operacoes CRUD (Create, Read, Update, Delete) na tabela Cassandra.

---

## Como Usar

1. Inicie o container do Cassandra.
2. Abra o JupyterLab.
3. Execute os notebooks na ordem:
    1. 01_modelagem_e_insercao_cassandra.ipynb
    2. 02_crud_cassandra.ipynb

---

## O que esta incluso

### Caderno 01 - Modelagem e Insercao
* Conexao com Cassandra.
* Criacao do keyspace.
* Criacao da tabela emprestimos.
* Insercao de 30 registros simulados.
* Explicacao de modelagem orientada a consultas (partition key e clustering key).

### Caderno 02 - CRUD
* Insercao de novos emprestimos.
* Consulta de emprestimos por cliente_id.
* Atualizacao de status.
* Exclusao de emprestimos.
* Boas praticas de uso do Cassandra.

---

## Observacoes
* Cassandra e um banco NoSQL orientado a consultas.
* A modelagem foi feita para otimizar consultas por cliente_id.
* A escolha correta de partition key e clustering key impacta diretamente a performance.

---
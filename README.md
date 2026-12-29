# Américo Vilefort

**Engenharia de Dados** · AWS · Apache Iceberg & Lakehouse · Python, PySpark & SQL

Estagiário em Engenharia e Análise de Dados na Radio Memory · Graduando em Sistemas de Informação pela UFVJM (conclusão em julho de 2027) · Belo Horizonte, MG

[LinkedIn](https://www.linkedin.com/in/americo-vilefort/) · [E-mail](mailto:americolucas2000@gmail.com)

---

Desenvolvo e mantenho pipelines de dados que rodam em produção todos os dias na AWS: ETL serverless com AWS Lambda, processamento em lote com AWS Glue e um lakehouse em Apache Iceberg sobre o Amazon S3, consultado pelo Amazon Athena.

Trato pipeline de dados como software: código orientado a objetos, testes automatizados, versionamento com Git, validação da qualidade dos dados após cada carga e plano de rollback antes de cada publicação.

## Resultados

Na Radio Memory (o código é da empresa e fica em repositórios privados):

- **Carga completa do lakehouse 2,7 vezes mais rápida.** Numa AWS Lambda, a carga levava 797 s, perto do limite de 900 s, e uma das tabelas falhava por tempo esgotado no catálogo do AWS Glue. Com a gravação das tabelas em paralelo e novas tentativas com espera crescente, ela passou a 293 s, sem nenhuma linha duplicada.
- **Carga histórica 3,3 vezes mais rápida.** Um mês de dados de um cliente com 3,6 milhões de documentos levava 13 min, 85% do tempo numa única consulta ao MySQL. Com leituras pela chave primária e o cruzamento dos dados na memória, o mês passou a 4 min, com o mesmo resultado da consulta antiga.
- **Geolocalização mais precisa na carga diária.** Pus em produção a geolocalização dos endereços pela base CNEFE, do IBGE. Numa amostra de 150 endereços, ela achou o número exato em 50% deles, contra 17% do Nominatim (OpenStreetMap), com erro mediano de 79 m, contra 252 m.

No TCC, com os dados abertos do CNPJ:

- **DuckDB com Parquet contra PostgreSQL, com a mesma memória e o mesmo paralelismo.** A quente, as 25 consultas de um painel somaram 4,9 s no DuckDB e 27,6 s no PostgreSQL. A frio, somaram 6,0 s e 69,8 s. Os dados ocuparam 0,39 GB no DuckDB e 1,64 GB no PostgreSQL. O PostgreSQL foi mais rápido em 6 consultas a quente, as buscas pontuais e as listas com filtros muito seletivos, graças aos índices.

## Projetos em destaque

| Projeto | O que é | Tecnologias |
| --- | --- | --- |
| [duckdb-parquet-vs-postgresql](https://github.com/AmericoLV/duckdb-parquet-vs-postgresql) | TCC: benchmark do DuckDB lendo Apache Parquet contra o PostgreSQL como camada de dados para BI, com os dados abertos do CNPJ (11,5 milhões de linhas), a mesma memória e o mesmo paralelismo nos dois bancos, e testes automáticos no GitHub Actions | Python, SQL, PostgreSQL, DuckDB, Parquet e GitHub Actions |
| [Energias-em-Batalha](https://github.com/AmericoLV/Energias-em-Batalha) | Jogo de cartas educativo sobre consumo consciente de energia, com oponente controlado por IA. Projeto final de Engenharia de Software I | C# e Unity |
| [Oficina-MTS](https://github.com/AmericoLV/Oficina-MTS) | Sistema de console para a gestão de uma oficina mecânica, com os dados em JSON. Projeto de Programação Orientada a Objetos | Java, Maven e Gson |
| [Trabalho-redes-2](https://github.com/AmericoLV/Trabalho-redes-2) | Programas cliente-servidor com sockets TCP e UDP: mensagens, eco, chat e servidor de hora. Disciplina Redes de Computadores II | Python |

## Tecnologias

| Área | Ferramentas |
| --- | --- |
| Linguagens | Python (pandas, PyArrow, PySpark e AWS SDK for pandas) e SQL |
| AWS | Lambda, Glue, Athena, S3, CloudWatch, QuickSight e DynamoDB |
| Engenharia de dados | Apache Iceberg, Apache Parquet, arquitetura lakehouse, ETL, cargas incrementais com MERGE, qualidade de dados e modelagem de dados |
| Bancos de dados | PostgreSQL, DuckDB, MySQL e SQL Server |
| Ferramentas e práticas | Git, GitHub, GitHub Actions, Power BI, testes automatizados (TDD), Scrum e Kanban |
| Outros | C#, Java, JavaScript e Unity |

## In English

Data engineering and analytics intern at Radio Memory and Information Systems student at UFVJM, Brazil (graduating in July 2027). I build and maintain data pipelines that run in production every day on AWS: serverless ETL with AWS Lambda, batch jobs with AWS Glue and an Apache Iceberg lakehouse on Amazon S3, queried with Amazon Athena. Recent results include a full lakehouse load cut from 797 s to 293 s, a historical load cut from 13 to 4 minutes per month of data, and address geocoding with Brazil's CNEFE census data that finds the exact street number for 50% of addresses, against 17% for Nominatim. My undergraduate thesis benchmarks DuckDB on Parquet against PostgreSQL as the data layer for BI dashboards.



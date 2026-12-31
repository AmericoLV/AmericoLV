# Américo Vilefort

**Engenharia de Dados** · AWS · Apache Iceberg & Lakehouse · Python, PySpark & SQL

Estagiário em Engenharia e Análise de Dados na Radio Memory · Graduando em Sistemas de Informação pela UFVJM (conclusão em julho de 2027) · Belo Horizonte, MG

[LinkedIn](https://www.linkedin.com/in/americo-vilefort/) · [E-mail](mailto:americolucas2000@gmail.com)

---

Desenvolvo e mantenho pipelines de dados que rodam em produção todos os dias na AWS: ETL serverless com AWS Lambda, processamento em lote com AWS Glue e um lakehouse em Apache Iceberg sobre o Amazon S3, consultado pelo Amazon Athena. No dia a dia, isso inclui cargas incrementais e históricas com MERGE, ajustes de desempenho para cada carga terminar dentro do tempo da AWS Lambda e geolocalização de endereços com dados abertos do IBGE.

Trato pipeline de dados como software: código orientado a objetos, testes automatizados, versionamento com Git, validação da qualidade dos dados após cada carga e plano de rollback antes de cada publicação.

## TCC

Comparei o DuckDB lendo Apache Parquet com o PostgreSQL nos dados abertos do CNPJ, com a mesma memória e o mesmo paralelismo nos dois bancos. A quente, as 25 consultas de um painel somaram 4,9 s no DuckDB e 27,6 s no PostgreSQL. A frio, somaram 6,0 s e 69,8 s. Os dados ocuparam 0,39 GB no DuckDB e 1,64 GB no PostgreSQL. O PostgreSQL foi mais rápido em 6 consultas a quente, as buscas pontuais e as listas com filtros muito seletivos, graças aos índices.

## Projetos em destaque

| Projeto | O que é | Tecnologias |
| --- | --- | --- |
| [duckdb-parquet-vs-postgresql](https://github.com/AmericoLV/duckdb-parquet-vs-postgresql) | TCC: benchmark do DuckDB lendo Apache Parquet contra o PostgreSQL como camada de dados para BI, com os dados abertos do CNPJ (11,5 milhões de linhas), a mesma memória e o mesmo paralelismo nos dois bancos, e testes automáticos no GitHub Actions | Python, SQL, PostgreSQL, DuckDB, Parquet e GitHub Actions |
| [observatorio-dados-abertos](https://github.com/AmericoLV/observatorio-dados-abertos) | Confere todo dia 7 portais públicos de dados abertos, com cerca de 5.700 conjuntos: se estão atualizados, no ar, abertos e documentados. Lakehouse em Apache Iceberg com histórico (SCD tipo 2), coleta diária no GitHub Actions e [painel público](https://americolv.github.io/observatorio-dados-abertos/), a custo zero | Python, Apache Iceberg (PyIceberg), DuckDB, SQL e GitHub Actions |
| [Energias-em-Batalha](https://github.com/AmericoLV/Energias-em-Batalha) | Jogo de cartas educativo sobre consumo consciente de energia, com oponente controlado por IA. Projeto final de Engenharia de Software I | C# e Unity |
| [Oficina-MTS](https://github.com/AmericoLV/Oficina-MTS) | Sistema de console para a gestão de uma oficina mecânica, com os dados em JSON. Projeto de Programação Orientada a Objetos | Java, Maven e Gson |
| [Trabalho-redes-2](https://github.com/AmericoLV/Trabalho-redes-2) | Programas cliente-servidor com sockets TCP e UDP: mensagens, eco, chat e servidor de hora. Disciplina Redes de Computadores II | Python |

## Tecnologias

| Área | Ferramentas |
| --- | --- |
| Linguagens | Python (pandas, PyArrow, PySpark e AWS SDK for pandas) e SQL |
| AWS | Lambda, Glue, Athena, S3, CloudWatch, API Gateway, QuickSight e DynamoDB |
| Engenharia de dados | Apache Iceberg, Apache Parquet, arquitetura lakehouse, ETL, cargas incrementais com MERGE, qualidade de dados e modelagem de dados |
| Bancos de dados | PostgreSQL, DuckDB, MySQL e SQL Server |
| Ferramentas e práticas | Git, GitHub, GitHub Actions, Power BI, testes automatizados (TDD), Scrum e Kanban |
| Outros | C#, Java, JavaScript, Unity, TypeScript e React |

## In English

Data engineering and analytics intern at Radio Memory and Information Systems student at UFVJM, Brazil (graduating in July 2027). I build and maintain data pipelines that run in production every day on AWS: serverless ETL with AWS Lambda, batch jobs with AWS Glue and an Apache Iceberg lakehouse on Amazon S3, queried with Amazon Athena. Day to day, this includes incremental and historical loads with MERGE, performance tuning so that each load finishes within the AWS Lambda time limit, and address geocoding with open data from IBGE, Brazil's national statistics institute. My undergraduate thesis benchmarks DuckDB on Parquet against PostgreSQL as the data layer for BI dashboards.



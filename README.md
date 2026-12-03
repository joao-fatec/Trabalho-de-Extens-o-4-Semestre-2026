# Trabalho-de-Extens-o-4-Semestre-2026

Monitoramento Estatístico de Dados Ambientais – Sistema Alto Tietê

Sobre o projeto

Este projeto de extensão tem como objetivo desenvolver um MVP (Produto Mínimo Viável) para consulta e análise de dados ambientais relacionados ao Sistema Alto Tietê, utilizando dados de precipitação pluviométrica e volume útil dos reservatórios.

A SABESP foi utilizada como organização de referência, relacionando o projeto ao ODS 6 – Água Potável e Saneamento, que busca garantir a disponibilidade e a gestão sustentável da água.

O sistema permite armazenar dados em um banco de dados relacional, executar consultas SQL e visualizar os resultados por meio de uma interface gráfica desenvolvida em Java.

Objetivos

- Armazenar dados ambientais em um banco de dados SQL.
- Realizar consultas para obter indicadores de precipitação e volume útil.
- Desenvolver uma interface gráfica para executar consultas e visualizar resultados.
- Aplicar conceitos de estatística descritiva, correlação e regressão linear.
- Contribuir para o acompanhamento dos recursos hídricos e a gestão sustentável da água.

Tecnologias utilizadas

- Java: desenvolvimento da aplicação.
- Java Swing (JFrame): construção da interface gráfica.
- MySQL: gerenciamento do banco de dados.
- SQL: criação da tabela e realização das consultas.
- NetBeans: ambiente de desenvolvimento.
- Excel/Planilhas: organização e análise estatística dos dados.

Banco de dados

Foi criada a tabela "alto_tiete_ods6", contendo os seguintes campos:

Campo| Tipo| Descrição
"data"| DATE| Data do registro
"chuva_mm"| DECIMAL(10,2)| Precipitação em milímetros
"volume_util_percentual"| DECIMAL(10,5)| Volume útil do reservatório em percentual

O conjunto de dados contempla 32 registros diários, referentes ao período de 10/08/2026 a 10/09/2026.

Funcionalidades

- Execução de consultas SQL utilizando comandos SELECT.
- Consulta da precipitação acumulada.
- Cálculo da média diária de precipitação.
- Cálculo da média do volume útil dos reservatórios.
- Identificação dos valores mínimo e máximo do volume útil.
- Seleção de dias com precipitação superior a 10 mm.
- Exibição dos resultados em formato de tabela na interface gráfica.

Resultados estatísticos

Os principais resultados obtidos durante a análise foram:

Indicador| Resultado
Precipitação acumulada| 126,08 mm
Precipitação média diária| 3,94 mm
Volume útil médio| Aproximadamente 43,77%
Volume útil mínimo| 42,40890%
Volume útil máximo| 45,57445%
Correlação| -0,2401

A correlação encontrada indica uma associação linear negativa fraca entre a precipitação e o volume útil dos reservatórios no período analisado.

Interface do sistema

A aplicação possui uma interface gráfica desenvolvida em Java Swing, permitindo que o usuário insira consultas SQL e visualize os resultados em uma tabela.

A interface conta com um campo para inserir os comandos SELECT e um botão Buscar, responsável por executar a consulta e apresentar os dados retornados pelo banco de dados.

Organização do repositório

Os materiais do projeto estão organizados da seguinte forma:

- Código-fonte da aplicação Java.
- Script SQL para criação e preenchimento da tabela.
- Planilha com as análises estatísticas.
- Relatório do projeto de extensão.
- Capturas de tela da aplicação.

ODS 6 – Água Potável e Saneamento

O projeto está relacionado às metas 6.4 e 6.5 dos Objetivos de Desenvolvimento Sustentável da ONU, que abordam o uso eficiente da água e a gestão integrada dos recursos hídricos.

A proposta busca contribuir para o acompanhamento de indicadores ambientais e incentivar o uso de dados para apoiar decisões relacionadas à gestão da água.

Equipe

Projeto desenvolvido pelos alunos do 4º semestre do curso de Informática para Negócios – Fatec São Bernardo do Campo.

Organização de referência

SABESP – Companhia de Saneamento Básico do Estado de São Paulo.

---

Projeto de Extensão – 2026
Monitoramento Estatístico de Dados Ambientais – Sistema Alto Tietê

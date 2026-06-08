# Projeto de Monitoramento Climático - Região Metropolitana do Recife (PE)

Projeto de extensão desenvolvido com o objetivo de analisar dados climáticos históricos da Região Metropolitana do Recife (PE), utilizando dados públicos do INMET e ferramentas de Ciência de Dados em Python.

Este projeto foi desenvolvido como atividade extensionista do curso de Ciência de Dados, com foco na democratização do acesso à informação climática para moradores do bairro de Candeias, em Jaboatão dos Guararapes (PE).

O foco do projeto é transformar dados meteorológicos em informações acessíveis para a população, auxiliando na compreensão de padrões climáticos, eventos extremos e possíveis impactos urbanos relacionados ao clima.

---

## Objetivos do projeto

 - Coletar e tratar dados meteorológicos históricos;

 - Analisar padrões climáticos ao longo do tempo;

 - Identificar sazonalidade e eventos extremos;

 - Produzir visualizações simples e acessíveis;

 - Desenvolver boletins informativos em linguagem clara;

 - Disponibilizar análises e códigos em repositório público no GitHub.

---

## Variáveis analisadas

 - Precipitação diária

 - Temperatura máxima diária

 - Temperatura mínima diária

 - Umidade relativa do ar


 ---


 ## Fonte dos dados


Os dados meteorológicos utilizados foram obtidos por meio do Banco de Dados Meteorológicos para Ensino e Pesquisa (BDMEP), disponibilizado pelo Instituto Nacional de Meteorologia (INMET).


 ---


 ## Tecnologias utilizadas

 - Python

 - Numpy

 - Matplotlib

 - Google Colab

 - GitHub

 ---

 ## Estrutura do projeto

```text

dados/
│
├── rec_conv_1996_2020.csv
│
outputs/
├── cards_informativos/
├── Chuva/
├── Temperatura/
│
scripts/
├── Analise_precipitacao.ipynb
├── Analise_temperatura.ipynb
├── Analise_umidade.ipynb
└── Preparacao_e_limpeza.ipynb


```

 ---

 ## Etapas já realizadas

 - Leitura e tratamento dos dados meteorológicos;

 - Remoção de colunas inconsistentes;

 - Conversão e padronização de datas;

 - Verificação e tratamento de dados faltantes;

 - Estatística descritiva inicial;

 - Análise climatológica da precipitação;

 - Análise de temperatura máxima e mínima;

 - Análise de umidade relativa;

 - Identificação de anos mais chuvosos;

 - Produção de gráficos climáticos;

 - Desenvolvimento de boletins informativos acessíveis.



 ---

 ## Análises desenvolvidas


 ### Precipitação

 - Média mensal climatológica;

 - Acumulado anual de precipitação;

 - Identificação de eventos extremos de chuva;

 - Identificação dos anos mais chuvosos da série histórica.


 ### Temperatura

 - Média anual de temperatura máxima;

 - Média anual de temperatura mínima;

 - Identificação de períodos mais quentes.


 ### Umidade relativa

 - Média mensal da umidade relativa do ar;

 - Avaliação da variabilidade ao longo da série histórica.


 ---

## Principais resultados

- Identificação dos meses mais chuvosos da série histórica analisada;
- Identificação dos anos com maiores acumulados de precipitação;
- Caracterização do comportamento sazonal da temperatura;
- Produção de gráficos e materiais informativos voltados ao público não técnico;
- Criação do perfil @clima.candeias para divulgação dos resultados.

---

 ## Objetivo extensionista


O projeto busca aproximar informações climáticas da população por meio de gráficos, boletins e conteúdos em linguagem acessível, contribuindo para conscientização sobre eventos extremos, períodos chuvosos e impactos climáticos urbanos.


 ---

## Possíveis expansões futuras

- Atualização periódica dos boletins climáticos;
- Inclusão de dados mais recentes;
- Integração com dados de previsão meteorológica;
- Ampliação das análises para outros bairros da Região Metropolitana do Recife.

 ---

 ## Status do projeto

Projeto concluído como atividade extensionista do curso de Ciência de Dados. As análises, visualizações e materiais informativos foram desenvolvidos e disponibilizados para acesso público por meio do perfil [@clima.candeias](https://www.instagram.com/clima.candeias/) no Instagram.

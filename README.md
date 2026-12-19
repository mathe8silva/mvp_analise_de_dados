# MVP — Análise de Dados e Boas Práticas

## Evolução e distribuição territorial dos projetos financiados pelo FNDCT entre 1999 e 2025

**Autor:** Matheus Silva de Araujo Rodrigues  
**Disciplina:** Análise de Dados e Boas Práticas  
**Período analisado:** janeiro de 1999 a junho de 2025

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mathe8silva/mvp_analise_de_dados/blob/main/Matheus_Rodrigues_An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas_(40530010055_20260_02).ipynb)

## 1. Contextualização e objetivo

Este projeto analisa a evolução e a distribuição territorial dos financiamentos do Fundo Nacional de Desenvolvimento Científico e Tecnológico (FNDCT), considerando a quantidade de projetos e os valores contratados.

O trabalho possui caráter exploratório e descritivo e contempla as regiões brasileiras, as unidades federativas, as modalidades reembolsável e não reembolsável e as agências responsáveis pelos projetos (CNPq e Finep). Não são desenvolvidos modelos preditivos nem testadas relações de causalidade.

## 2. Perguntas de pesquisa

- **H1:** Como evoluíram a quantidade de projetos financiados e os valores contratados?
- **H2:** Como os projetos e os valores contratados se distribuem entre as regiões brasileiras e como essa distribuição mudou ao longo do tempo?
- **H3:** Como os financiamentos se distribuem entre as unidades federativas de cada região?
- **H4:** Quais diferenças existem na evolução e na distribuição territorial dos financiamentos reembolsáveis e não reembolsáveis?
- **H5:** Como os projetos e os valores contratados se distribuem entre as agências responsáveis ao longo do período?

## 3. Bases de dados

| Base | Fonte original | Arquivo | Data de obtenção |
|---|---|---|---|
| Projetos financiados pelo FNDCT | [MCTI — SIGCTI](https://www.gov.br/mcti/pt-br/acesso-a-informacao/dados-abertos/dados-abertos/paginas/SIGCTI) | [Base FNDCT (XLSX)](fndct_metadados_projetos_fndct_ate_jun_2025.xlsx) | 26/11/2026 |
| IPCA — variação mensal | [IBGE — séries históricas do IPCA](https://www.ibge.gov.br/estatisticas/economicas/precos-e-custos/9256-indice-nacional-de-precos-ao-consumidor-amplo.html) | [Base IPCA (CSV)](ipca_mensal.csv) | 28/11/2026 |

A base do FNDCT contém 121.572 registros e 20 atributos originais. Cada registro representa um projeto identificado no âmbito da agência responsável. Foi selecionada a aba **Projetos** do arquivo XLSX.

A série do IPCA abrange originalmente julho de 1994 a outubro de 2026. Para a correção monetária, foi utilizado o intervalo de janeiro de 1999 a junho de 2025.

Os dados são de acesso público, com a identificação das fontes originais preservada. Os arquivos são carregados diretamente pelas URLs do GitHub dentro do notebook.

## 4. Metodologia

O notebook está organizado nas seguintes etapas:

1. Definição do problema e das perguntas de pesquisa.
2. Identificação das fontes e elaboração do dicionário de dados.
3. Configuração do ambiente e carregamento das bases.
4. Análise exploratória, diagnóstico de qualidade, estatísticas descritivas e visualizações.
5. Pré-processamento, validação da base preparada e análise dos dados transformados.
6. Respostas às perguntas, conclusão, limitações e próximos passos.
7. Referências bibliográficas e checklist de entrega.

### Decisões de pré-processamento

| Decisão | Procedimento |
|---|---|
| D1 | Correção dos valores contratados pelo IPCA, com referência em junho de 2025. |
| D2 | Classificação territorial dos projetos por região, com identificação separada dos registros do exterior. |
| D3 | Comparação de critérios de identificação de possíveis outliers pelo intervalo interquartil (IQR), considerando valores nominais e reais, na base geral e por modalidade. |
| D4 | Verificação da consistência dos valores financeiros e sinalização dos registros identificados, sem alteração dos valores originais. |

A base preparada mantém os 121.572 registros e os 20 atributos originais, com a criação de 11 novos atributos. O notebook apresenta as verificações de integridade e a documentação dessas variáveis.

## 5. Tecnologias e dependências

Versões registradas no ambiente de execução do notebook:

| Tecnologia | Versão |
|---|---|
| Python | 3.13.18 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |
| openpyxl | 3.1.5 |

O projeto foi desenvolvido no Google Colab. As versões instaladas podem ser conferidas na seção 3 do notebook.

## 6. Estrutura do repositório

```text
mvp_analise_de_dados/
├── README.md
├── Matheus_Rodrigues_Análise_de_Dados_e_Boas_Práticas_(40530010055_20260_02).ipynb
├── fndct_metadados_projetos_fndct_ate_jun_2025.xlsx
└── ipca_mensal.csv
```

## 7. Como executar o projeto

1. Abra o notebook pelo botão **Abrir no Google Colab**, no início deste README.
2. Conecte-se a um ambiente de execução do Colab.
3. No menu **Ambiente de execução**, execute todas as células na ordem apresentada.
4. O carregamento dos datasets será realizado automaticamente a partir das URLs do repositório.
5. Ao final, confira as saídas, as figuras, as verificações de integridade e o checklist de entrega.

Não é necessário baixar manualmente os arquivos de dados. Caso alguma dependência não esteja disponível no ambiente, instale-a antes de repetir a execução.

## 8. Limitações da análise

- Os dados de 2025 contemplam apenas o primeiro semestre.
- Os valores contratados não correspondem necessariamente à execução orçamentária anual ou aos valores desembolsados pelo FNDCT.
- A correção monetária pelo IPCA considera a inflação ao consumidor, não os custos específicos das atividades de pesquisa.
- A localização registrada dos projetos não representa necessariamente toda a abrangência territorial de seus benefícios.
- A análise é descritiva e não permite estabelecer relações de causalidade.

## 9. Referências e transparência

As referências bibliográficas completas, os dicionários de dados, as interpretações das figuras, as respostas às perguntas de pesquisa e a declaração de utilização de inteligência artificial constam no notebook.

**Repositório:** [github.com/mathe8silva/mvp_analise_de_dados](https://github.com/mathe8silva/mvp_analise_de_dados)

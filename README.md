# ConnectaTel | Customer Segmentation & Statistical Analysis

## 1. Sobre o projeto

Este projeto apresenta uma análise exploratória e estatística de dados de uma empresa de telecomunicações, a ConnectaTel, com uma carteira de 4.000 clientes.

O objetivo é identificar padrões de consumo, avaliar a qualidade dos dados, detectar valores extremos, segmentar os consumidores e desenvolver recomendações estratégicas fundamentadas em evidências.

Projeto acadêmico desenvolvido durante o MBA em Análise de Dados com Inteligência Artificial | Sirius University e TripleTen.

## 2. Objetivos

- Avaliar e melhorar a qualidade dos dados.
- Identificar inconsistências, valores ausentes e sentinels.
- Analisar o comportamento de consumo dos clientes.
- Comparar os planos Básico e Premium.
- Identificar valores extremos utilizando o método IQR.
- Segmentar os clientes por idade e nível de utilização.
- Desenvolver recomendações estratégicas para stakeholders.

## 3. Datasets utilizados

O projeto utiliza três conjuntos de dados disponibilizados pela plataforma educacional:

| Dataset | Descrição |
|---|---|
| plans.csv | Informações sobre os planos oferecidos pela ConnectaTel. |
| users_brasil.csv | Informações cadastrais e demográficas dos clientes. |
| usage.csv | Registros de utilização dos serviços de chamadas e mensagens. |

Os dados foram integrados para construir um perfil consolidado de cada cliente.

## 4. Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## 5. Metodologia

A análise foi desenvolvida nas seguintes etapas:

1. Carregamento e exploração inicial dos dados.
2. Avaliação da qualidade e consistência dos registros.
3. Tratamento de valores ausentes, sentinels e inconsistências.
4. Agregação e integração dos datasets.
5. Análise estatística descritiva.
6. Visualização das distribuições de consumo.
7. Identificação de outliers pelo método IQR.
8. Segmentação dos clientes por idade e intensidade de uso.
9. Elaboração de insights executivos e recomendações comerciais.

## 6. Principais resultados

### Segmentação por nível de uso

| Segmento | Clientes | Percentual |
|---|---:|---:|
| Uso médio | 2.943 | 73,58% |
| Baixo uso | 778 | 19,45% |
| Alto uso | 278 | 6,95% |
| Sem dados | 1 | 0,025% |

### Segmentação por idade

| Segmento | Clientes | Percentual |
|---|---:|---:|
| Adultos | 2.018 | 50,45% |
| Idosos | 1.222 | 30,55% |
| Jovens | 760 | 19,00% |

### Principais insights

- O uso médio representa o principal perfil de consumo da ConnectaTel.
- Os planos Básico e Premium apresentam padrões de utilização semelhantes.
- A idade apresenta pequena diferenciação descritiva dos níveis de consumo.
- Os clientes de alto uso apresentam potencial para ofertas personalizadas.
- Foram identificados valores extremos plausíveis, preservados na análise.

## 7. Recomendações estratégicas

- Priorizar a retenção e fidelização dos clientes de uso médio.
- Avaliar planos flexíveis para consumidores de baixo uso.
- Investigar pacotes adicionais para clientes de alto uso.
- Revisar os diferenciais comerciais dos planos Básico e Premium.
- Implementar processos contínuos de monitoramento da qualidade dos dados.
- Complementar a análise com indicadores financeiros e de satisfação.

## 8. Como executar o projeto

1. Baixe o arquivo `connectatel_analysis.ipynb` deste repositório.
2. Abra o notebook no Jupyter Notebook ou no Google Colab.
3. Certifique-se de que as bibliotecas Python necessárias estejam instaladas.
4. Verifique a disponibilidade dos datasets e os caminhos definidos nas células de carregamento.
5. Execute todas as células sequencialmente, desde a importação dos dados até a análise executiva.

Os datasets são provenientes da plataforma educacional utilizada no projeto. A reprodução depende da disponibilidade e autorização de acesso aos arquivos originais.

## 9. Limitações da análise

A análise é predominantemente exploratória e descritiva. Os resultados não estabelecem relações causais nem comprovam diferenças estatisticamente significativas entre os grupos.

A ausência de indicadores financeiros detalhados limita a avaliação da rentabilidade dos segmentos.

## 10. Conclusão

O projeto demonstra como a análise de dados pode contribuir para a compreensão do comportamento dos consumidores e apoiar decisões estratégicas.

A combinação de qualidade de dados, estatística descritiva, visualização e segmentação permite identificar oportunidades de melhoria comercial e formular recomendações fundamentadas em evidências.

---

**Área:** Data Analytics | Business Intelligence | Customer Segmentation

**Finalidade:** Projeto acadêmico e portfólio profissional.

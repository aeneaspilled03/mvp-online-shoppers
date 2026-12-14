# MVP — Análise de Dados e Boas Práticas: intenção de compra em e-commerce

Análise exploratória e pré-processamento do *Online Shoppers Purchasing Intention Dataset* (UCI), para entender o que diferencia as sessões de navegação que terminam em compra e preparar os dados para uma futura classificação binária do alvo `Revenue`. Nenhum modelo é treinado.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `MVP_Online_Shoppers.ipynb` | Notebook do MVP (relatório com código, resultados, decisões e conclusões) |
| `data/online_shoppers_intention.csv` | Cópia fiel do CSV original da UCI (12.330 linhas × 18 colunas) |
| `requirements.txt` | Dependências e versões testadas |

## Perguntas investigadas

- **H1:** sessões com `PageValues > 0` compram mais, e a taxa cresce com `PageValues`.
- **H2:** a taxa de compra varia entre os meses e é maior perto de datas comemorativas (`SpecialDay`).
- **H3:** novos visitantes e recorrentes compram em taxas diferentes, e compradores têm mais engajamento com páginas de produto.

## Decisões de pré-processamento

| Decisão | Escolha |
|---|---|
| D1 — Duplicatas exatas (125 linhas) | Mantidas, após comparar com a remoção |
| D2 — Assimetria e valores extremos | Mantidos e transformados com `log1p`, após comparar com a remoção por IQR |
| D3 — Rótulos e tipos | `June` → `Jun`; códigos como categorias; booleanos como 0/1 |
| D4 — Divisão e codificação | Divisão estratificada 80/20 (`random_state = 42`); categorias raras (< 1% do treino) agrupadas, one-hot e padronização ajustados só no treino |

## Como executar

1. Abra o notebook no Google Colab (link no cabeçalho do notebook) ou clique em **Arquivo → Abrir notebook → GitHub** e cole a URL deste repositório.
2. Execute **Ambiente de execução → Executar tudo**. Nenhuma instalação, upload ou credencial é necessária: os dados são lidos pela URL *raw* deste repositório e, se ela estiver indisponível, diretamente da UCI.

A execução completa leva menos de um minuto. Foi testada com Python 3.12 em dois conjuntos de versões: pandas 2.2 / scikit-learn 1.6 (semelhante ao Colab) e pandas 3.1 / scikit-learn 1.9.

## Fonte e licença dos dados

Sakar, C. O.; Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository. <https://doi.org/10.24432/C5F88Q>. Licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

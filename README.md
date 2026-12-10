## Trabalho-IMECD
Início da apresentação de Introdução à Modelagem Econômica e Ciência de Dados (ainda não finalizado)
# Dependência espacial e determinantes da segurança alimentar e nutricional nos municípios de Goiás

Código do artigo *Dependência espacial e determinantes da segurança alimentar e nutricional nos municípios de Goiás* (Miguel Miranda Costa, Universidade Federal de Juiz de Fora). O notebook roda toda a análise: monta os índices de segurança alimentar e nutricional (SAN) dos 246 municípios goianos, mede a dependência espacial, estima modelos espaciais e testa a robustez e a capacidade de previsão. Ele gera todas as tabelas e figuras do artigo.

## Pergunta e hipóteses

Os índices municipais de SAN em Goiás têm dependência espacial? E, levando essa dependência em conta, as condições socioeconômicas do município e dos vizinhos se associam ao índice de consumo na direção prevista pela literatura?

- **H1.** Os índices de SAN (geral e das quatro dimensões) têm autocorrelação espacial positiva.
- **H2.** No modelo espacial de Durbin (SDM) do índice de consumo, o efeito total é positivo para renda per capita, cobertura do PSF, água e esgoto da rede, e negativo para o índice de Gini e para a parcela da população com menos de quatro anos de estudo.

## Principais resultados

| Hipótese | Resultado |
|---|---|
| H1 | Apoiada nos cinco índices com 10 vizinhos (I de Moran entre 0,078 e 0,262; p ajustado por Holm = 0,005). No consumo, o resultado depende da vizinhança: não é significativo com 5 vizinhos nem com contiguidade. |
| H2 | Não apoiada. Nenhum efeito total é significativo após a correção de Holm nos 18 testes. O efeito da escolaridade (p = 0,012) passa a p = 0,222. |
| Previsão | Nenhum modelo prevê o índice de consumo melhor que a média simples fora da amostra. |

## Como rodar

### No Google Colab (recomendado)

1. Abra `analise_SAN_Goias_com_SDM_etapa3.ipynb` no Colab.
2. Execute todas as células (*Ambiente de execução › Executar tudo*).
3. Quando o notebook pedir, envie a planilha `INPUT_DETALHADO_1.xlsx`.

O notebook instala sozinho o que faltar e roda do início ao fim sem outra intervenção.

### No computador

Coloque `INPUT_DETALHADO_1.xlsx` na mesma pasta do notebook e rode:

```bash
pip install pandas geopandas libpysal esda spreg matplotlib scipy shapely openpyxl requests jupyter
jupyter notebook analise_SAN_Goias_com_SDM_etapa3.ipynb
```

Versões testadas: Python 3.13, pandas 3.0, geopandas 1.2, libpysal 4.15, esda 2.10, spreg 1.9, matplotlib 3.11, scipy 1.18.

A malha municipal é baixada da API do IBGE ou, se ela não responder, da cópia das malhas do IBGE no repositório [geodata-br](https://github.com/tbrugz/geodata-br). Por isso é preciso acesso à internet.

## Dados

A base é a planilha compilada por Guimarães (2025), com 25 indicadores pontuados em 0, 5 ou 10 e agrupados em quatro dimensões: disponibilidade, acesso, consumo e utilização. Os dados são agregados por município e não contêm informações pessoais.

A planilha está neste repositório como `INPUT_DETALHADO_1.xlsx`, com quatro abas: `Dados` (indicadores e pontuações por município), `Indicadores` (lista dos 25 indicadores), `Fontes` (origem de cada dado) e `Página1`. O notebook lê o arquivo por esse nome; se ele for renomeado, ajuste a variável `ARQUIVO` na seção 2.1.


## Estrutura do notebook

O notebook segue a estrutura IMRaD do artigo, e cada etapa do código é comentada.

| Seção | Conteúdo |
|---|---|
| 1 Introdução | Pergunta, hipóteses e revisão de literatura |
| 2.1 a 2.4 | Configurações, leitura dos dados, índices e classes, malha municipal |
| 2.5 a 2.9 | Métodos; os parâmetros do modelo (Y, X, sinais esperados, vizinhanças e desenho da validação) ficam em 2.7 |
| 3.1 | Verificação de consistência da base |
| 3.2 a 3.4 | Estatística descritiva, gráficos e mapas por mesorregião |
| 3.5 | Escolha da vizinhança, I de Moran com Holm e LISA (H1) |
| 3.6 e 3.7 | Testes LM, MQO, SLX, SAR, SEM e SDM; testes LR; efeitos diretos, indiretos e totais com Holm (H2) |
| 3.8 | Robustez com 5 e 15 vizinhos e contiguidade rainha |
| 3.9 | Validação fora da amostra, aleatória e por mesorregião |
| 3.10 | Síntese das hipóteses e exportação dos resultados |
| 4 | Discussão, declaração de uso de IA e referências |

## Saídas

- `resultados_SAN_Goias.xlsx`: todas as tabelas, uma por aba (índices, classes, testes de Moran, modelos, efeitos, robustez, validação).
- `resultados_SAN_GO.zip`: as figuras em PNG. As figuras do artigo são `G3_medias_indices.png` (Figura 1), `M1_indice_geral.png` (Figura 2), `M3_dimensoes_classe.png` (Figura 3) e `M7_LISA_geral.png` (Figura 4).

## Reprodutibilidade

- As sementes aleatórias são fixas nas permutações (999), nas simulações dos efeitos (1.000 sorteios) e nas divisões da validação cruzada.
- O procedimento de Holm tem um teste automático com um exemplo calculado à mão.
- Os parâmetros do estudo ficam reunidos nas seções 2.1 e 2.7.

## Uso de inteligência artificial

O código e os comentários foram escritos com o auxílio do Claude (Anthropic) e revisados pelo autor. Nenhum dado ou resultado foi gerado por IA: todos os números vêm da execução deste notebook. A declaração completa está no draft do artigo.

## Referência dos dados

GUIMARÃES, Paulo José Paiva. **Distribuição espacial da insegurança alimentar e nutricional e seus determinantes nos municípios do estado de Goiás**. 2025. Dissertação (Mestrado em Economia) – Universidade Federal de Goiás, Goiânia, 2025.


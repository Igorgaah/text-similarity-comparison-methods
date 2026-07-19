# Comparativo de Técnicas de Similaridade de Texto

## Descrição

Projeto da disciplina ECOM09A (2025.1) que compara quatro técnicas de similaridade textual — TF-IDF/Cosseno, fuzzy matching (TheFuzz), rede Siamese LSTM (MaLSTM) e Sentence-Transformers — aplicadas a deteccao de similaridade entre notebooks de alunos agrupados por atividade.

**Categoria:** NLP · **Complexidade:** Alta

## Objetivo

Avaliar e comparar quantitativamente quatro abordagens distintas de similaridade textual quanto a sua capacidade de identificar notebooks semelhantes submetidos por diferentes grupos de alunos.

## Funcionalidades

- Similaridade de cosseno com vetorizacao TF-IDF (scikit-learn) — técnica de referência
- Fuzzy string matching com TheFuzz
- Rede Siamese LSTM (MaLSTM) treinada em Keras
- Similaridade semantica via sentence-transformers (deep learning com Transformers)
- Geração de tabela comparativa de similaridade por técnica e por par de notebooks

## Tecnologias

- **scikit-learn**
- **sentence-transformers**
- **tensorflow**
- **thefuzz**
- **pandas**
- **seaborn**

## Estrutura do repositório

```
text-similarity-comparison-methods/
├── similaridade_texto.ipynb
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## Dados externos

DataFrame Pandas serializado em Pickle com colunas `atividade` e `corpo` (conteudo dos notebooks avaliados) — arquivo de dados não incluido no repositório por conter material de terceiros.

## Como executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/Igorgaah/text-similarity-comparison-methods.git
   cd text-similarity-comparison-methods
   ```
2. (Opcional, recomendado) Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
3. Instale as dependências (veja seção **Instalação**).
4. Abra o notebook com Jupyter ou Google Colab e execute as células em ordem.

## Instalação

```bash
pip install -r requirements.txt
```

## Exemplo de utilização

Execute as seções na ordem apresentada (Setup -> Carregamento de dados -> Técnica 1 a 4 -> Comparacao final). E necessário fornecer um dataset proprio no mesmo formato (colunas `atividade` e `corpo`).

## Fluxo do projeto

1. Setup e instalação de dependências
2. Carregamento e limpeza dos dados
3. Aplicação das 4 técnicas de similaridade
4. Consolidacao e comparacao dos resultados em tabela

## Resultados

Tabela comparativa da similaridade calculada por cada uma das quatro técnicas para os pares de notebooks avaliados, permitindo identificar concordancia/divergencia entre metodos de similaridade lexical e semantica.

## Melhorias futuras

- Adicionar visualização (heatmap) das matrizes de similaridade
- Incluir metricas de correlação entre as técnicas
- Testar embeddings multilingues adicionais

## Autor

**Igor Rafael Marcelo Morais**
GitHub: [@Igorgaah](https://github.com/Igorgaah)

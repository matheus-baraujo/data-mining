# **Projeto final de PLN: diretrizes e avaliação**

## **Visão geral**

O projeto final é um trabalho em grupo: cada grupo constrói uma aplicação de PLN de ponta a ponta e compara experimentalmente diferentes técnicas e modelos. O grupo escolhe o problema, os dados e as técnicas. O que é fixo é o rigor da comparação.  
Ao final, o grupo deve ser capaz de:

> * Aplicar um conjunto de técnicas de processamento vistas em sala a um problema real  
> * Comparar abordagens de forma justa, com métricas adequadas e os mesmos dados de teste  
> * Explicar por que uma abordagem funcionou melhor que outra, com base em análise de erros  
> * Justificar cada decisão técnica e comunicar os resultados por escrito e oralmente

O desempenho absoluto do melhor modelo não é o foco. Um resultado negativo bem analisado vale tanto quanto um positivo.

## **Grupos e escolha do tema**

Os grupos têm de 3 a 5 integrantes e definem livremente a aplicação e as técnicas, desde que a proposta seja aprovada pelo professor.

> * **Aplicação:** classificação de textos, RAG, extração de tópicos, extração de informação, sumarização, busca semântica ou outra tarefa.  
> * **Dados:** conjunto público ou coletado pelo grupo, com tamanho suficiente para separar treino, validação e teste (ou um conjunto de perguntas de avaliação, no caso de RAG). (pelo menos 300 linhas?)  
> * **Pergunta do projeto:** a proposta deve dizer o que será comparado e por quê. Exemplo: “embeddings densos recuperam melhor que BM25 em documentos jurídicos em português?”  
> * **Escopo:** viável no prazo e com os recursos do grupo. Modelos abertos e camadas gratuitas são suficientes; nenhum grupo precisa pagar por API.

> 

## **O que o projeto deve conter**

Todo projeto, qualquer que seja a aplicação, precisa cobrir os sete componentes abaixo.

| Componente | Mínimo exigido |
| :---- | :---- |
| Dados e análise exploratória | Descrição da origem, tamanho, distribuição de classes ou tipos de documento, exemplos e limitações dos dados |
| Pré-processamento | Pipeline explícito (limpeza, normalização, tokenização, stopwords, lematização ou stemming, conforme o caso), com justificativa de cada etapa e teste do impacto de pelo menos uma delas |
| Representação do texto | Pelo menos duas formas, por exemplo TF-IDF e embeddings contextuais |
| Modelos ou técnicas | Pelo menos duas abordagens comparadas, incluindo um baseline simples |
| Avaliação | Métricas adequadas à tarefa, mesmo conjunto de teste para todas as abordagens, resultados em tabela |
| Análise de erros | Exame de exemplos em que cada abordagem falha e hipóteses para as diferenças |
| Reprodutibilidade | Código executável, sementes fixas, dependências listadas e instruções para refazer os experimentos |

A comparação deve variar um fator por vez sempre que possível. Além da qualidade, vale comparar custo: tempo de treino, tempo de inferência e recursos usados.

## **Exemplos de aplicações e comparações**

A tabela serve de ponto de partida; o grupo pode propor outras aplicações e outras comparações.

| Aplicação | O que comparar | Métricas usuais |
| :---- | :---- | :---- |
| Classificação | TF-IDF \+ regressão logística ou SVM, modelo BERT com fine-tuning, LLM zero-shot e few-shot | Acurácia, F1 macro, matriz de confusão |
| RAG | Estratégias de chunking, BM25 x busca densa x híbrida, modelos de embedding, com e sem reranking, LLMs geradores | Recall@k e MRR na recuperação; fidelidade e correção da resposta |
| Extração de tópicos | LDA, NMF, BERTopic; efeito do pré-processamento e do número de tópicos | Coerência (NPMI, c\_v), diversidade, avaliação qualitativa |
| Extração de informação (NER) | CRF ou spaCy, BERT com fine-tuning, LLM por prompt | Precisão, recall e F1 por tipo de entidade |
| Sumarização | Extrativa (TextRank), abstrativa com modelo seq2seq, LLM por prompt | ROUGE, BERTScore, avaliação humana em amostra |
| Busca semântica | BM25, embeddings estáticos, embeddings contextuais | nDCG, MRR, Recall@k |

## **Entregáveis**

São cinco entregas: proposta, código, relatório, apresentação e declaração de contribuição.

| Entregável | Conteúdo | Formato |
| :---- | :---- | :---- |
| Proposta | Problema, dados, técnicas a comparar, métricas, divisão de tarefas | Notebook .ipynb |
| Código | Pipeline completo, experimentos, README com instruções de execução | Notebook .ipynb |
| Relatório | Introdução, dados, metodologia, experimentos, resultados, análise de erros, conclusões, referências | Notebook .ipynb |

Todos os integrantes participam e devem estar aptos a responder sobre qualquer parte do projeto.

## **Critérios de avaliação**

A nota do grupo soma 40 pontos, e a comparação experimental é o critério de maior peso.

| Critério | O que é observado | Peso |
| :---- | :---- | :---- |
| Problema e dados | Clareza da pergunta, adequação e descrição dos dados | 6 |
| Técnicas de processamento | Uso correto e justificado das técnicas vistas em sala | 8 |
| Comparação experimental | Baseline, comparação justa, métricas adequadas, variação controlada | 10 |
| Análise de resultados e erros | Interpretação, exemplos de falhas, limitações reconhecidas | 8 |
| Código e reprodutibilidade | Estrutura, clareza, experimentos | 8 |

A nota individual parte da nota do grupo e pode ser ajustada conforme a declaração de contribuição e o desempenho nas perguntas.  
Um trabalho excelente se distingue por:

> * Explicar por que os resultados diferem, e não só listar números  
> * Testar o efeito de escolhas de pré-processamento, em vez de aplicá-las por hábito  
> * Discutir custo e benefício: qualidade, tempo e recursos de cada abordagem  
> * Reconhecer limitações dos dados e da avaliação

.

## **Regras**

> * **Dados:** respeitar a licença de uso. Dados pessoais devem ser anonimizados, em conformidade com a LGPD.  
> * **Código e modelos de terceiros:** permitidos, desde que citados. Bibliotecas e modelos pré-treinados são esperados; o trabalho do grupo está na aplicação, na comparação e na análise.  
> * **IA generativa:** permitida como apoio à programação e à revisão do texto, com declaração de uso no relatório. O grupo responde por tudo o que entrega e deve saber explicar cada parte.  
> * **Integridade:** plágio de código ou de texto e fabricação de resultados anulam o trabalho.  
> * **Atrasos:** penalidade na nota.

## **Checklist antes da entrega**

> * ☐ A pergunta do projeto está enunciada na introdução  
> * ☐ O pipeline de pré-processamento está descrito e justificado  
> * ☐ Há um baseline simples e pelo menos duas abordagens comparadas  
> * ☐ Todas as abordagens foram avaliadas no mesmo conjunto de teste  
> * ☐ Os resultados estão em tabela, com as métricas definidas  
> * ☐ A análise de erros traz exemplos concretos  
> * ☐ O uso de IA generativa (quando usada)
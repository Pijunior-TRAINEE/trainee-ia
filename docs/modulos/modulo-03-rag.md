---
titulo: "RAG: Busca e Memória de Longo Prazo"
trilha: "ia"
nivel: "intermediário"
tempo_estimado: "10 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulo 1 e SQL básico"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# RAG: Busca e Memória de Longo Prazo

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Indexar textos em um banco vetorial e buscar por significado, por palavras e pelos dois.
- Medir a qualidade de uma recuperação e usar a medida para escolher o tipo de busca.
- Construir um agente que responde com base no que recuperou, admite quando não encontrou e guarda memória por cliente.

---

## 1. Mapa do conceito

### O que é

**RAG** (*Retrieval-Augmented Generation*) é dar ao modelo uma prova com consulta: antes de responder, o sistema busca os
trechos relevantes e os coloca no prompt. O modelo deixa de depender só do que aprendeu no treino.

A busca por significado usa **embeddings**: cada texto vira uma lista de números, e textos parecidos ficam próximos. É
como um mapa em que "lâmpada para o teto" e "luminária de embutir" são vizinhas, mesmo sem palavras em comum.

```mermaid
flowchart LR
    D[Catálogo] --> E1[Embedding] --> B[(Banco vetorial)]
    P[Pergunta] --> E2[Embedding] --> B
    B --> T[Trechos mais próximos] --> L[Modelo]
    P --> L
    L --> R[Resposta com a fonte]
```

### Por que importa na Pi Júnior

**Agentes de IA** e **chatbots** de clientes precisam responder sobre catálogos, contratos e regras que o modelo não conhece
e que mudam toda semana. A busca por significado também serve sozinha, sem gerar texto: para encontrar fornecedores, agrupar
pedidos parecidos ou achar documentos repetidos.

### Como se conecta com o resto

- **Vem antes:** prompts e saída estruturada (módulo 1).
- **Vem depois:** a busca vira uma ferramenta do agente (módulo 4) e ganha testes de regressão (módulo 6).

### Reconheça em outros projetos

RAG é necessário quando a base é grande ou muda muito. Se tudo cabe no prompt, comece sem ele.

| Projeto | Como o conceito aparece |
|---|---|
| Assistente de conversa (Helper) | A busca compara o pedido com produtos e empresas; o resultado alimenta um ranking, não um texto. |
| Relatório a partir de sites (PiScout) | **Não usa RAG:** são poucas páginas e todas importam, então o texto inteiro vai no prompt. |
| Perguntas sobre um regulamento extenso | RAG clássico: recupera os artigos relevantes e responde citando cada um. |

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Embedding | Vetor de números que representa o significado de um texto. |
| Similaridade de cosseno | Mede o quanto dois vetores apontam para a mesma direção. |
| Busca densa | Compara embeddings; encontra sinônimos e paráfrases. |
| Busca esparsa | Compara palavras, dando mais peso às raras (ex.: BM25); encontra códigos e nomes exatos. |
| Busca híbrida | Executa as duas e junta as listas. |
| RRF | Forma de juntar listas usando a posição de cada item, não a pontuação. |
| Recall@k | Dos itens relevantes, quantos apareceram nos k primeiros. |
| Alucinação | Afirmação que o modelo faz sem apoio nos dados. |

---

## 2. Mínimo para começar

### O essencial

- **O que você indexa define o que encontra:** decidir o texto de cada item (só o nome? nome e descrição?) já é projeto.
- **Consulta e catálogo usam o mesmo modelo de embedding.** Trocou o modelo, reindexe tudo.
- **A pontuação não é porcentagem de certeza:** cada modelo tem a sua escala. Um limite de corte precisa ser medido nos seus dados.
- **A busca vetorial sempre devolve algo,** mesmo quando nada serve. Quem decide "não encontrei" é o seu sistema.
- **Meça a busca antes do texto final:** se o item certo não foi recuperado, nenhum prompt conserta a resposta.
- **Recuperar não é obedecer:** o trecho recuperado é dado. Se contiver uma ordem, ela não deve ser seguida.
- **Memória de longo prazo também é recuperação,** com um cuidado a mais: cada cliente só acessa a própria.

Como ler as métricas. Suponha uma consulta com **2** itens relevantes, em que só um deles aparece entre os 5 primeiros, na posição 2:

| Métrica | Conta | Valor | Pergunta que responde |
|---|---|---|---|
| Recall@5 | 1 de 2 relevantes | 0,50 | Deixei de fora algo que servia? |
| Precisão@5 | 1 de 5 devolvidos | 0,20 | Quanto do que mostrei servia? |
| RR (*reciprocal rank*) | 1 ÷ posição 2 | 0,50 | O primeiro acerto veio cedo? |

A média do RR em todas as consultas é o **MRR**.

### Preparação do ambiente

Este módulo continua o **Balcão**. Copie o `src/` do módulo 1 para a pasta do módulo 3. O modelo de embedding roda na sua máquina, sem chave; a primeira
execução baixa cerca de 220 MB.

```bash
uv init --bare --python 3.12
uv add openai pydantic python-dotenv qdrant-client fastembed
```

Confira com este programa:

```python
from fastembed import TextEmbedding
from qdrant_client import QdrantClient, models

modelo = TextEmbedding("sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2")
textos = ["Cimento para concreto", "Luminária LED de embutir"]

banco = QdrantClient(":memory:")  # use path="qdrant_local" para salvar em disco
banco.create_collection(
    "teste",
    vectors_config=models.VectorParams(size=384, distance=models.Distance.COSINE),
)
banco.upsert(
    "teste",
    [
        models.PointStruct(id=i, vector=v.tolist(), payload={"texto": t})
        for i, (t, v) in enumerate(zip(textos, modelo.embed(textos)))
    ],
)

consulta = next(modelo.query_embed("lâmpada para o teto do escritório")).tolist()
for ponto in banco.query_points("teste", query=consulta, limit=2).points:
    print(round(ponto.score, 3), ponto.payload["texto"])
```

Resultado esperado: a luminária aparece em primeiro, embora não tenha nenhuma palavra em comum com a consulta. Depois,
troque a consulta por só uma palavra, como "cano", e os textos por outros do catálogo: nem sempre o resultado é o que
você espera, e é por isso que este módulo mede a busca.

### Material de apoio na Pi lib

!!! info "Para usar o Qdrant como servidor"
    O modo local basta para o desafio. Para reproduzir o ambiente de um projeto real, com banco em contêiner, leia
    [Docker Compose](https://pijunior-ufmg.github.io/pi-lib/tools/docker-compose/).

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Pi lib: Docker Compose](https://pijunior-ufmg.github.io/pi-lib/tools/docker-compose/) | guia interno | pt | 15 min | Opcional, para o Qdrant em contêiner. |
| [Qdrant: Local Quickstart](https://qdrant.tech/documentation/quickstart/) | tutorial oficial | en | 20 min | De "Create a collection" a "Add a filter". |
| [Qdrant: Hybrid Queries](https://qdrant.tech/documentation/search/hybrid-queries/) | documentação oficial | en | 20 min | "Hybrid Search" e "Reciprocal Rank Fusion". |
| [Hybrid Search in Qdrant](https://qdrant.tech/documentation/search-tuning/hybrid-search/) | guia oficial | en | 15 min | "Dense and Sparse Retrieval Miss Different Things". |
| [FastEmbed](https://qdrant.github.io/fastembed/) | documentação oficial | en | 10 min | Como gerar vetores densos e esparsos. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

O Balcão tem um catálogo de 40 produtos de 10 lojas. Alguns clientes escrevem o código exato ("AC-III"), outros descrevem o
problema ("está pingando dentro de casa quando chove"). Na última demonstração, o assistente ofereceu um produto que não existia.

### Enunciado

Entregue um **assistente de catálogo** que encontra produtos nos dois jeitos de perguntar, responde apenas com o que está
na base e reconhece um cliente que volta no dia seguinte. Entregue também a **comparação** que justifica o tipo de busca escolhido.

### Requisitos e restrições

- Compare busca **densa**, **esparsa** e **híbrida** com as mesmas consultas de `data/consultas_rotuladas.jsonl`.
- Para cada uma, calcule recall@5, precisão@5 e MRR, no total **e por tipo de consulta**. Escreva você mesmo as funções das métricas.
- As consultas `fora_do_catalogo` não têm item relevante: escolha e justifique como medi-las.
- Toda resposta sobre produto cita o `produto_id`, e o código confere se o ID citado estava entre os recuperados.
- Quando nada serve, o assistente diz isso e não recomenda nada.
- Fatos ditos por um cliente são salvos e recuperados em **outra execução** do programa. Um cliente nunca vê a memória de outro.
- O cliente pode pedir para apagar a própria memória.
- **Tempo sugerido:** 10 horas (estimativa provisória).

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Deixe o modelo de linguagem de fora no começo. Faça a busca densa e a medição primeiro; o assistente vem depois.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    O Qdrant guarda mais de um tipo de vetor no mesmo ponto e junta os resultados na própria consulta. Para a memória,
    pesquise filtros por *payload*.

??? tip "Pista 3: um ponto de atenção"
    A pontuação da busca híbrida por RRF depende da posição, não da semelhança. Pense se ela serve para decidir que
    nada foi encontrado.

### Critérios de pronto

O desafio está concluído quando:

- [ ] Um comando recria o índice e outro imprime a tabela com as três buscas, por tipo de consulta.
- [ ] A nota mostra ao menos uma consulta em que a densa vence, uma em que a esparsa vence e a explicação de cada uma.
- [ ] O critério de "não encontrei" foi escolhido com dados, e a nota mostra quais consultas válidas ele derruba.
- [ ] Nenhuma resposta da transcrição cita um produto fora do que foi recuperado.
- [ ] Uma demonstração com dois clientes e duas execuções comprova a persistência e o isolamento da memória.
- [ ] O trabalho está em uma branch, com commits seguindo a convenção do time (Conventional Commits).

**Para ir além (opcional):** combine a semelhança do produto com a da loja (`fornecedores.csv`), como na [referência do ranking](../projetos-referencia.md#o-ranking-com-rodizio), e meça se melhora.

---

## 4. Pergunta de pesquisa

### A pergunta

Como escolher o limite de semelhança abaixo do qual o sistema deve dizer "não encontrei", e por que um limite que funciona em um projeto pode falhar em outro?

### Por que essa pergunta

Um limite alto esconde produtos que serviriam; um baixo oferece o que não serve. A escolha afeta diretamente quantos clientes desistem e quantas lojas são incomodadas.

### Por onde começar (opcional)

- Palavras-chave para buscar: *similarity threshold calibration*, *precision-recall trade-off*, *out-of-domain queries*

### Como responder

Escreva de 3 a 6 linhas na sua nota contendo:

1. a resposta, com suas palavras;
2. as fontes consultadas (com link);
3. se possível, como você testou a resposta na prática.

---

## 5. Entregável documentado

### O que entregar

1. O resultado do desafio, conforme os critérios de pronto.
2. Uma **nota em Markdown** seguindo o [modelo da nota](../modelo-nota.md), que também traz os critérios de avaliação.

**Onde entregar:** no **seu fork** deste repositório, em `entregas/<seu-nome>/ia/modulo-03/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/ia-m03-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m03): descrição curta`
- **Nome da nota:** `docs/nota-m03.md`

### Estrutura de arquivos

```text
entregas/<seu-nome>/ia/modulo-03/
├── docs/nota-m03.md
├── src/                       # indexação, busca, métricas, assistente e memória
├── entregaveis/               # tabela comparativa e transcrições
├── pyproject.toml
├── uv.lock
└── README.md                  # como reproduzir (uv sync e os comandos)
```

---

Links verificados em: 17/12/2026.

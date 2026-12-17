---
titulo: "RAG: Perguntar aos Documentos"
trilha: "ia"
nivel: "intermediário"
tempo_estimado: "3 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulo 2"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# RAG: Perguntar aos Documentos

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Indexar textos e buscar por significado.
- Responder a uma pergunta citando o documento de origem e dizer "não encontrei" quando for o caso.
- Decidir, com números, se um projeto precisa de RAG ou se basta enviar tudo no prompt.

---

## 1. Mapa do conceito

### O que é

**RAG** (*Retrieval-Augmented Generation*) é dar ao modelo uma prova com consulta: antes de responder, o sistema busca os
trechos relevantes e os coloca no prompt.

A busca usa **embeddings**: cada texto vira uma lista de números, e textos parecidos ficam próximos, mesmo sem palavras em comum.

```mermaid
flowchart LR
    D[Documentos] --> E1[Embedding] --> B[(Banco vetorial)]
    P[Pergunta] --> E2[Embedding] --> B
    B --> T[Trechos mais próximos] --> L[Modelo]
    P --> L
    L --> R[Resposta com a fonte]
```

### Por que importa na Pi Júnior

Clientes querem respostas sobre catálogos, contratos e regras que o modelo não conhece e que mudam com frequência. E querem
saber **de onde** veio cada resposta.

### Como se conecta com o resto

- **Vem antes:** os textos limpos do Radar (módulo 2).
- **Vem depois:** os testes, que avisam se a busca piorar (módulo 4).

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Embedding | Lista de números que representa o significado de um texto. |
| Banco vetorial | Banco que encontra os vetores mais próximos de uma consulta. |
| Trecho (*chunk*) | Parte de um documento, indexada separadamente. |
| Recuperação | A etapa de busca, antes da resposta. |
| Alucinação | Afirmação que o modelo faz sem apoio nos dados. |

---

## 2. Mínimo para começar

### O essencial

- **Se tudo cabe no prompt, comece sem RAG.** Ele compensa quando a base é grande ou muda muito.
- **Meça a busca antes do texto final:** se o documento certo não foi recuperado, nenhum prompt conserta a resposta.
- **A busca sempre devolve algo,** mesmo quando nada serve. Quem decide "não encontrei" é o seu sistema.
- **A pontuação não é porcentagem de certeza.** Cada modelo tem a sua escala.
- **Recuperar não é obedecer:** o trecho é dado. Se contiver uma ordem, ela não deve ser seguida.

### Preparação do ambiente

Na pasta do Radar:

```bash
uv add qdrant-client fastembed
```

O modelo de embedding roda na sua máquina, sem chave. A primeira execução baixa cerca de 220 MB. Confira com este programa:

```python
from fastembed import TextEmbedding
from qdrant_client import QdrantClient, models

modelo = TextEmbedding("sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2")
textos = ["Painel com indicadores de atendimento", "Pintura da quadra do bairro"]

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

consulta = next(modelo.query_embed("renovar o ginásio da comunidade")).tolist()
for ponto in banco.query_points("teste", query=consulta, limit=2).points:
    print(round(ponto.score, 3), ponto.payload["texto"])
```

Resultado esperado: a pintura da quadra aparece em primeiro, embora "quadra" e "pintura" não estejam na consulta.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Pi lib: RAG](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/ia/rag/) | guia interno | pt | 15 min | "Quando usar" e "Como decidir 'não encontrei'". |
| [Qdrant: Local Quickstart](https://qdrant.tech/documentation/quickstart/) | tutorial oficial | en | 15 min | De "Create a collection" a "Run a query". |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

O relatório do Radar resolve a segunda-feira. No meio da semana, porém, alguém pergunta "quem mesmo precisava organizar livros?",
e ninguém quer abrir doze arquivos para descobrir.

### Enunciado

Acrescente ao Radar um comando que **responde a perguntas** sobre as chamadas coletadas, cita o arquivo de origem e admite quando
não encontrou.

### Requisitos e restrições

- Os textos indexados são os que o módulo 2 já limpou. O índice guarda o nome do arquivo de cada trecho.
- Em `data/perguntas_rotuladas.jsonl`, meça em quantas perguntas o documento certo apareceu entre os três primeiros. Faça isso **sem** o modelo de linguagem.
- Toda resposta cita o arquivo, e o **código** confere se ele estava entre os recuperados.
- As perguntas `sem_resposta` recebem "não encontrei", e não um palpite.
- Compare com a alternativa simples: **todos** os textos no prompt, sem busca. Registre tokens e acertos das duas.
- **Tempo sugerido:** 2 h.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Deixe o modelo de linguagem de fora. Faça a busca e a medição primeiro.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Um documento longo em um único vetor fica genérico. Experimente dividi-lo em trechos.

??? tip "Pista 3: um ponto de atenção"
    Olhe a pontuação das perguntas sem resposta. Um limite de corte separaria todas das outras? Se não, quem mais pode decidir?

### Critérios de pronto

- [ ] Um comando recria o índice, outro mede a busca e outro responde a uma pergunta.
- [ ] Nenhuma resposta cita um arquivo que não foi recuperado.
- [ ] A nota mostra como você chegou ao critério de "não encontrei" e onde ele ainda falha.
- [ ] A nota responde, com números: para estas doze chamadas, o RAG valeu a pena? E se fossem doze mil?

**Para ir além (opcional):** acrescente a busca por palavras e junte as duas, como no guia da Pi lib.

---

## 4. Pergunta de pesquisa

### A pergunta

Como escolher o limite de semelhança abaixo do qual o sistema deve dizer "não encontrei", e por que um limite que funciona em um projeto pode falhar em outro?

### Por que essa pergunta

Um limite alto esconde o que serviria; um baixo oferece o que não serve. A escolha decide se o usuário confia no sistema.

### Por onde começar (opcional)

- Palavras-chave para buscar: *similarity threshold calibration*, *precision-recall trade-off*, *out-of-domain queries*

### Como responder

Escreva de 3 a 6 linhas na sua nota: a resposta com suas palavras, as fontes consultadas (com link) e, se possível, como você
testou a resposta na prática.

---

## 5. Entregável documentado

1. O resultado do desafio, conforme os critérios de pronto.
2. Uma **nota em Markdown**, `docs/nota-m03.md`, seguindo o [modelo da nota](../modelo-nota.md).

**Onde entregar:** na pasta do Radar, `entregas/<seu-nome>/ia/radar/`, por meio de um **Pull Request** do seu fork para a `main`.

- **Branch:** `feat/ia-m03-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m03): descrição curta`

O que este módulo acrescenta à pasta:

```text
entregas/<seu-nome>/ia/radar/
├── docs/nota-m03.md
├── src/                       # indexação, busca, medição e resposta
└── entregaveis/               # medição da busca e comparação com o prompt completo
```

---

Links verificados em: 17/12/2026.

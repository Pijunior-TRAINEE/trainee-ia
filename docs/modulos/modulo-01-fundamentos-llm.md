---
titulo: "Fundamentos de LLM: Prompt, Validação e Medição"
trilha: "ia"
nivel: "iniciante"
tempo_estimado: "4 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Python básico (funções, dicionários, JSON) e o ambiente da página inicial"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Fundamentos de LLM: Prompt, Validação e Medição

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Escrever um prompt versionado que devolve uma saída estruturada, validada pelo código.
- Explicar o efeito de tokens, janela de contexto e temperatura, com medições próprias.
- Comparar duas versões de um prompt com números, e não por impressão.

---

## 1. Mapa do conceito

### O que é

Um **LLM** é um programa que continua textos: ele recebe um trecho, calcula quais pedaços de texto são mais prováveis em
seguida e escolhe um por vez. Ele não guarda nada entre uma chamada e outra. Imagine um consultor muito lido que perde a
memória a cada reunião: tudo o que ele precisa saber tem de estar na pasta que você entrega na entrada.

Montar essa pasta é o seu trabalho. O **prompt** traz a tarefa e as regras, e a **janela de contexto** é o tamanho máximo da pasta.

### Por que importa na Pi Júnior

Em chatbots, agentes e automações, boa parte dos erros vem do que foi enviado ao modelo: instrução ambígua, contexto demais
ou de menos, formato de saída não verificado.

### Como se conecta com o resto

- **Vem antes:** Python e consumo de APIs.
- **Vem depois:** todos os módulos. Extração, busca e testes partem de um prompt que funciona.

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Token | Pedaço de texto que o modelo lê e escreve; é a unidade de cobrança e de limite. |
| Janela de contexto | Máximo de tokens que cabem em uma chamada, somando entrada e resposta. |
| Temperatura | Controla o quanto a escolha do próximo token pode fugir do mais provável. |
| System prompt | Mensagem com papel e regras, separada da mensagem do usuário. |
| Few-shot | Técnica de incluir exemplos resolvidos dentro do prompt. |
| Saída estruturada | Resposta em formato fixo, como JSON, para o código conseguir usar. |
| Injeção de prompt | Texto de fora que tenta se passar por instrução. |

---

## 2. Mínimo para começar

### O essencial

- **Um prompt útil tem quatro partes:** tarefa, regras (inclusive de desempate), exemplos e formato de saída.
- **Prompt é código:** fica em arquivo próprio, tem versão no Git e só muda quando uma medição mostra que melhorou.
- **Saída do modelo é entrada não confiável:** o JSON pode vir cortado, com campo a mais ou com uma categoria inventada. Valide sempre e tenha um valor seguro para quando falhar.
- **Temperatura baixa** serve para classificar e extrair; **mais alta**, para variar o texto. Nem zero garante respostas idênticas.
- **Tokens custam nas duas pontas:** entrada e saída.
- **Separe dado de instrução:** delimite o texto recebido e diga ao modelo que aquilo é conteúdo a analisar.

### Preparação do ambiente

Siga a [preparação da página inicial](../index.md#preparacao-do-ambiente). Para conferir que a resposta em JSON também funciona:

```bash
uv run python -c "
import sys; sys.path.insert(0, 'src')
from llm import perguntar
print(perguntar([{'role': 'user', 'content': 'Devolva um json: {\"ok\": true}'}], response_format={'type': 'json_object'})[0])"
```

Resultado esperado: um objeto JSON com a chave `ok`.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Pi lib: contexto, skills e agentes](https://pijunior-ufmg.github.io/pi-lib/tools/agentes-skills-llm/) | guia interno | pt | 15 min | Seção 2, sobre organizar o contexto. |
| [Pi-Importadora: Tratamento com IA](https://pijunior-ufmg.github.io/pi-lib/poc/piimportadora/tratamento-com-ia/#41-classificacao-de-intencao) | projeto da Pi Júnior | pt | 15 min | A tabela de temperaturas por tarefa, a seção 4.1 (um classificador real) e o problema 1, sobre valor seguro. |
| [Configurações de LLM](https://www.promptingguide.ai/pt/introduction/settings) | tutorial | pt | 10 min | A explicação de temperatura. |
| [JSON Output](https://api-docs.deepseek.com/guides/json_mode/) | documentação oficial | en | 10 min | Os avisos sobre `max_tokens` e respostas vazias. |
| [Tokenizer](https://platform.openai.com/tokenizer) | ferramenta prática | en | 5 min | Cole a mesma frase em português e em inglês e compare. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

A Órion Júnior, uma empresa fictícia, perde oportunidades porque ninguém consegue ler todas as chamadas de projeto publicadas. O
primeiro passo é saber **de que área** é cada anúncio, para descartar o que não interessa. A equipe só aceita automatizar isso
se houver números mostrando que funciona.

### Enunciado

Comece o **Radar**: um programa de terminal que recebe um anúncio curto e devolve a área dele. Entregue junto uma **medição**
que permita a alguém de fora escolher qual versão do seu prompt usar.

| Área | Quando usar |
|---|---|
| `dados` | Organizar, analisar ou mostrar dados |
| `web` | Sites e sistemas usados no navegador |
| `automacao` | Repetir uma tarefa de regra fixa |
| `ia` | Interpretar texto livre ou conversar |
| `outra` | O que a Órion não faz |

### Requisitos e restrições

- Quem chama a classificação sempre recebe uma área válida ou a indicação de falha, mesmo que o modelo responda algo inesperado. A falha fica registrada.
- Há **duas versões** do prompt, em arquivos separados, comparadas em `data/anuncios_rotulados.jsonl`. O resultado aparece por área e por dificuldade, não só na média.
- Os exemplos usados dentro do prompt **não** podem sair de `anuncios_rotulados.jsonl`.
- Há um pequeno experimento de **temperatura**: cinco anúncios, cinco vezes cada, em duas temperaturas.
- Cada chamada registra quantos tokens gastou.
- **Tempo sugerido:** 2 h 30.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Classifique dez anúncios à mão antes de escrever o prompt. Onde você hesitou, o prompt precisa de uma regra.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Pesquise como o Pydantic restringe um campo a um conjunto fechado de valores.

??? tip "Pista 3: um ponto de atenção"
    Dois anúncios tentam dar ordens ao classificador. E nem todo anúncio que fala em "inteligência artificial" precisa dela.

### Critérios de pronto

- [ ] Um comando gera a tabela comparando as duas versões do prompt.
- [ ] A nota diz qual versão foi escolhida, com números, e analisa pelo menos três erros um a um.
- [ ] A tabela de temperatura mostra quantas vezes a resposta mudou em cada configuração.
- [ ] Com a chave de API errada, o programa não quebra e registra o motivo.

**Para ir além (opcional):** escreva um classificador só com palavras-chave, sem modelo, e compare. Quanto o LLM realmente acrescenta?

---

## 4. Pergunta de pesquisa

### A pergunta

Com 24 exemplos, quantos acertos a mais uma versão do prompt precisa ter para você acreditar que ela é melhor?

### Por que essa pergunta

Dois acertos de diferença podem ser melhora ou acaso. Quem decide mudar um prompt em produção precisa saber distinguir.

### Por onde começar (opcional)

- Palavras-chave para buscar: *prompt evaluation sample size*, *test set variance LLM*

### Como responder

Escreva de 3 a 6 linhas na sua nota: a resposta com suas palavras, as fontes consultadas (com link) e, se possível, como você
testou a resposta na prática.

---

## 5. Entregável documentado

1. O resultado do desafio, conforme os critérios de pronto.
2. Uma **nota em Markdown**, `docs/nota-m01.md`, seguindo o [modelo da nota](../modelo-nota.md).

**Onde entregar:** na pasta do Radar, `entregas/<seu-nome>/ia/radar/`, por meio de um **Pull Request** do seu fork para a `main`.

- **Branch:** `feat/ia-m01-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m01): descrição curta`

O que este módulo acrescenta à pasta:

```text
entregas/<seu-nome>/ia/radar/
├── docs/nota-m01.md
├── src/                       # llm.py, classificação, medição e prompts/
├── entregaveis/               # tabelas de comparação e de temperatura
├── pyproject.toml, uv.lock
└── README.md                  # como rodar
```

---

Links verificados em: 17/12/2026.

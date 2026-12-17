---
titulo: "Fundamentos de LLM: Prompts, Contexto e Memória"
trilha: "ia"
nivel: "iniciante"
tempo_estimado: "8 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Python básico (funções, dicionários, JSON) e o ambiente da página inicial"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Fundamentos de LLM: Prompts, Contexto e Memória

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Escrever prompts versionados que devolvem uma saída estruturada e validada pelo código.
- Explicar o efeito de tokens, janela de contexto e temperatura, com medições próprias.
- Escolher uma estratégia de memória para uma conversa longa e transformar um procedimento recorrente em skill.

---

## 1. Mapa do conceito

### O que é

Um **LLM** é um programa que continua textos: ele recebe um trecho, calcula quais pedaços de texto são mais prováveis em
seguida e escolhe um por vez. Ele não guarda nada entre uma chamada e outra. Imagine um consultor muito lido que perde a
memória a cada reunião: tudo o que ele precisa saber tem de estar na pasta que você entrega na entrada.

Montar essa pasta é o seu trabalho. O **prompt** traz a tarefa e as regras, a **memória** traz o que aconteceu antes e a
**janela de contexto** é o tamanho máximo da pasta.

### Por que importa na Pi Júnior

Em **chatbots**, **agentes de IA** e automações, boa parte dos erros vem do que foi enviado ao modelo: instrução ambígua,
contexto demais ou de menos, formato de saída não verificado. Isso vale tanto para um script que resume uma página quanto
para um assistente com vários agentes.

### Como se conecta com o resto

- **Vem antes:** Python e consumo de APIs.
- **Vem depois:** todos os módulos. Extração, busca, agentes e avaliadores são feitos de prompts.

### Reconheça em outros projetos

Nem todo projeto usa tudo. Memória, por exemplo, só faz sentido quando existe uma conversa ou um histórico.

| Projeto | Como o conceito aparece |
|---|---|
| Assistente de conversa (Helper) | Um prompt classifica a intenção; a memória combina resumo e mensagens recentes. |
| Relatório a partir de sites (PiScout) | Um único prompt longo define papel e seções; o contexto são os textos de duas empresas. Não há memória. |
| Leitura de documentos | O prompt descreve cada campo a extrair; o contexto é o documento inteiro. |

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Token | Pedaço de texto que o modelo lê e escreve; é a unidade de cobrança e de limite. |
| Janela de contexto | Máximo de tokens que cabem em uma chamada, somando entrada e resposta. |
| Temperatura | Controla o quanto a escolha do próximo token pode fugir do mais provável. |
| System prompt | Mensagem com papel e regras, separada da mensagem do usuário. |
| Few-shot | Técnica de incluir exemplos resolvidos dentro do prompt. |
| Saída estruturada | Resposta em formato fixo, como JSON, para o código conseguir usar. |
| Skill | Procedimento reutilizável, escrito em arquivo, que o assistente carrega quando precisa. |
| Injeção de prompt | Texto do usuário que tenta se passar por instrução. |

---

## 2. Mínimo para começar

### O essencial

- **Um prompt útil tem quatro partes:** tarefa, regras (inclusive de desempate), exemplos e formato de saída.
- **Prompt é código:** fica em arquivo próprio, tem versão no Git e só muda quando uma medição mostra que melhorou.
- **Saída do modelo é entrada não confiável:** o JSON pode vir cortado, com campo a mais ou com uma categoria inventada. Valide sempre e tenha um valor seguro para quando falhar.
- **Temperatura baixa** serve para classificar e extrair; **mais alta**, para variar o texto. Nem zero garante respostas idênticas.
- **Tokens custam nas duas pontas:** um histórico que só cresce deixa cada mensagem mais cara e, cedo ou tarde, não cabe.
- **Há três estratégias básicas de memória:** enviar tudo, enviar só as últimas mensagens ou manter um resumo e as mensagens recentes.
- **Separe dado de instrução:** delimite o texto do usuário e diga ao modelo que aquilo é conteúdo a analisar.

As três estratégias, lado a lado:

| Estratégia | Ganha | Perde |
|---|---|---|
| Histórico completo | Nenhum detalhe some | Custo cresce a cada mensagem |
| Janela deslizante | Custo previsível | Esquece o que foi dito no início |
| Resumo + mensagens recentes | Custo controlado com visão geral | O resumo pode omitir ou distorcer um fato |

### Preparação do ambiente

Siga a [preparação da página inicial](../index.md#preparacao-do-ambiente). Para conferir que a resposta em JSON também funciona:

```bash
uv run python -c "
import sys; sys.path.insert(0, 'src')
from llm import perguntar
print(perguntar([{'role': 'user', 'content': 'Devolva um json: {\"ok\": true}'}], response_format={'type': 'json_object'})[0])"
```

Resultado esperado: um objeto JSON com a chave `ok`.

### Material de apoio na Pi lib

!!! info "Leia antes de começar"
    [Engenharia de contexto, skills e agentes com LLMs](https://pijunior-ufmg.github.io/pi-lib/tools/agentes-skills-llm/),
    seções 2 (como organizar o contexto) e 3 (system prompts e skills). O formato de uma skill está explicado lá.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Pi lib: contexto, skills e agentes](https://pijunior-ufmg.github.io/pi-lib/tools/agentes-skills-llm/) | guia interno | pt | 25 min | Seções 2 e 3. |
| [Configurações de LLM](https://www.promptingguide.ai/pt/introduction/settings) | tutorial | pt | 10 min | A explicação de temperatura. |
| [Tokenizer](https://platform.openai.com/tokenizer) | ferramenta prática | en | 10 min | Cole a mesma frase em português e em inglês e compare. |
| [JSON Output](https://api-docs.deepseek.com/guides/json_mode/) | documentação oficial | en | 10 min | Os avisos sobre `max_tokens` e respostas vazias. |
| [Effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | artigo | en | 20 min | A seção sobre tarefas de longo horizonte. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

O Balcão recebe mensagens de quem compra, de quem vende e de quem só quer tirar uma dúvida. Hoje uma pessoa lê tudo e
encaminha à mão. A equipe quer automatizar essa triagem, mas só aceita a mudança se houver números mostrando que funciona.

### Enunciado

Entregue a **triagem do Balcão**: um programa de terminal com o qual dá para conversar, que identifica a intenção de cada
mensagem e se lembra do que foi dito. Junto dele, entregue uma **medição** que permita a alguém de fora decidir qual
versão do seu prompt usar.

### Requisitos e restrições

- As intenções são `compra`, `venda`, `duvida`, `saudacao` e `humano`.
- O código que chama a triagem sempre recebe uma intenção válida, mesmo que o modelo responda algo inesperado ou a chamada falhe. A falha fica registrada.
- Existem pelo menos **duas versões** do prompt, em arquivos separados, comparadas em `data/intencoes.jsonl`. O resultado aparece por intenção e por dificuldade, não só na média.
- Os exemplos usados dentro do prompt **não** podem sair de `intencoes.jsonl`.
- Há um experimento de **temperatura**: as mesmas mensagens, várias vezes, em pelo menos três temperaturas.
- A conversa respeita um **orçamento de 1.000 tokens** de entrada por chamada, mesmo depois de 30 mensagens, e ainda consegue responder sobre um fato dito na primeira.
- Cada chamada registra qual agente foi usado e quantos tokens gastou.
- Uma **skill** (`SKILL.md`) descreve como alguém da equipe deve propor, medir e aprovar uma mudança de prompt.
- **Tempo sugerido:** 8 horas (estimativa provisória).

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Classifique dez mensagens à mão antes de escrever o prompt. Onde você hesitou, o prompt precisa de uma regra.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Pesquise como o Pydantic restringe um campo a um conjunto fechado de valores. Para a memória, pense em quando o
    resumo é atualizado e em quais mensagens ele já cobriu.

??? tip "Pista 3: um ponto de atenção"
    Duas mensagens da base tentam dar ordens ao classificador. Olhe também a ordem em que você substitui os marcadores
    do seu template: o que acontece se o usuário escrever um deles?

### Critérios de pronto

O desafio está concluído quando:

- [ ] Um comando gera a tabela comparando as versões do prompt.
- [ ] A nota diz qual versão foi escolhida, com números, e analisa pelo menos três erros um a um.
- [ ] A tabela de temperatura mostra quantas vezes a resposta mudou em cada configuração.
- [ ] Uma transcrição de 30 ou mais mensagens, com o total de tokens por chamada, comprova o orçamento e a memória.
- [ ] Com a chave de API errada, o programa não quebra e registra o motivo.
- [ ] Outra pessoa consegue seguir a skill sem perguntar nada ao autor.
- [ ] O trabalho está em uma branch, com commits seguindo a convenção do time (Conventional Commits).

**Para ir além (opcional):** rode a mesma medição em dois modelos e compare acerto, tempo e custo.

---

## 4. Pergunta de pesquisa

### A pergunta

Quando vale a pena resumir o histórico de uma conversa em vez de enviar as mensagens originais, e como perceber que o resumo perdeu algo importante?

### Por que essa pergunta

Em um chatbot real, a escolha muda o custo de todas as mensagens e o risco de o assistente esquecer uma condição combinada com o cliente.

### Por onde começar (opcional)

- Palavras-chave para buscar: *context compaction*, *conversation summary memory*, *lost in the middle*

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

**Onde entregar:** no **seu fork** deste repositório, em `entregas/<seu-nome>/ia/modulo-01/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/ia-m01-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m01): descrição curta`
- **Nome da nota:** `docs/nota-m01.md`

### Estrutura de arquivos

```text
entregas/<seu-nome>/ia/modulo-01/
├── docs/nota-m01.md
├── src/                       # llm.py, triagem, memória, medição e prompts/
├── entregaveis/               # tabelas de medição e transcrição
├── skills/<nome-da-skill>/SKILL.md
├── pyproject.toml
├── uv.lock
└── README.md                  # como reproduzir (uv sync e os comandos)
```

---

Links verificados em: 17/12/2026.

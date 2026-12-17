---
titulo: "Operação de Automações: Falhas, Custo e Segurança"
trilha: "ia"
nivel: "intermediário"
tempo_estimado: "10 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulos 1 e 2 e SQL básico"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Operação de Automações: Falhas, Custo e Segurança

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Transformar um script que funciona na sua máquina em uma automação que roda sozinha.
- Lidar com falhas sem perder trabalho, repetir efeitos ou gastar mais do que o previsto.
- Reconhecer os riscos de dar dados, chaves e permissões a um sistema com LLM.

---

## 1. Mapa do conceito

### O que é

Uma demonstração funciona uma vez, com você olhando. Uma **automação em operação** funciona na terceira segunda-feira do
mês, com o site fora do ar, um arquivo estranho e ninguém por perto. É a diferença entre cozinhar para os amigos e manter
um restaurante: a receita é a mesma, mas surgem estoque, horários, custo e higiene.

```mermaid
flowchart TD
    G[Gatilho:<br/>horário, arquivo novo ou mensagem] --> N{Já foi feito?}
    N -->|sim| P[Pula]
    N -->|não| T[Tenta, com tempo limite]
    T -->|deu certo| S[Salva o resultado]
    T -->|falha passageira| R[Espera e tenta de novo]
    R --> T
    T -->|falha definitiva| Q[Separa para uma pessoa]
    S --> L[Registra e avisa]
    Q --> L
```

### Por que importa na Pi Júnior

**Web scraping**, atualização de **dashboards**, leitura de documentos e **chatbots** são entregues a clientes que não
programam. Se a automação para em silêncio, o cliente descobre semanas depois. Boa parte do valor de um projeto está em
continuar funcionando e em avisar quando não funciona.

### Como se conecta com o resto

- **Vem antes:** o Radar (módulo 2). Se você já fez o módulo 4, vai reconhecer o tratamento de erros por tipo.
- **Vem depois:** testes que simulam essas falhas (módulo 6).

### Reconheça em outros projetos

Quanto maior a consequência de uma falha, mais desses cuidados o projeto precisa. Um script de uso único pode dispensar quase todos.

| Projeto | Como o conceito aparece |
|---|---|
| Relatório a partir de sites | Roda quando alguém chama. Para virar rotina, faltaria decidir o que fazer com site fora do ar e página sem texto. |
| Leitura de documentos | Vários arquivos por vez: um com defeito não pode derrubar os outros. |
| Assistente de conversa (Helper) | Um varredor roda a cada poucos segundos, procura prazos vencidos e aciona o próximo fornecedor; o estado fica no banco. |


### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Gatilho | O que inicia a execução: horário, evento ou pedido. |
| Timeout | Tempo máximo de espera por uma resposta. |
| Backoff | Espera crescente entre uma tentativa e outra. |
| Idempotência | Repetir a operação não repete o efeito. |
| Observabilidade | Conseguir entender o que aconteceu pelos registros. |
| Privilégio mínimo | Dar ao sistema só o acesso de que ele precisa. |
| Injeção de prompt indireta | Ordem escondida em um documento ou página que o modelo lê. |

---

## 2. Mínimo para começar

### O essencial

- **Guarde o estado fora da memória:** arquivo ou banco. O que está só em uma variável some quando o processo cai.
- **Toda chamada externa tem tempo limite,** e só se repete o que pode melhorar: instabilidade, sim; chave inválida, não.
- **Antes de repetir, garanta a idempotência.** Uma resposta perdida não significa que a ação não aconteceu.
- **Defina um teto de gasto** por execução e o que fazer ao atingi-lo. Não pague duas vezes pela mesma análise.
- **Registre com identificador:** qual item, qual etapa, qual resultado. Nunca registre chaves nem dados pessoais.
- **Silêncio não é sucesso:** toda execução termina com um resumo, inclusive quando não havia nada a fazer.
- **Quem lê conteúdo de fora não deve ter poder demais:** se uma página conseguir enganar o modelo, o estrago se limita ao que ele pode fazer.

Perguntas para fazer sobre cada etapa:

| Pergunta | Se a resposta for ruim |
|---|---|
| E se parar exatamente aqui? | Falta salvar o estado |
| E se rodar duas vezes? | Falta idempotência |
| E se o serviço demorar dez minutos? | Falta tempo limite |
| E se vierem mil itens em vez de dez? | Falta teto de gasto |
| Como alguém fica sabendo? | Falta resumo ou aviso |

### Preparação do ambiente

Copie o `src/` do módulo 2 e instale as mesmas dependências. O SQLite já vem com o Python. Confira que um dado sobrevive
entre duas execuções, rodando este programa duas vezes:

```python
import sqlite3

with sqlite3.connect("teste.sqlite3") as banco:
    banco.execute("CREATE TABLE IF NOT EXISTS execucao (id INTEGER PRIMARY KEY)")
    banco.execute("INSERT INTO execucao DEFAULT VALUES")
    print("execuções:", banco.execute("SELECT COUNT(*) FROM execucao").fetchone()[0])
```

Resultado esperado: `execuções: 1` na primeira vez e `execuções: 2` na segunda. Depois, apague `teste.sqlite3`.

### Material de apoio na Pi lib

!!! info "Para entregar a automação a outra pessoa"
    [Docker](https://pijunior-ufmg.github.io/pi-lib/tools/docker/) ajuda a rodar o projeto em outra máquina sem refazer a
    instalação. É opcional aqui.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Timeouts, retries and backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter) | artigo | en | 25 min | Todo o texto; repare em quando **não** repetir. |
| [Logging em Python](https://docs.python.org/pt-br/3/howto/logging.html) | tutorial oficial | pt | 20 min | "Tutorial Básico de Logging". |
| [sqlite3](https://docs.python.org/pt-br/3/library/sqlite3.html) | documentação oficial | pt/en | 20 min | O tutorial e "Controle de transações". |
| [Prompt Injection (OWASP)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | guia de segurança | en | 15 min | Os tipos e as estratégias de prevenção. |
| [Crontab.guru](https://crontab.guru/) | ferramenta prática | en | 5 min | Monte a expressão para "toda segunda, às 7h". |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

A Órion Júnior gostou do Radar e quer que ele rode toda segunda-feira, sem depender de alguém. Na primeira tentativa, a
internet caiu no sétimo arquivo. A execução seguinte recomeçou do zero, pagou de novo pelos seis primeiros e mandou o mesmo
aviso duas vezes.

### Enunciado

Entregue o **Radar em operação**: uma versão que pode ser agendada, interrompida e executada de novo a qualquer momento, e que
sempre deixa claro o que fez, o que não conseguiu fazer e quanto gastou.

### Requisitos e restrições

- Executar duas vezes seguidas não analisa de novo o que não mudou nem repete avisos. Um documento **alterado** é analisado outra vez.
- Interrompido no meio, o Radar continua de onde parou.
- Chamadas ao modelo têm tempo limite e número máximo de tentativas. Erros definitivos não são repetidos.
- Há um teto de tokens por execução. Ao atingi-lo, o que faltou fica para a próxima, e o resumo diz isso.
- O aviso à equipe é **simulado** por uma função que falha de propósito parte das vezes. Nenhuma mensagem real é enviada.
- Itens que falham de forma definitiva vão para uma fila de revisão humana, com o motivo.
- Um agendamento está configurado ou descrito de modo que outra pessoa consiga ativar.
- A nota traz uma **análise de riscos** curta: que dados saem da máquina, quem tem a chave e o que uma página maliciosa conseguiria causar.
- Um **manual de operação** de uma página explica como ligar, desligar, conferir e corrigir.
- **Tempo sugerido:** 10 horas (estimativa provisória).

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Pense nos estados de um documento, do momento em que aparece até o aviso enviado. Qual informação diz que ele está em cada um?

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Para saber se um documento mudou, pesquise *hash* de conteúdo. Se o prompt mudar, o resultado antigo ainda vale?

??? tip "Pista 3: um ponto de atenção"
    Imagine o processo caindo entre "enviei o aviso" e "gravei que enviei". Agora inverta as duas. Nenhuma ordem é
    perfeita: escolha qual problema prefere ter e diga por quê.

### Critérios de pronto

O desafio está concluído quando:

- [ ] Interromper o processo no meio e reiniciar chega ao mesmo resultado final, e o registro comprova.
- [ ] A segunda execução seguida usa zero tokens.
- [ ] Uma tabela na nota lista cada falha testada, o que o sistema fez e o que a equipe viu. Inclua sem internet, chave inválida, arquivo corrompido e teto atingido.
- [ ] O resumo da execução pode ser entendido por alguém que não programa.
- [ ] Outra pessoa operou o Radar usando apenas o manual.
- [ ] O trabalho está em uma branch, com commits seguindo a convenção do time (Conventional Commits).

**Para ir além (opcional):** aplique os mesmos cuidados ao **Balcão**. Depois de um pedido confirmado no módulo 4, acione *n* lojas, espere um prazo, reponha quem recusa ou não responde e use o [ranking com rodízio](../projetos-referencia.md#o-ranking-com-rodizio). É o tipo de problema que o Helper resolve.

---

## 4. Pergunta de pesquisa

### A pergunta

Como garantir que um aviso não seja enviado duas vezes se o sistema pode cair entre enviar a mensagem e registrar o envio?

### Por que essa pergunta

O mesmo problema aparece em qualquer automação que envia e-mail, cobra ou publica algo. A resposta define o que se pode prometer a um cliente.

### Por onde começar (opcional)

- Palavras-chave para buscar: *at-least-once delivery*, *transactional outbox*, *idempotency key*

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

**Onde entregar:** no **seu fork** deste repositório, em `entregas/<seu-nome>/ia/modulo-05/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/ia-m05-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m05): descrição curta`
- **Nome da nota:** `docs/nota-m05.md`

### Estrutura de arquivos

```text
entregas/<seu-nome>/ia/modulo-05/
├── docs/nota-m05.md
├── src/                       # Radar em operação
├── entregaveis/               # resumo de execução, logs e tabela de falhas
├── docs/manual-operacao.md
├── pyproject.toml
├── uv.lock
└── README.md                  # como reproduzir (uv sync e os comandos)
```

---

Links verificados em: 17/12/2026.

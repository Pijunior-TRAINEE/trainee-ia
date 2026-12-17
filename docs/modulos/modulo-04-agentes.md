---
titulo: "Agentes: Orquestração, Autonomia e Controle Humano"
trilha: "ia"
nivel: "intermediário"
tempo_estimado: "12 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulos 1 a 3"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Agentes: Orquestração, Autonomia e Controle Humano

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Decidir o que fica com o modelo e o que fica com o código em um fluxo com vários agentes.
- Implementar um orquestrador com etapas explícitas e transições validadas.
- Incluir confirmação humana e transbordo, e tratar cada tipo de erro de forma diferente.

---

## 1. Mapa do conceito

### O que é

Um **agente** é um modelo com uma tarefa, acesso a ferramentas e alguma liberdade para decidir o próximo passo. Um sistema
**multiagente** divide o trabalho entre vários, como uma clínica: a recepção encaminha, cada especialista cuida da sua
parte e o prontuário acompanha o paciente.

Quem define o caminho é a **orquestração**. Ela pode ser **determinística**, quando o código decide a próxima etapa, ou
**autônoma**, quando o próprio modelo decide. Entre as duas há uma escala:

```mermaid
flowchart LR
    A[Sequência fixa<br/>de chamadas] --> B[Roteamento:<br/>o modelo classifica,<br/>o código encaminha]
    B --> C[Modelo escolhe<br/>entre ferramentas<br/>permitidas]
    C --> D[Modelo planeja<br/>e decide<br/>quando parar]
```

Da esquerda para a direita, aumentam a flexibilidade, o custo e a dificuldade de prever e testar.

### Por que importa na Pi Júnior

Um **agente de IA** que envia mensagens, altera cadastros ou fecha pedidos causa efeitos reais. Clientes costumam pedir
"um agente" quando precisam de algo bem mais simples. Saber posicionar um projeto nessa escala evita cobrar, construir e
manter uma complexidade que ninguém precisava.

### Como se conecta com o resto

- **Vem antes:** saída estruturada (módulo 1) e busca no catálogo (módulo 3).
- **Vem depois:** execução em segundo plano (módulo 5) e testes de trajetória (módulo 6).

### Reconheça em outros projetos

Antes de escrever um agente, localize o projeto na escala acima.

| Projeto | Como o conceito aparece |
|---|---|
| Assistente de conversa (Helper) | Roteamento: o modelo interpreta, uma máquina de estados controla, o comprador confirma antes do envio. |
| Relatório a partir de sites (PiScout) | Sequência fixa: coletar, analisar e salvar. Não é um agente, e não precisa ser. |
| Leitura de documentos | Sequência fixa com uma pessoa no meio: ela corrige os campos antes do documento final. |
| Pesquisa aberta na internet | Modelo com ferramentas: não dá para saber antes quantas buscas serão necessárias. |

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Orquestrador | Parte que decide qual agente ou fluxo trata cada mensagem. |
| Máquina de estados | Lista de etapas possíveis e das passagens permitidas entre elas. |
| Ferramenta (*tool*) | Função do seu código que o modelo pode pedir para executar. |
| Human-in-the-loop | Ponto em que uma pessoa aprova, corrige ou assume. |
| Transbordo (*handoff*) | Passagem da conversa para um atendente humano. |
| Fallback | Resposta segura usada quando algo falha. |
| Trajetória | Sequência de etapas e chamadas que levou ao resultado. |

---

## 2. Mínimo para começar

### O essencial

- **Comece pelo mais simples que resolve.** Só aumente a autonomia quando o caminho não puder ser previsto.
- **Um agente, uma tarefa, um formato de saída.** Assim cada um pode ser medido e trocado sozinho.
- **O estado manda:** "sim" não significa nada sem saber qual pergunta foi feita. Guarde a etapa e rejeite passagens não previstas.
- **O modelo propõe, o código autoriza:** ferramenta, argumentos e permissões são conferidos antes de executar.
- **Confirme antes do que não tem volta:** enviar, excluir, gastar. Confirmar tudo cansa, e a pessoa passa a aprovar sem ler.
- **"Sim" e "não" são pouco:** existem o "sim, mas..." e a resposta que não responde.
- **Erros diferentes pedem reações diferentes,** como na tabela abaixo.

| Tipo de erro | Exemplo | Reação típica |
|---|---|---|
| Do usuário | Mensagem ambígua | Perguntar de novo, com limite de tentativas |
| Do modelo | JSON inválido, categoria inexistente | Valor seguro ou nova tentativa |
| De infraestrutura | Tempo esgotado, serviço fora do ar | Nova tentativa; depois, avisar com honestidade |
| De programação | Passagem de etapa não permitida | Registrar, não esconder e corrigir |

### Preparação do ambiente

Este módulo continua o **Balcão**. Copie o `src/` do módulo 3 e instale as mesmas dependências. Nenhum framework de agentes é necessário. Confira que a
triagem e a busca funcionam a partir da nova pasta, executando os comandos de medição dos módulos 1 e 3. Os números
devem ser próximos dos que você já tinha.

### Material de apoio na Pi lib

!!! info "Persona ou agente?"
    O fim da seção 4 de [Engenharia de contexto, skills e agentes](https://pijunior-ufmg.github.io/pi-lib/tools/agentes-skills-llm/)
    diferencia uma persona de um agente que escolhe ações. Este módulo parte dali.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) | artigo | en | 30 min | "When (and when not) to use agents", "Routing" e "Orchestrator-workers". |
| [Agents Course, unidade 1](https://huggingface.co/learn/agents-course/unit1/introduction) | curso prático | en | 1 h | "What is an Agent?" e "What are Tools?". |
| [Tool Calls](https://api-docs.deepseek.com/guides/tool_calls/) | documentação oficial | en | 15 min | O ciclo pedido, execução e resposta de uma ferramenta. |
| [Interrupts no LangGraph](https://docs.langchain.com/oss/python/langgraph/interrupts) | documentação oficial | en | 15 min | "Approve or reject" e "Review and edit state", como padrões; não precisa usar a biblioteca. |
| [Pi lib: skills e agentes](https://pijunior-ufmg.github.io/pi-lib/tools/agentes-skills-llm/) | guia interno | pt | 10 min | Fim da seção 4. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

A triagem e a busca do Balcão funcionam separadas. A equipe quer que um cliente consiga sair de "preciso de cimento" e chegar a
um pedido registrado. A condição da diretoria é clara: nenhuma loja pode receber um pedido que o cliente não confirmou.

### Enunciado

Entregue o **fluxo de compra do Balcão**: uma conversa em que agentes especializados esclarecem a necessidade, propõem um
resumo, pedem a confirmação, sugerem lojas do catálogo e registram o pedido. Em qualquer ponto, o cliente pode desistir,
mudar de assunto ou pedir uma pessoa.

### Requisitos e restrições

- Pelo menos três agentes com prompts próprios: triagem, esclarecimento do pedido e interpretação da confirmação.
- As etapas e as passagens permitidas estão declaradas em **um único lugar**. Uma passagem não prevista gera erro registrado.
- O esclarecimento faz **uma pergunta por vez**, não repete o que já foi respondido e tem um limite de perguntas.
- A confirmação distingue aceite, recusa, aceite com condição e resposta indefinida. A condição aparece no pedido registrado.
- O pedido só é gravado depois do aceite, e essa regra é garantida pelo **código**, não pelo prompt.
- O transbordo entrega ao atendente um resumo do problema, para que o cliente não precise repetir tudo.
- Os quatro tipos de erro da seção 2 têm tratamento visível e diferente. Nenhum deixa o cliente sem resposta.
- A trajetória de cada conversa fica registrada: etapa, agente chamado, resultado e tokens.
- Em **um** ponto à sua escolha, o modelo escolhe entre pelo menos duas ferramentas. Justifique por que ali a autonomia compensa.
- **Tempo sugerido:** 12 horas (estimativa provisória).

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Desenhe as etapas no papel e percorra três conversas: a que dá certo, a desistência e a confusa. Só então programe.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Escreva o orquestrador primeiro com agentes falsos, que devolvem respostas fixas. Se o fluxo funcionar com eles,
    os problemas que sobrarem são de prompt.

??? tip "Pista 3: um ponto de atenção"
    Teste "sim" fora de hora, "não é isso, é aquilo" e "pode ser, mas só 10". Verifique também o que fica guardado na
    sessão quando o cliente desiste e começa outro pedido.

### Critérios de pronto

O desafio está concluído quando:

- [ ] O diagrama das etapas, na nota, corresponde ao que está no código.
- [ ] Há transcrições, com a trajetória, de pelo menos cinco conversas: sucesso, recusa, aceite com condição, transbordo e falha do modelo.
- [ ] É possível apontar a linha de código que impede gravar um pedido sem confirmação.
- [ ] Desligar a internet no meio da conversa não encerra o programa nem perde o que já foi dito.
- [ ] A nota traz uma tabela com cada decisão do fluxo e quem a toma: modelo, código ou pessoa.
- [ ] O trabalho está em uma branch, com commits seguindo a convenção do time (Conventional Commits).

**Para ir além (opcional):** refaça só o esclarecimento com um agente autônomo, que decide sozinho quando parar, e compare tokens, número de perguntas e previsibilidade.

---

## 4. Pergunta de pesquisa

### A pergunta

Quando exigir a aprovação de uma pessoa protege de verdade, e quando ela vira um clique automático que só atrasa o processo?

### Por que essa pergunta

Clientes da Pi Júnior costumam pedir "aprovação humana em tudo" ou "tudo automático". A equipe precisa saber propor onde colocar cada ponto de controle.

### Por onde começar (opcional)

- Palavras-chave para buscar: *human-in-the-loop*, *automation bias*, *approval fatigue*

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

**Onde entregar:** no **seu fork** deste repositório, em `entregas/<seu-nome>/ia/modulo-04/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/ia-m04-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m04): descrição curta`
- **Nome da nota:** `docs/nota-m04.md`

### Estrutura de arquivos

```text
entregas/<seu-nome>/ia/modulo-04/
├── docs/nota-m04.md
├── src/                       # orquestrador, etapas, agentes, ferramentas e prompts/
├── entregaveis/               # transcrições com a trajetória
├── pyproject.toml
├── uv.lock
└── README.md                  # como reproduzir (uv sync e os comandos)
```

---

Links verificados em: 17/12/2026.

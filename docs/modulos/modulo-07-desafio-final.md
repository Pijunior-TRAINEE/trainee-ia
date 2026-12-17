---
titulo: "Desafio Final: Do Pedido do Cliente à Solução"
trilha: "ia"
nivel: "avançado"
tempo_estimado: "14 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulos 1 a 6"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Desafio Final: Do Pedido do Cliente à Solução

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Transformar um pedido vago em requisitos, perguntas e critérios de aceite.
- Escolher a solução mais simples que atende ao caso e defender a escolha, inclusive quando ela não usa IA.
- Construir, medir e entregar uma primeira versão de um projeto que não veio pronto.

---

## 1. Mapa do conceito

### O que é

Nos módulos anteriores, o problema já vinha com a técnica escolhida. Em um projeto real, o cliente descreve uma dor e, muitas
vezes, uma solução que ouviu falar: "queremos um agente". O trabalho começa como uma consulta médica: ouvir o sintoma,
perguntar, examinar e só então receitar. Receitar o remédio da moda sem examinar é o erro mais caro.

### Por que importa na Pi Júnior

A mesma semana pode trazer um **chatbot**, um **web scraping** e um **dashboard**. O que se aproveita de um para outro é a
forma de pensar: o que entra, o que sai, quem decide, o que acontece se errar. É essa leitura que permite orçar, recusar ou
simplificar um projeto antes de escrever código.

### Como se conecta com o resto

- **Vem antes:** todos os módulos. Releia [Como escolher a solução](../como-escolher.md).
- **Vem depois:** projetos reais da diretoria.

### Reconheça em outros projetos

O mesmo raciocínio, aplicado a projetos que já existem:

| Projeto | A dor | A solução mais simples que atendeu |
|---|---|---|
| Relatório a partir de sites | Preparar reuniões exigia horas de pesquisa | Um script: coleta, uma chamada ao modelo e um arquivo |
| Leitura de documentos | Copiar dados de documentos longos à mão | Extração com formulário fixo e revisão humana |
| Assistente de conversa (Helper) | Ligar compradores e fornecedores, com negociação ao longo de horas | Agentes especializados, estado em banco e prazos |

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Requisito | O que a solução precisa fazer ou respeitar. |
| Critério de aceite | Condição verificável para considerar algo pronto. |
| Linha de base | Resultado do jeito atual, ou do mais simples, para comparação. |
| Prova de conceito | Versão pequena que responde se a ideia funciona. |
| Registro de decisão | Texto curto com a escolha, as alternativas e o motivo. |

---

## 2. Mínimo para começar

### O essencial

- **Separe o pedido da necessidade:** "um agente" é um pedido; "responder no mesmo dia" é uma necessidade.
- **Peça exemplos reais,** inclusive os difíceis. Dez entradas de verdade ensinam mais do que uma hora de reunião.
- **Conheça a linha de base:** quanto tempo leva hoje, quanto erra uma pessoa, quanto custa um erro.
- **Comece pelo degrau mais baixo:** código, uma chamada ao modelo, pipeline, RAG, agente. Suba só com uma evidência.
- **Ataque a maior incerteza primeiro.** Se ninguém sabe se o modelo lê aquele documento, teste isso antes da interface.
- **Escreva o que ficou de fora.** Escopo não dito vira expectativa.

### Preparação do ambiente

Crie um projeto novo na pasta do módulo 7, com as dependências de que a sua solução precisar. Reaproveite o que fizer
sentido dos módulos anteriores e registre na nota o que veio de onde. Para conferir, siga o seu próprio `README.md` em uma
pasta vazia.

### Material de apoio na Pi lib

!!! info "Do pedido ao backlog"
    A trilha de Kanban trata do mesmo momento pelo lado da gestão:
    [Do pedido do cliente ao backlog](https://pijunior-trainee.github.io/trainee-kanban/semana-01/modulo-05-do-pedido-ao-backlog/).
    Aqui o foco é a decisão técnica.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Do pedido do cliente ao backlog](https://pijunior-trainee.github.io/trainee-kanban/semana-01/modulo-05-do-pedido-ao-backlog/) | módulo do trainee | pt | 20 min | Mapa do conceito e mínimo para começar. |
| [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) | guia prático | en | 15 min | "Before Machine Learning": quando não usar. |
| [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) | artigo | en | 10 min | Releia "When (and when not) to use agents". |
| [Architectural Decision Records](https://adr.github.io/) | referência | en | 10 min | O que é um registro de decisão. |
| [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | documentação oficial | en | 20 min | Como definir o objetivo de uma avaliação. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

Cinco clientes fictícios escreveram para a Órion Júnior na mesma semana. As mensagens estão como chegaram.

!!! quote "Pedido A: Rede de Brechós Segunda Volta"
    "Todo mês as 9 lojas mandam a planilha de vendas, sempre no mesmo modelo, e eu passo dois dias juntando tudo e fazendo
    o total por loja e por categoria. Queremos uma inteligência artificial que faça isso e nunca erre a conta."

!!! quote "Pedido B: Sindicato dos Artesãos do Vale"
    "Temos um estatuto e umas 40 resoluções, e os associados ligam o dia inteiro perguntando coisas que estão lá. Resposta
    errada já deu processo. Queremos um robô no site que responda tudo."

!!! quote "Pedido C: Transportadora Rota Mansa"
    "Recebemos uns 60 e-mails por dia pedindo cotação, cada um escrito de um jeito. Uma pessoa lê e digita origem, destino,
    peso e data no sistema. Queremos que o agente leia, calcule o preço e já responda o cliente."

!!! quote "Pedido D: Estúdio de Arquitetura Vão Livre"
    "Antes de cada reunião com um possível cliente a gente pesquisa a empresa na internet e monta um resumo. Dá para
    automatizar? São umas três reuniões por semana."

!!! quote "Pedido E: Clínica Veterinária Quatro Patas"
    "Queremos um atendente virtual no WhatsApp que marque, remarque e cancele consulta, lembre o tutor no dia anterior e, se
    for urgência, chame a gente na hora."

### Enunciado

Entregue duas coisas. Primeiro, um **diagnóstico dos cinco pedidos**, que a diretoria possa usar para decidir o que propor a cada
cliente. Depois, a **primeira versão funcionando de um deles**, à sua escolha, com evidência de que resolve o problema.

### Requisitos e restrições

Para o diagnóstico, até uma página por pedido, com:

- a necessidade por trás do pedido e até cinco perguntas ao cliente, com o motivo de cada uma;
- a solução recomendada, uma alternativa mais simples e o que faria você mudar de ideia;
- o que é decidido por código, por modelo e por pessoa;
- o pior erro possível, quem seria afetado e como evitar;
- um critério de aceite mensurável e o que fica fora do escopo.

Para a primeira versão:

- pelo menos 15 entradas fictícias criadas por você, incluindo casos difíceis, com o resultado esperado;
- comparação com uma linha de base;
- testes automáticos do que é determinístico e avaliação do que não é;
- custo estimado por mês, com o volume citado no pedido;
- um registro de decisão para a escolha mais importante;
- nenhum dado real e nenhum envio real.

**Tempo sugerido:** 14 horas (estimativa provisória), sendo 4 para o diagnóstico.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Para cada pedido, escreva uma frase com o que entra e outra com o que sai. Depois pergunte: uma pessoa atenta, com
    regras por escrito, acertaria sempre?

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Use a tabela de sinais de [Como escolher a solução](../como-escolher.md#sinais-no-pedido-do-cliente). Alguns pedidos
    misturam partes fáceis e difíceis, que podem ser entregues separadas.

??? tip "Pista 3: um ponto de atenção"
    Desconfie das palavras "tudo", "nunca" e "já responda". E lembre que o nome que o cliente dá à solução não é um requisito.

### Critérios de pronto

O desafio está concluído quando:

- [ ] Alguém que não fez a trilha entende o diagnóstico e consegue discordar dele.
- [ ] As cinco recomendações não são todas iguais, e cada diferença tem um motivo.
- [ ] A primeira versão roda a partir do `README.md`, em uma máquina limpa.
- [ ] Os resultados mostram onde a solução falha, e não só onde acerta.
- [ ] Você apresentou a solução em até 10 minutos e respondeu às perguntas de um colega no papel de cliente.
- [ ] O trabalho está em uma branch, com commits seguindo a convenção do time (Conventional Commits).

**Para ir além (opcional):** troque de pedido com um colega e faça a revisão técnica do diagnóstico dele.

---

## 4. Pergunta de pesquisa

### A pergunta

Como dizer a um cliente que o projeto dele não precisa de IA, ou precisa de bem menos do que ele pediu, sem perder a confiança dele?

### Por que essa pergunta

Uma solução mais simples custa menos e quebra menos, mas pode parecer uma recusa. Saber argumentar com números faz parte do trabalho técnico.

### Por onde começar (opcional)

- Palavras-chave para buscar: *total cost of ownership*, *baseline comparison*, *scoping AI projects*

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

**Onde entregar:** no **seu fork** deste repositório, em `entregas/<seu-nome>/ia/modulo-07/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/ia-m07-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m07): descrição curta`
- **Nome da nota:** `docs/nota-m07.md`

### Estrutura de arquivos

```text
entregas/<seu-nome>/ia/modulo-07/
├── docs/nota-m07.md
├── src/                       # código da primeira versão
├── entregaveis/               # diagnostico.md, registro de decisão e resultados
├── tests/
├── pyproject.toml
├── uv.lock
└── README.md                  # como reproduzir (uv sync e os comandos)
```

---

Links verificados em: 17/12/2026.

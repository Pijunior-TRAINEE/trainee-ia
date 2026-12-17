# Como escolher a solução

Use esta página sempre que receber um problema novo. Ela ajuda a responder duas perguntas: **este projeto precisa de IA?** e,
se precisar, **de quanta?**

## Comece pelo degrau mais baixo

Cada degrau resolve mais casos e traz mais custo, mais variação e mais manutenção. Suba só quando o anterior não der conta.

| Degrau | Use quando | Exemplo | Módulo |
|---|---|---|---|
| 1. Código comum | A regra cabe em um "se... então" | Somar vendas de planilhas iguais | trilha de Python |
| 2. Uma chamada ao modelo | A entrada é texto livre e a tarefa é uma só | Classificar uma mensagem | [Fundamentos](modulos/modulo-01-fundamentos-llm.md) |
| 3. Pipeline | Há várias etapas, sempre na mesma ordem | Ler documentos e gerar um relatório | [Automações](modulos/modulo-02-automacoes.md) |
| 4. RAG | A resposta está em uma base grande ou que muda | Tirar dúvidas sobre um catálogo | [RAG](modulos/modulo-03-rag.md) |
| 5. Fluxo com agentes | O caminho depende da conversa, com etapas conhecidas | Conduzir uma compra por mensagem | [Agentes](modulos/modulo-04-agentes.md) |
| 6. Agente autônomo | Não dá para prever os passos, e errar no meio é aceitável | Pesquisa aberta na internet | [Agentes](modulos/modulo-04-agentes.md) |

Os degraus se combinam. Um mesmo projeto pode ter um pipeline que prepara a base e um fluxo que conversa com o usuário.
[Operação](modulos/modulo-05-operacao.md) e [testes](modulos/modulo-06-testes.md) valem para todos.

## Entenda o problema antes

Leve estas perguntas para a primeira conversa com o cliente:

| Tema | Pergunta | O que a resposta muda |
|---|---|---|
| Entrada | Você pode me mostrar dez exemplos reais, incluindo os estranhos? | Código ou modelo; necessidade de limpeza ou OCR |
| Saída | Quem usa o resultado, e para decidir o quê? | Formato e nível de precisão |
| Erro | O que acontece se sair errado? Quem percebe? | Necessidade de revisão humana |
| Volume | Quantos por dia? Em picos? | Custo, fila e tempo de resposta |
| Gatilho | O que inicia o trabalho: uma pessoa, um horário, uma mensagem? | Script, agendamento ou serviço sempre ligado |
| Hoje | Como é feito agora, e quanto tempo leva? | Linha de base para provar o ganho |
| Dados | Há dados pessoais ou sigilosos? Podem sair da empresa? | Escolha do provedor, ou modelo local |
| Depois | Quem vai cuidar disso quando o projeto acabar? | Simplicidade da solução e manual |

## Sinais no pedido do cliente

| Se você ouvir | Investigue | Conceito |
|---|---|---|
| "Cada um escreve de um jeito" | Quais campos precisam sair do texto? | Extração estruturada |
| "Está tudo no manual" | O manual cabe no prompt? Muda sempre? | Contexto direto ou RAG |
| "Não pode inventar" | Dá para mostrar a fonte de cada resposta? | Evidência e abstenção |
| "Ele tem que lembrar de mim" | Lembrar o quê, e por quanto tempo? | Memória e privacidade |
| "Que faça sozinho" | Quais ações têm volta e quais não têm? | Autonomia e confirmação |
| "Toda segunda de manhã" | E se falhar na segunda? | Agendamento e retomada |
| "Nunca pode errar" | É uma conta? Então precisa ser código | Limites do modelo |

## Antes de propor, confira

- [ ] Sei dizer em uma frase o que entra e o que sai.
- [ ] Testei o modelo em exemplos reais antes de prometer um resultado.
- [ ] Para cada decisão, sei se quem decide é código, modelo ou pessoa.
- [ ] Sei qual é o pior erro e como alguém vai percebê-lo.
- [ ] Estimei o custo com o volume informado.
- [ ] Considerei uma versão mais simples e sei por que ela não basta.

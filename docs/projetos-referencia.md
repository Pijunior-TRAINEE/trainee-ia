# Projetos de referência

A trilha se apoia em três projetos da Pi Júnior, de tamanhos diferentes. O objetivo é reconhecer **as mesmas ideias em formatos
diferentes**, e não decorar a arquitetura de um deles.

| | PiScout | POC de leitura de documentos | Helper |
|---|---|---|---|
| **O que faz** | Pesquisa uma empresa na internet e gera um relatório comparativo | Lê documentos longos em PDF e preenche um resumo padronizado | Liga compradores e fornecedores por mensagem |
| **Formato** | Script de terminal | Página web simples | Serviço sempre ligado |
| **Tamanho** | Um arquivo | Poucos arquivos | Dezenas de módulos |
| **O que inicia** | Uma pessoa roda o comando | Uma pessoa envia os arquivos | Uma mensagem ou um prazo vencido |
| **Papel do modelo** | Analisar e escrever | Extrair campos | Interpretar mensagens em vários pontos do fluxo |
| **Estado** | Arquivos de texto | Nenhum: tudo na mesma sessão | Banco relacional, banco vetorial e sessão |
| **Pessoa no processo** | Lê o relatório | Corrige os campos antes do documento final | Confirma o pedido; atendente assume quando preciso |
| **Degrau** | Pipeline | Pipeline com revisão | Fluxo com agentes |
| **Acesso** | [Público](https://github.com/gabrieldonlopes/piScout) | Privado | Privado |

!!! info "Projetos privados"
    O **Helper** e a POC são projetos privados da Pi Júnior. Aqui aparecem apenas as ideias gerais, sem código nem dados. No
    futuro, é possível que você trabalhe em um deles; nesse caso, peça à equipe o **mapa do código**. Nenhum desafio da trilha
    depende desse acesso.

## Automação pequena: o pipeline

PiScout e a POC de documentos têm o mesmo esqueleto:

```mermaid
flowchart LR
    E1[Sites] --> T[Texto limpo]
    E2[PDFs] --> T
    T --> M[Modelo]
    R[Instruções e<br/>formato de saída] --> M
    M --> V[Conferência]
    V --> S[Relatório ou<br/>documento]
```

O que muda é a saída. No PiScout, ela é um **texto livre** com seções definidas, bom para ideias e difícil de conferir
automaticamente. Na leitura de documentos, são **campos fixos**, fáceis de validar e corrigir. Essa diferença decide a
temperatura, a validação, o papel da pessoa e o tipo de teste.

Projetos assim são ótimos para começar: cabem em poucos dias e mostram rápido se a ideia funciona. Antes de virarem rotina de
um cliente, precisam dos cuidados do módulo de [operação](modulos/modulo-05-operacao.md).

## Sistema maior: o fluxo com agentes

O Helper mostra o que aparece quando há conversa, vários usuários e trabalho que dura horas.

### O caminho de uma mensagem

```mermaid
flowchart TD
    U[Mensagem do usuário] --> W[Webhook]
    W --> S[(Sessão: etapa atual e histórico)]
    S --> O{Orquestrador:<br/>qual é a etapa?}
    O -->|sem fluxo aberto| T[Agente de triagem]
    O -->|comprando| C[Fluxo de compra]
    O -->|vendendo| V[Fluxo de venda]
    O -->|erro ou pedido do usuário| H[Transbordo humano]
    T --> C
    T --> V
    T --> H
    C --> R[Busca e ranking de fornecedores]
    R --> Q[(Banco vetorial)]
    R --> P[(Banco relacional)]
    P --> L[Tarefas em segundo plano]
    L --> M[Mensagens a fornecedores e comprador]
```

Suponha que alguém escreva "preciso de 20 sacos de cimento":

1. O **webhook** recebe a mensagem e carrega a sessão daquele telefone.
2. O **orquestrador** olha a etapa da conversa. Não há fluxo aberto, então chama a triagem.
3. A **triagem** é uma chamada ao modelo que devolve um JSON com a intenção: `compra`.
4. O **fluxo de compra** faz uma pergunta por vez até a necessidade ficar clara e mostra um resumo.
5. O comprador **confirma**. Nada é enviado às lojas antes disso.
6. A **busca** compara o resumo com os produtos e as empresas cadastrados e monta um ranking.
7. **Em segundo plano**, o sistema aciona as primeiras lojas, espera o prazo e repõe quem recusou ou não respondeu.

### Quem decide o quê

A decisão de projeto mais importante é separar o que o modelo decide do que o código decide.

| Decisão | Responsável | Motivo |
|---|---|---|
| O que esta mensagem quer dizer? | Modelo | A linguagem varia demais para regras fixas |
| Esta resposta foi um "sim"? | Modelo, com opções fechadas | "Sim, mas só mês que vem" não é um sim simples |
| Qual é a próxima etapa permitida? | Código | Precisa ser previsível e testável |
| Qual loja vem primeiro? | Código, com uma fórmula | Precisa ser explicável e justo |
| O prazo venceu? | Código | É aritmética |
| E se nada disso resolver? | Pessoa | Evita deixar o usuário preso |

Por isso o Helper é chamado de multiagente mesmo sem agentes conversando livremente entre si: são vários **agentes
especializados**, cada um com um prompt, uma tarefa e um formato de saída, coordenados por um **orquestrador
determinístico**.

### Dois bancos, dois tipos de pergunta

| | Banco relacional | Banco vetorial |
|---|---|---|
| **Pergunta que responde** | "Quais ofertas estão pendentes?" | "Que produtos se parecem com este pedido?" |
| **Resposta** | Exata | Uma lista ordenada por semelhança |
| **No Helper** | PostgreSQL: usuários, empresas, demandas e ofertas | Qdrant: vetores de produtos e de empresas |
| **No Balcão** | SQLite | Qdrant em modo local, sem servidor |

### O ranking com rodízio

Ordenar só por semelhança faria as mesmas lojas receberem todos os pedidos. O projeto combina semelhança e histórico:

$$
S = \alpha \cdot s_{produto} + (1 - \alpha) \cdot s_{empresa}
\qquad
R = \frac{S}{1 + \lambda \cdot N}
$$

- $s_{produto}$ e $s_{empresa}$: semelhança do pedido com o melhor produto da loja e com a descrição da loja.
- $\alpha$: peso do produto, entre 0 e 1.
- $N$: quantas vezes a loja foi acionada, com acionamentos antigos valendo cada vez menos.
- $\lambda$: força do rodízio. Com zero, o histórico é ignorado.

*Exemplo com* $\lambda = 0{,}5$: uma loja com $S = 0{,}90$ acionada 4 vezes fica com $0{,}90 / 3 = 0{,}30$. Outra com
$S = 0{,}80$, nunca acionada, continua com $0{,}80$ e passa à frente.

## O que os três têm em comum

| Ideia | PiScout | Leitura de documentos | Helper |
|---|---|---|---|
| Prompt fora do código | Arquivo de texto trocável | Arquivos de sistema e de usuário | Um arquivo por agente |
| Texto preparado antes do modelo | Remove menus e rodapés | Extrai o texto do PDF | Resume o histórico |
| Formato de saída definido | Seções obrigatórias | Esquema validado | JSON validado por agente |
| Temperatura conforme a tarefa | Mais alta, para escrever | Baixa, para extrair | Varia por agente |

Ao ler um projeto novo, procure essas quatro decisões primeiro.

## Os projetos que você vai construir

| | Balcão | Radar |
|---|---|---|
| **Inspirado em** | Helper | PiScout e leitura de documentos |
| **O que faz** | Conversa com quem precisa de material de construção e registra o pedido | Lê chamadas de projetos e recomenda quais valem uma proposta |
| **Módulos** | 1, 3 e 4 | 2 e 5 |
| **Testado no** | 6 | 6 |

No módulo 7, você parte de um pedido de cliente e constrói um terceiro, sem roteiro.

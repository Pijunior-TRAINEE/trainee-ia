---
titulo: "Diagnóstico: Do Pedido do Cliente à Solução"
trilha: "ia"
nivel: "intermediário"
tempo_estimado: "1 hora (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulos 1 a 4"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Diagnóstico: Do Pedido do Cliente à Solução

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Separar o que o cliente pediu do que ele precisa.
- Recomendar a solução mais simples que atende ao caso e defender a escolha, inclusive quando ela não usa IA.

---

## 1. Mapa do conceito

### O que é

No Radar, o problema já vinha com a técnica escolhida. Em um projeto real, o cliente descreve uma dor e, muitas vezes, uma
solução que ouviu falar: "queremos um agente". O trabalho começa como uma consulta médica: ouvir o sintoma, perguntar, examinar
e só então receitar.

### Por que importa na Pi Júnior

A mesma semana pode trazer um chatbot, uma coleta de dados e um painel. O que se aproveita de um para outro é a forma de pensar:
o que entra, o que sai, quem decide, o que acontece se errar.

### Como se conecta com o resto

- **Vem antes:** tudo o que você viu o Radar fazer bem e fazer mal.
- **Vem depois:** o projeto final e os projetos da diretoria.

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Critério de aceite | Condição verificável para considerar algo pronto. |
| Linha de base | Resultado do jeito atual, ou do mais simples, para comparação. |
| Escopo | O que será feito e, tão importante quanto, o que não será. |

---

## 2. Mínimo para começar

### O essencial

- **Separe o pedido da necessidade:** "um agente" é um pedido; "responder no mesmo dia" é uma necessidade.
- **Comece pelo degrau mais baixo:** código, uma chamada ao modelo, pipeline, RAG, agente. Suba só com uma evidência.
- **Escreva o que ficou de fora.** Escopo não dito vira expectativa.

### Leitura obrigatória

[Como escolher a solução](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/ia/escolher-a-solucao/), na Pi lib (10 min). Traz os degraus, as perguntas para o cliente e os
sinais que aparecem nos pedidos.

### Estou pronto para o desafio?

- [ ] Sei dizer em que degrau o Radar está, e por quê.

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

Escolha **um** pedido e escreva um **diagnóstico de até uma página** que a diretoria possa usar para decidir o que propor.

### Requisitos e restrições

- A necessidade por trás do pedido, em uma frase.
- Até cinco perguntas ao cliente, com o motivo de cada uma.
- A solução recomendada, uma alternativa mais simples e o que faria você mudar de ideia.
- O que é decidido por código, por modelo e por pessoa.
- O pior erro possível, quem seria afetado e como evitar.
- Um critério de aceite mensurável e o que fica fora do escopo.
- Não é preciso programar.

### Pistas

??? tip "Pista 1: por onde começar"
    Escreva uma frase com o que entra e outra com o que sai. Uma pessoa atenta, com regras por escrito, acertaria sempre?

??? tip "Pista 2: um ponto de atenção"
    Desconfie das palavras "tudo", "nunca" e "já responda". O nome que o cliente dá à solução não é um requisito.

### Critérios de pronto

- [ ] Alguém que não fez a trilha entende o diagnóstico e consegue discordar dele.
- [ ] A recomendação cita ao menos uma lição aprendida com o Radar.
- [ ] Um colega leu no papel de cliente, fez uma pergunta, e a resposta entrou no texto.

---

## 4. Entregável documentado

O diagnóstico, em `entregas/<seu-nome>/ia/radar/docs/diagnostico.md`, por Pull Request. Ele **substitui a nota** e a pergunta de
pesquisa neste módulo.

- **Branch:** `feat/ia-m05-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m05): descrição curta`

---

Links verificados em: 17/12/2026.

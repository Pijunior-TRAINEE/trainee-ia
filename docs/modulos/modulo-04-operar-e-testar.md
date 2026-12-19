---
titulo: "Operar e Testar"
trilha: "ia"
nivel: "intermediário"
tempo_estimado: "5 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulos 1 a 3"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Operar e Testar

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Fazer um programa com LLM lidar com falhas, limitar o gasto e deixar registros úteis.
- Testar regras e saídas quebradas com `pytest`, sem rede, sem chave e sem modelo.
- Definir um mínimo de qualidade para a extração e perceber quando uma mudança a piora.

---

## 1. Mapa do conceito

### O que é

Uma demonstração funciona uma vez, com você olhando. Um programa **em operação** funciona na terceira segunda-feira do mês, com o
serviço instável, um arquivo estranho e ninguém por perto. É a diferença entre cozinhar para os amigos e manter um restaurante.

Os **testes** garantem a outra metade: que o programa continue funcionando depois que alguém mexer nele. Com um LLM, comece pelo
que o código decide. Essa parte tem resposta certa e se testa de graça.

```mermaid
flowchart LR
    T[Chama o modelo,<br/>com tempo limite] -->|deu certo| V[Valida e salva]
    T -->|falha passageira| R[Espera e<br/>tenta de novo]
    R --> T
    T -->|falha definitiva| Q[Separa para<br/>uma pessoa]
    V --> L[Resumo da execução]
    Q --> L
```

### Por que importa na Pi Júnior

Automações são entregues a clientes que não programam. Se uma para em silêncio, o cliente descobre semanas depois. E trocar uma
frase do prompt pode consertar um caso e quebrar outros cinco sem que ninguém perceba.

### Como se conecta com o resto

- **Vem antes:** o Radar completo (módulos 1 a 3) e as medições que você já fez.
- **Vem depois:** o projeto final, que outra pessoa precisa conseguir rodar e manter.

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Timeout | Tempo máximo de espera por uma resposta. |
| Backoff | Espera crescente entre uma tentativa e outra. |
| Log | Registro do que aconteceu, com horário e identificador. |
| Dublê | Objeto que substitui uma dependência real, como o modelo. |
| Regressão | Algo que funcionava e deixou de funcionar. |

---

## 2. Mínimo para começar

### O essencial

**Para operar:**

- **Toda chamada externa tem tempo limite,** e só se repete o que pode melhorar: instabilidade, sim; chave inválida, não.
- **Defina um teto de gasto** por execução e o que fazer ao atingi-lo.
- **Registre com identificador:** qual arquivo, qual etapa, qual resultado. Nunca registre chaves nem dados pessoais.
- **Silêncio não é sucesso:** toda execução termina com um resumo.

**Para testar:**

- **O que o código decide se testa com `assert`.** Não use um modelo para conferir uma data ou um valor.
- **Teste não usa rede:** troque o modelo por um dublê que devolve respostas fixas, inclusive as quebradas.
- **Teste comportamento, não frases:** "o arquivo foi para a fila de revisão" resiste a mudanças de texto.

### Preparação do ambiente

Na pasta do Radar:

```bash
uv add --dev pytest
```

Acrescente ao `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
```

Para ver um dublê em ação, crie `tests/test_exemplo.py`:

```python
import json


def classificar(anuncio, perguntar):
    """Exemplo: recebe a função que fala com o modelo como parâmetro."""
    texto = perguntar(anuncio)
    try:
        return json.loads(texto)["area"]
    except (json.JSONDecodeError, KeyError):
        return "falha"


def test_resposta_valida():
    assert classificar("Criar um site", lambda _: '{"area": "web"}') == "web"


def test_json_cortado_nao_quebra():
    assert classificar("Criar um site", lambda _: '{"area": "we') == "falha"
```

`uv run pytest` deve mostrar `2 passed`, sem rede e sem chave. O segredo está no parâmetro `perguntar`: no programa, ele recebe a
função real; no teste, uma falsa.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Pi lib: Operação de automações](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/ia/operacao-de-automacoes/) | guia interno | pt | 15 min | "Cinco perguntas sobre cada etapa" e "Tempo limite e nova tentativa". |
| [Pi-Delivery: Tratamento com IA](https://pijunior-ufmg.github.io/pi-lib/poc/pidelivery/tratamento-com-ia/#5-robustez) | projeto da Pi Júnior | pt | 15 min | Seção 5: checkpoint, retomada sem pagar duas vezes e custo medido por item. |
| [Pi-Importadora: Problemas comuns](https://pijunior-ufmg.github.io/pi-lib/poc/piimportadora/tratamento-com-ia/#6-problemas-comuns) | projeto da Pi Júnior | pt | 10 min | Problema 1: três defeitos pequenos que, somados, confirmam compras sozinhos. Que teste teria pegado cada um? |
| [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html) | documentação oficial | en | 15 min | A página toda, se for o seu primeiro contato. |
| [pytest: parametrize](https://docs.pytest.org/en/stable/how-to/parametrize.html) | documentação oficial | en | 10 min | Para testar vários casos com uma função. |
| [Logging em Python](https://docs.python.org/pt-br/3/howto/logging.html) | tutorial oficial | pt | 15 min | "Tutorial Básico de Logging". |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

A Órion Júnior gostou do Radar e quer que outra pessoa o rode toda semana. Na primeira tentativa, a internet caiu no sétimo
arquivo e o programa fechou sem dizer nada. Na segunda, alguém "melhorou" o prompt, e os prazos passaram a vir errados. Só
perceberam quando perderam uma inscrição.

### Enunciado

Prepare o Radar para ser **operado e alterado por outra pessoa**: ele lida com falhas, diz quanto gastou e tem testes que avisam
quando algo piorou.

### Requisitos e restrições

**Operação**

- Chamadas ao modelo têm tempo limite e número máximo de tentativas. Erros definitivos não são repetidos.
- Há um teto de tokens por execução. Ao atingi-lo, o programa para de chamar o modelo e informa o que faltou.
- Um arquivo que falha de vez aparece em uma lista de revisão, com o motivo.
- A execução termina com um resumo que alguém sem conhecimento técnico entenda.
- A chave fica só no `.env`, e nenhum log a mostra.

**Testes**

- As regras de prazo e de valor têm testes, inclusive nos limites: exatamente 10 dias, exatamente R$ 20.000,00, valor ausente.
- Respostas quebradas do modelo (JSON cortado, campo faltando, categoria inventada) são testadas com dublê.
- Um teste lê as **extrações salvas** no módulo 2, compara com os rótulos e falha se os acertos ficarem abaixo de um mínimo. Inventar um dado pesa mais do que deixá-lo vazio.
- `uv run pytest` roda em segundos, sem `.env` e sem internet.
- **Tempo sugerido:** 4 h.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Liste as cinco piores coisas que o Radar poderia fazer à equipe. Comece pelos testes que as impedem.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    A biblioteca `openai` aceita `timeout` e `max_retries` ao criar o cliente e **já repete algumas falhas sozinha**. Descubra
    quais, para não repetir duas vezes.

??? tip "Pista 3: um ponto de atenção"
    Se for difícil trocar o modelo por um dublê, o problema está no desenho do código: a função cria o cliente por dentro em vez
    de recebê-lo.

### Critérios de pronto

- [ ] Uma tabela na nota lista cada falha testada, o que o Radar fez e o que a equipe viu. Inclua sem internet, chave inválida, arquivo sem texto e teto atingido.
- [ ] `uv run pytest` passa em uma máquina sem `.env` e sem rede.
- [ ] Duas mudanças ruins feitas de propósito, uma em uma regra e outra nas extrações salvas, são detectadas, e a nota mostra qual teste pegou cada uma.
- [ ] Outra pessoa rodou o Radar usando apenas o `README.md`.

**Para ir além (opcional):** faça o Radar retomar de onde parou, sem analisar de novo o que não mudou. O guia da Pi lib mostra por onde começar.

---

## 4. Pergunta de pesquisa

### A pergunta

Os seus testes passam, mas o provedor trocou o modelo por trás do mesmo nome. O que você percebe, o que não percebe e o que faria a respeito?

### Por que essa pergunta

Testes sem rede são rápidos e baratos, mas não veem o modelo. Saber o que eles não cobrem evita uma falsa segurança.

### Por onde começar (opcional)

- Palavras-chave para buscar: *LLM regression testing*, *model version pinning*, *evaluation in production*

### Como responder

Escreva de 3 a 6 linhas na sua nota: a resposta com suas palavras, as fontes consultadas (com link) e, se possível, como você
testou a resposta na prática.

---

## 5. Entregável documentado

1. O resultado do desafio, conforme os critérios de pronto.
2. Uma **nota em Markdown**, `docs/nota-m04.md`, seguindo o [modelo da nota](../modelo-nota.md).

**Onde entregar:** na pasta do Radar, `entregas/<seu-nome>/ia/radar/`, por meio de um **Pull Request** do seu fork para a `main`.

- **Branch:** `feat/ia-m04-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m04): descrição curta`

O que este módulo acrescenta à pasta:

```text
entregas/<seu-nome>/ia/radar/
├── docs/nota-m04.md
├── src/                       # Radar com tempo limite, teto e registros
├── tests/                     # regras, dublês e mínimo de acertos
├── entregaveis/               # resumo de uma execução
└── README.md                  # como rodar, conferir e testar
```

---

Links verificados em: 17/12/2026.

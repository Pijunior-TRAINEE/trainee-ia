---
titulo: "Testes e Avaliação de Sistemas com LLM"
trilha: "ia"
nivel: "avançado"
tempo_estimado: "12 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulos 1 a 5"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Testes e Avaliação de Sistemas com LLM

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Separar o que se testa com asserções, com semelhança de texto e com um modelo avaliador.
- Escrever testes unitários e de trajetória que rodam sem rede, sem chave e sem modelo.
- Calibrar um LLM avaliador contra rótulos humanos e usar o resultado para barrar regressões.

---

## 1. Mapa do conceito

### O que é

Testar um programa comum é conferir se a resposta é igual à esperada. Com um LLM, duas respostas diferentes podem estar
certas, e duas quase iguais podem dizer o contrário uma da outra. Por isso os testes são organizados em camadas, como a
inspeção de um carro: primeiro se mede o que é objetivo, e só depois um avaliador opina sobre a direção.

```mermaid
flowchart TD
    A[Testes determinísticos<br/>estado, regras, formato] -->|passou| B[Semelhança semântica<br/>a resposta fala do mesmo assunto?]
    B -->|passou| C[LLM as a judge<br/>a resposta atende à rubrica?]
    A -->|falhou| X[Reprovado]
    B -->|falhou| X
    C -->|falhou| X
```

De cima para baixo, os testes ficam mais caros, mais lentos e menos previsíveis. Uma boa nota embaixo **não compensa** uma falha em cima.

### Por que importa na Pi Júnior

Trocar uma frase do prompt de um **chatbot** pode consertar um caso e quebrar outros cinco sem que ninguém perceba. O
provedor também pode trocar o modelo por trás do mesmo nome. Uma suíte de avaliação transforma "parece melhor" em uma
comparação, e permite entregar ao cliente algo que a próxima equipe consiga manter.

### Como se conecta com o resto

- **Vem antes:** as medições dos módulos 1, 2 e 3, que aqui viram testes automáticos.
- **Vem depois:** o desafio final (módulo 7) e a manutenção de projetos reais.

### Reconheça em outros projetos

O tipo de saída define o tipo de teste. Comece perguntando se existe uma resposta certa.

| Projeto | Como o conceito aparece |
|---|---|
| Leitura de documentos | Há resposta certa: compare campo a campo com um gabarito. Quase não precisa de avaliador. |
| Relatório a partir de sites (PiScout) | O texto é livre: verifique seções e fatos com código; use rubrica para utilidade e fidelidade à fonte. |
| Assistente de conversa (Helper) | O caminho importa: teste etapas, confirmações e chamadas, além da resposta final. |

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Dublê | Objeto que substitui uma dependência real, como o modelo ou o envio. |
| Fixture | Preparação reutilizável que o pytest entrega ao teste. |
| Teste de trajetória | Verifica as etapas e chamadas feitas, não só a resposta final. |
| LLM as a judge | Modelo que avalia a saída de outro seguindo uma rubrica. |
| Rubrica | Critérios explícitos de aprovação. |
| Calibração | Comparar o avaliador com rótulos humanos e ajustá-lo. |
| Falso positivo | Resposta ruim que o teste aprovou. |
| Regressão | Algo que funcionava e deixou de funcionar. |

---

## 2. Mínimo para começar

### O essencial

- **O que o código decide se testa com `assert`.** Não use um modelo para conferir um número, um estado ou um ID.
- **Teste unitário não usa rede:** troque o modelo por um dublê que devolve respostas fixas, inclusive as quebradas.
- **Teste comportamento, não frases:** "o pedido foi gravado uma vez" resiste a mudanças de texto.
- **Semelhança indica assunto, não verdade:** "foi aprovado" e "não foi aprovado" podem ficar próximas.
- **O avaliador também erra:** ele tem rubrica, saída validada e precisa ser comparado com avaliações humanas.
- **Separe calibração de verificação:** o exemplo usado para ajustar a rubrica não serve para provar que ela funciona.
- **Uma execução é uma amostra:** em casos críticos, repita e registre a taxa de aprovação.

Para comparar o avaliador com uma pessoa, tratando "aprovar" como resultado positivo:

| | Pessoa aprovou | Pessoa reprovou |
|---|---|---|
| **Avaliador aprovou** | Verdadeiro positivo | Falso positivo |
| **Avaliador reprovou** | Falso negativo | Verdadeiro negativo |

$$
\text{Precisão}=\frac{VP}{VP+FP}
\qquad
\text{Recall}=\frac{VP}{VP+FN}
$$

### Preparação do ambiente

Este módulo testa os **dois** projetos. Copie o Balcão do módulo 4 para `src/balcao/` e o Radar do módulo 5 para `src/radar/`,
reúna as dependências e adicione o pytest:

```bash
uv add --dev pytest
```

Acrescente ao `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
addopts = "-ra --strict-markers"
markers = [
    "semantic: usa embeddings locais",
    "llm_judge: consulta um modelo avaliador (custo e variação)",
]
```

Crie `tests/test_ambiente.py`:

```python
import pytest


def test_ambiente():
    assert 0.1 + 0.2 == pytest.approx(0.3)
```

`uv run pytest` deve mostrar `1 passed`.

### Material de apoio na Pi lib

!!! info "Antes de testar, organize"
    Se a separação em funções ainda for difícil, revise [Python: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/fundamentos/python/).
    Código que mistura regra, banco e modelo na mesma função é difícil de testar.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [pytest: Get Started](https://docs.pytest.org/en/stable/getting-started.html) | documentação oficial | en | 15 min | A página toda, se for o seu primeiro contato. |
| [pytest: parametrize](https://docs.pytest.org/en/stable/how-to/parametrize.html) | documentação oficial | en | 15 min | Para transformar cada linha de um dataset em um caso. |
| [pytest: monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) | documentação oficial | en | 15 min | "Monkeypatching functions" e variáveis de ambiente. |
| [Using LLM-as-a-judge](https://huggingface.co/learn/cookbook/en/llm_judge) | tutorial prático | en | 40 min | Seções 1 a 3: comparar com humanos e melhorar o avaliador. |
| [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) | artigo científico | en | 30 min | O resumo e a parte sobre limitações do avaliador. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

O Balcão e o Radar vão ser mantidos por outra equipe, que mudará prompts e talvez troque o modelo. Ela pediu uma única garantia:
saber, antes de publicar, se a mudança quebrou alguma coisa.

### Enunciado

Entregue a **suíte de testes dos dois projetos**. Ela deve cobrir as regras, os caminhos e a qualidade das respostas, separar o
que é barato do que é caro e deixar claro o quanto o avaliador automático merece confiança. Para provar que funciona,
mostre a suíte **reprovando** mudanças ruins.

### Requisitos e restrições

- **Determinísticos:** cobrem, no Balcão, as passagens entre etapas e a regra de não gravar sem confirmação; no Radar, as regras de prazo e valor, a retomada e a não repetição de avisos; nos dois, a saída inválida do modelo.
- **Extração:** os acertos por campo do Radar têm um mínimo definido. Inventar um dado pesa mais do que deixá-lo vazio.
- **Trajetória:** pelo menos uma conversa completa do Balcão verificada com dublês, incluindo quais agentes foram chamados e quantas vezes.
- **Recuperação:** as métricas do módulo 3 têm um mínimo definido, e o teste falha se a busca piorar.
- **Avaliador:** tem rubrica em arquivo, saída validada e distingue erro grave de detalhe.
- **Calibração:** compare o avaliador **e** a semelhança de cosseno com os rótulos de `data/respostas_rotuladas.jsonl`. Para cada um, apresente a matriz de confusão, a precisão e o recall.
- Acrescente pelo menos dez casos rotulados por você, sem ver a resposta do avaliador, e reserve parte dos dados para a verificação final.
- `uv run pytest` roda em segundos, sem chave e sem internet. Testes com modelo só rodam quando pedidos.
- **Tempo sugerido:** 12 horas (estimativa provisória).

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Liste as cinco piores coisas que cada projeto poderia fazer a alguém. Comece pelos testes que as impedem.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Se for difícil trocar o modelo por um dublê, o problema está no desenho do código: pense em receber a dependência
    como parâmetro. Para separar baratos de caros, use os marcadores.

??? tip "Pista 3: um ponto de atenção"
    Antes de olhar a média, leia os casos em que o avaliador e a pessoa discordam, separados por `categoria`. Às vezes
    quem errou foi o rótulo.

### Critérios de pronto

O desafio está concluído quando:

- [ ] `uv run pytest` passa em uma máquina sem `.env` e sem rede.
- [ ] Três mudanças ruins feitas de propósito (no código, em um prompt e na busca) são detectadas, e a nota mostra qual teste pegou cada uma.
- [ ] A nota traz as matrizes de confusão e diz em que tipo de erro cada método falha.
- [ ] A concordância do avaliador foi medida em exemplos que não foram usados para ajustar a rubrica.
- [ ] Um caso crítico foi repetido pelo menos dez vezes, com a taxa de aprovação registrada.
- [ ] O `README.md` explica à próxima equipe quais testes rodar e quando.
- [ ] O trabalho está em uma branch, com commits seguindo a convenção do time (Conventional Commits).

**Para ir além (opcional):** crie um workflow do GitHub Actions, no seu fork, que rode os testes baratos a cada Pull Request e os caros só quando acionado manualmente.

---

## 4. Pergunta de pesquisa

### A pergunta

Quando o veredito de um LLM avaliador é confiável o bastante para bloquear uma publicação, e que evidência você mostraria para defender essa decisão?

### Por que essa pergunta

Um avaliador rigoroso demais trava a equipe, e um permissivo demais dá falsa segurança. Quem propõe a regra precisa saber defendê-la diante do cliente.

### Por onde começar (opcional)

- Palavras-chave para buscar: *LLM judge bias*, *inter-annotator agreement*, *Cohen's kappa*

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

**Onde entregar:** no **seu fork** deste repositório, em `entregas/<seu-nome>/ia/modulo-06/`, por meio de um **Pull Request** para a `main`.

- **Branch:** `feat/ia-m06-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m06): descrição curta`
- **Nome da nota:** `docs/nota-m06.md`

### Estrutura de arquivos

```text
entregas/<seu-nome>/ia/modulo-06/
├── docs/nota-m06.md
├── src/                       # balcao/ e radar/
├── entregaveis/               # matrizes de confusão e relatório da suíte
├── tests/                     # testes, dublês, rubrica e casos rotulados
├── pyproject.toml
├── uv.lock
└── README.md                  # como reproduzir (uv sync e os comandos)
```

---

Links verificados em: 17/12/2026.

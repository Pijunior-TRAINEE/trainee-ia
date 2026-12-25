# Trainee IA: Automações com LLM

Nesta trilha, você aprende a usar modelos de linguagem em um projeto de verdade: com resultado medido, fonte conferida e falhas
tratadas. Também aprende a reconhecer quando **não** usar IA.

Tudo acontece em um único projeto, o **Radar**: um programa que lê chamadas de projeto publicadas em páginas e PDFs e ajuda uma
empresa júnior fictícia a decidir quais propostas escrever. Ele é inspirado em automações internas da Pi Júnior, como o
[PiScout](https://github.com/gabrieldonlopes/piScout).

Comece por [A trilha](modulos/index.md), com os cinco módulos e o tempo de cada um.

## Pré-requisitos

- **Python:** funções, dicionários, módulos, JSON e exceções (trilha `trainee-python`).
- **Git e GitHub:** branch, commit e Pull Request (trilhas `trainee-git` e `trainee-github`).

Não é preciso ter experiência com IA.

## Preparação do ambiente

O Radar é **um projeto só**, em uma pasta que cresce a cada módulo.

```bash
mkdir -p entregas/<seu-nome>/ia/radar/src
cd entregas/<seu-nome>/ia/radar
uv init --bare --python 3.12
uv add openai pydantic python-dotenv
```

### Escolha um modelo de linguagem

O código conversa com qualquer serviço compatível com a API da OpenAI. Só o arquivo `.env` muda:

=== "API paga (DeepSeek)"

    ```bash
    LLM_BASE_URL=https://api.deepseek.com
    LLM_API_KEY=<sua-chave>
    LLM_MODEL=deepseek-flash
    LLM_EXTRA_BODY={"thinking": {"type": "disabled"}}
    ```

    Com o modo de raciocínio ligado (o padrão), esse provedor **ignora a temperatura**. A última linha o desliga.
    Nomes de modelo mudam: confira a [documentação](https://api-docs.deepseek.com/) antes de começar.

=== "Local e gratuito (Ollama)"

    ```bash
    LLM_BASE_URL=http://localhost:11434/v1
    LLM_API_KEY=ollama
    LLM_MODEL=<modelo-que-voce-baixou>
    ```

    Instale o [Ollama](https://ollama.com/) e baixe um [modelo](https://ollama.com/library) que caiba na memória da
    sua máquina. Modelos pequenos erram mais, e isso também rende boas observações para a nota.

!!! danger "Chaves e dados"
    O `.env` **nunca** vai para o Git. Confirme com `git status` antes de cada commit. Use somente os dados fictícios
    de `data/`: não envie conversas, nomes ou telefones reais a um modelo.

### Confira que funciona

Salve como `src/llm.py`:

```python
import json
import os

from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

client = OpenAI(
    base_url=os.environ["LLM_BASE_URL"],
    api_key=os.environ["LLM_API_KEY"],
)


def perguntar(mensagens, temperatura=0.0, max_tokens=200, **opcoes):
    """Envia as mensagens ao modelo e devolve (texto, uso de tokens)."""
    resposta = client.chat.completions.create(
        model=os.environ["LLM_MODEL"],
        messages=mensagens,
        temperature=temperatura,
        max_tokens=max_tokens,
        extra_body=json.loads(os.getenv("LLM_EXTRA_BODY", "{}")),
        **opcoes,
    )
    return resposta.choices[0].message.content, resposta.usage


if __name__ == "__main__":
    texto, uso = perguntar([{"role": "user", "content": "Responda só: funcionou"}])
    print(texto)
    print("tokens de entrada:", uso.prompt_tokens, "| de saída:", uso.completion_tokens)
```

```bash
uv run src/llm.py
```

Você deve ver uma resposta curta e a contagem de tokens.

## Bases de dados

Todas são fictícias e ficam em [`data/`](https://github.com/Pijunior-TRAINEE/trainee-ia/tree/main/data).

| Arquivo | Conteúdo | Módulos |
|---|---|---|
| `anuncios_rotulados.jsonl` | 24 anúncios curtos com a área correta | 1 |
| `oportunidades/` | 12 chamadas de projeto: 9 páginas e 3 PDFs | 2 a 4 |
| `oportunidades_rotuladas.jsonl` | Os dados corretos de cada chamada | 2 e 4 |
| `perfil_empresa.md` | Perfil da Órion Júnior, empresa fictícia | 2 e 4 |
| `perguntas_rotuladas.jsonl` | 12 perguntas com o arquivo que tem a resposta | 3 |

## Como entregar

Todos os módulos são entregues na mesma pasta, com **um Pull Request por módulo**. Não há solução pronta para baixar.

```text
entregas/<seu-nome>/ia/radar/
├── docs/                     # uma nota por módulo: nota-m01.md, nota-m02.md...
├── src/                      # código do Radar
├── tests/                    # a partir do módulo 4
├── entregaveis/              # relatórios e tabelas de medição
├── pyproject.toml, uv.lock
└── README.md                 # como rodar
```

- **Branch:** `feat/ia-m0X-<seu-nome>`. Crie a de cada módulo **a partir da anterior**, para continuar de onde parou.
- **Commits e título do PR:** `feat(ia-m0X): descrição curta`
- **Nunca edite** os arquivos de `docs/` nem de `data/`, e nunca crie `.git` dentro da entrega.
- A nota segue o [modelo da nota](modelo-nota.md). O passo a passo de fork e Pull Request está em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/), na Pi lib.

!!! tip "Usar IA para fazer o trainee de IA"
    Pode, desde que você consiga explicar cada linha que entregar. Registre na nota o que pediu e o que precisou corrigir.

## Material de apoio na Pi lib

[Python](https://pijunior-ufmg.github.io/pi-lib/fundamentos/python/), [uv](https://pijunior-ufmg.github.io/pi-lib/tools/python-uv/) e
[Engenharia de contexto, skills e agentes](https://pijunior-ufmg.github.io/pi-lib/tools/agentes-skills-llm/). Cada módulo indica o que ler. Os temas
que vão além da trilha estão em [Aprofundamento](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/).

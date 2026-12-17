# Trainee IA: Automações e Agentes em Projetos Reais

Bem-vindo ao trainee de **Inteligência Artificial** da diretoria de Projetos da Pi Júnior. O objetivo é que você saiba ouvir
um problema, reconhecer quais conceitos de IA ajudam e aplicá-los com critério, em um script de um arquivo ou em um sistema
com vários agentes.

## Os projetos da trilha

Você constrói dois projetos fictícios e, no final, um terceiro por conta própria:

- **Radar**, uma automação pequena: lê páginas e PDFs, extrai dados e gera um relatório. Inspirado em projetos internos como o [PiScout](https://github.com/gabrieldonlopes/piScout).
- **Balcão**, um assistente de conversa com vários agentes. Inspirado no **Helper**, projeto privado da Pi Júnior usado aqui como referência.
- **Desafio final**, em que você recebe pedidos de clientes sem a técnica escolhida.

## Por onde começar

1. [Como escolher a solução](como-escolher.md): que tipo de projeto pede o quê.
2. [Projetos de referência](projetos-referencia.md): três projetos comparados.
3. [Inteligência Artificial Aplicada a Projetos](modulos/index.md): a trilha de módulos.

## Pré-requisitos

- **Python:** funções, dicionários, módulos, JSON e exceções (trilha `trainee-python`).
- **Git e GitHub:** branch, commit e Pull Request (trilhas `trainee-git` e `trainee-github`).
- **SQL básico:** `SELECT`, `INSERT` e `UPDATE`, a partir do módulo 3 (trilha `trainee-SQL`).

Não é preciso ter experiência com IA.

## Preparação do ambiente

Cada módulo tem a própria pasta e o próprio projeto Python. Comece pelo módulo 1; os seguintes dizem qual código copiar.

```bash
mkdir -p entregas/<seu-nome>/ia/modulo-01/src
cd entregas/<seu-nome>/ia/modulo-01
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

| Arquivo | Conteúdo | Usado nos módulos |
|---|---|---|
| `intencoes.jsonl` | 24 mensagens com a intenção correta | 1 e 6 |
| `oportunidades/` | 12 chamadas de projeto: 9 páginas e 3 PDFs | 2, 5 e 6 |
| `oportunidades_rotuladas.jsonl` | Os dados corretos de cada chamada | 2 e 6 |
| `perfil_empresa.md` | Perfil da Órion Júnior, empresa fictícia | 2 e 5 |
| `catalogo.csv` e `fornecedores.csv` | 40 produtos de 10 lojas | 3 e 4 |
| `consultas_rotuladas.jsonl` | 28 buscas com os produtos que deveriam aparecer | 3 e 6 |
| `respostas_rotuladas.jsonl` | 20 pares de respostas avaliados por uma pessoa | 6 |

## Como entregar

Cada módulo rende um **entregável que você mesmo cria**. Não há solução pronta para baixar.

```text
entregas/<seu-nome>/ia/modulo-0X/
├── docs/nota-m0X.md          # sua nota de aprendizado
├── src/                      # código do projeto
├── entregaveis/              # resultados, relatórios, transcrições
├── pyproject.toml            # dependências com uv
├── uv.lock
└── README.md                 # como reproduzir
```

- **Branch:** `feat/ia-m0X-<seu-nome>`
- **Commits e título do PR:** `feat(ia-m0X): descrição curta`
- **Nunca edite** os arquivos de `docs/` nem de `data/`, e nunca crie `.git` dentro da entrega.
- A nota segue o [modelo da nota](modelo-nota.md). O passo a passo de Fork e Pull Request está no `README.md` do repositório.

!!! tip "Usar IA para fazer o trainee de IA"
    Pode, desde que você consiga explicar cada linha que entregar. Registre na nota o que pediu e o que precisou corrigir.

## Material de apoio na Pi lib

O conteúdo de base fica na [Pi lib](https://pijunior-ufmg.github.io/pi-lib/):
[Engenharia de contexto, skills e agentes](https://pijunior-ufmg.github.io/pi-lib/tools/agentes-skills-llm/),
[Python](https://pijunior-ufmg.github.io/pi-lib/fundamentos/python/),
[uv](https://pijunior-ufmg.github.io/pi-lib/tools/python-uv/) e
[Docker Compose](https://pijunior-ufmg.github.io/pi-lib/tools/docker-compose/).

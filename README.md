# trainee-ia

Material didático (MkDocs, tema Material) e repositório de entregas do Programa de Trainee da diretoria de Projetos da **Pi Júnior UFMG**, trilha de **Inteligência Artificial**.

Em cinco módulos (cerca de 20 horas), o trainee constrói o **Radar**: um programa que lê chamadas de projeto em páginas e PDFs, extrai os dados, responde a perguntas e ajuda a decidir quais propostas escrever. No fim, escreve o diagnóstico do pedido de um cliente fictício.

Acesse o conteúdo formatado online: **[trainee-ia](https://pijunior-trainee.github.io/trainee-ia/).**

---

## Como entregar suas atividades (Fluxo de Fork + Pull Request)

Você **não** deve alterar os arquivos dentro de `docs/` (material didático). Todas as suas entregas ficam isoladas na sua pasta pessoal em `entregas/`.

### Padrão de entregas

| Item | Padrão |
|---|---|
| Pasta | `entregas/<seu-nome>/ia/radar/`, a mesma em todos os módulos |
| Nota | `docs/nota-m0X.md` |
| Branch | `feat/ia-m0X-<seu-nome>` |
| Commit e título do PR | `feat(ia-m0X): descrição curta` |
| Ambiente Python | `uv`, Python `>=3.12` |

`<seu-nome>` é `nome-sobrenome`, em minúsculas e sem acentos.

### Passo a passo

1. **Faça um Fork** deste repositório para a sua conta pessoal do GitHub.
2. **Clone o seu fork** e crie uma branch para o módulo que vai entregar:

   ```bash
   git clone https://github.com/<seu-usuario>/trainee-ia.git
   cd trainee-ia
   git switch -c feat/ia-m01-<seu-nome>
   ```

3. **Crie o projeto** em `entregas/<seu-nome>/ia/radar/`. Ele cresce a cada módulo:

   ```text
   entregas/<seu-nome>/ia/radar/
   ├── docs/                     # Uma nota por módulo: nota-m01.md, nota-m02.md...
   ├── src/                      # Código do Radar
   ├── tests/                    # A partir do módulo 4
   ├── entregaveis/              # Relatórios e tabelas de medição
   ├── pyproject.toml            # Dependências com uv
   └── README.md                 # Como rodar
   ```

4. **Commit e Push** seguindo Conventional Commits:

   ```bash
   git add entregas/<seu-nome>/
   git commit -m "feat(ia-m01): adiciona entrega do módulo 01"
   git push -u origin feat/ia-m01-<seu-nome>
   ```

5. **Abra um Pull Request** da sua branch para a `main` do repositório oficial da Pi Júnior, preenchendo o template de PR.
6. **No módulo seguinte, crie a nova branch a partir da anterior**, para continuar de onde parou:

   ```bash
   git switch feat/ia-m01-<seu-nome>
   git switch -c feat/ia-m02-<seu-nome>
   ```

> O entregável é **criado por você**: não há arquivo pronto para baixar.
> **Nunca crie uma pasta `.git` dentro da sua entrega** (gera um submódulo quebrado no PR). Se o desafio pedir um
> histórico Git, registre-o na nota (saída de `git log --graph --oneline --all`) ou publique o repositório à parte e
> coloque o link na nota.

> O `.env` com a sua chave **nunca** entra no Git.

### Como é o retorno

Não há nota numérica. Quem corrige olha a **completude** da entrega e deixa **comentários** sobre pontos específicos.

### Rodar a documentação localmente (com uv)

```bash
uv sync
uv run mkdocs serve
```

O site abre em `http://127.0.0.1:8000`. Para validar o build exatamente como a CI faz:

```bash
uv run mkdocs build --strict
```

### Material de apoio

O conteúdo de base (Git, GitHub, Python, lógica, `uv`, Docker, MkDocs…) e os guias de [aprofundamento](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/) (agentes, memória, avaliação…) ficam na [**Pi lib**](https://pijunior-ufmg.github.io/pi-lib/). Cada módulo indica o que ler em "Material de apoio na Pi lib".

---

### Estrutura do repositório

```text
.
├── .github/                  # Workflows de CI/Pages e template de Pull Request (entregas)
├── docs/                     # Material didático publicado no GitHub Pages (não alterar nas entregas)
│   ├── index.md              # Visão geral, preparação do ambiente e como entregar
│   ├── modelo-nota.md        # Modelo da nota e como é o retorno
│   └── modulos/              # Visão geral e módulos 1 a 5
├── data/                     # Bases fictícias e rotuladas dos desafios (não alterar nas entregas)
├── entregas/                 # Exclusivo para as entregas dos trainees via Fork + PR
├── interno/                  # Material da equipe (não publicado no site)
│   ├── template-modulo-pi.md # Template para escrever módulos
│   ├── checklist-modulo.md   # Checklist de PR para autores de módulo
│   ├── pendencias.md         # Pendências antes de publicar
│   ├── respostas-pesquisa.exemplo.md
│   ├── respostas-pesquisa.md # Gabarito (local, ignorado pelo Git)
│   └── mapa-projetos.md      # Guia de leitura dos projetos (local, ignorado pelo Git)
├── mkdocs.yml                # Configuração do MkDocs
├── pyproject.toml            # Dependências do site (uv)
├── uv.lock
└── README.md
```

> **`interno/` é material da equipe.** Não é publicado pelo MkDocs. `respostas-pesquisa.md` (gabarito) e `mapa-projetos.md` (caminhos de um repositório privado) são ignorados pelo Git e **nunca** devem ser commitados.

## Escrevendo um novo módulo

1. Copie `interno/template-modulo-pi.md` para `docs/modulos/`.
2. Preencha o frontmatter e as seções obrigatórias.
3. Adicione o módulo ao `nav` do `mkdocs.yml` e rode `uv run mkdocs build --strict`.
4. Abra o PR de autoria usando `interno/checklist-modulo.md`.

*revisao

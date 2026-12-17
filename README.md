# trainee-ia

Material didático (MkDocs, tema Material) e repositório de entregas do Programa de Trainee da diretoria de Projetos da **Pi Júnior UFMG**, trilha de **Inteligência Artificial**.

Em sete módulos, o trainee aprende a reconhecer o que cada projeto pede e constrói o **Radar** (uma automação pequena que lê páginas e PDFs), o **Balcão** (um assistente de conversa com vários agentes) e, no desafio final, uma solução própria a partir do pedido de um cliente fictício.

Acesse o conteúdo formatado online: **[trainee-ia](https://pijunior-trainee.github.io/trainee-ia/).**

---

## Como entregar suas atividades (Fluxo de Fork + Pull Request)

Você **não** deve alterar os arquivos dentro de `docs/` (material didático). Todas as suas entregas ficam isoladas na sua pasta pessoal em `entregas/`.

### Padrão de entregas

| Item | Padrão |
|---|---|
| Pasta | `entregas/<seu-nome>/ia/modulo-0X/` |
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

3. **Crie a estrutura da sua entrega** dentro de `entregas/<seu-nome>/ia/modulo-0X/`:

   ```text
   entregas/<seu-nome>/ia/modulo-0X/
   ├── docs/nota-m0X.md          # Nota em Markdown com reflexão e resposta de pesquisa
   ├── src/                      # Código ou notebooks (só se o desafio tiver código)
   ├── entregaveis/              # Artefatos, diagnósticos, prints ou exports
   ├── pyproject.toml            # Dependências com uv (só se houver código Python)
   └── README.md                 # Como reproduzir a entrega
   ```

4. **Commit e Push** seguindo Conventional Commits:

   ```bash
   git add entregas/<seu-nome>/
   git commit -m "feat(ia-m01): adiciona entrega do módulo 01"
   git push -u origin feat/ia-m01-<seu-nome>
   ```

5. **Abra um Pull Request** da sua branch para a `main` do repositório oficial da Pi Júnior, preenchendo o template de PR.

> O entregável é **criado por você**: não há arquivo pronto para baixar.
> **Nunca crie uma pasta `.git` dentro da sua entrega** (gera um submódulo quebrado no PR). Se o desafio pedir um
> histórico Git, registre-o na nota (saída de `git log --graph --oneline --all`) ou publique o repositório à parte e
> coloque o link na nota.

> Cada módulo indica qual código dos anteriores copiar para a nova pasta.
> O `.env` com a sua chave **nunca** entra no Git.

### Como a nota é avaliada

| Critério | Em desenvolvimento | Adequado | Excelente |
|---|---|---|---|
| **Funciona** | Não atende aos critérios de pronto | Atende aos critérios de pronto | Atende e trata casos especiais |
| **Entendimento** | Descreve *o que* fez | Explica *por que* fez | Compara alternativas e justifica |
| **Pesquisa** | Sem fontes ou fontes fracas | Fontes relevantes citadas | Fontes variadas, comparadas e testadas |
| **Documentação** | Difícil de reproduzir | Outra pessoa consegue reproduzir | Clara, com erros e aprendizados |
| **Autonomia** | Dependeu de ajuda para avançar | Pediu ajuda após tentar e registrar | Resolveu sozinho e ajudou outros |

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

O conteúdo de base (Git, GitHub, Python, lógica, `uv`, Docker, MkDocs…) fica na [**Pi lib**](https://pijunior-ufmg.github.io/pi-lib/). Cada módulo indica o que ler em "Material de apoio na Pi lib".

---

### Estrutura do repositório

```text
.
├── .github/                  # Workflows de CI/Pages e template de Pull Request (entregas)
├── docs/                     # Material didático publicado no GitHub Pages (não alterar nas entregas)
│   ├── index.md              # Visão geral, preparação do ambiente e como entregar
│   ├── como-escolher.md      # Guia para decidir qual solução um projeto pede
│   ├── projetos-referencia.md # Três projetos da Pi Júnior comparados
│   ├── modelo-nota.md        # Modelo da nota e critérios de avaliação
│   └── modulos/              # Visão geral e módulos 1 a 7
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

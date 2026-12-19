---
titulo: "Radar: Coletar, Extrair e Gerar"
trilha: "ia"
nivel: "intermediário"
tempo_estimado: "7 horas (estimativa inicial; validar após resolução cronometrada pelo autor)"
pre_requisitos: "Módulo 1"
autor: "Pendente: equipe de conteúdo Pi Júnior"
revisor: "Pendente: revisão humana da equipe Pi Júnior"
atualizado_em: "17/12/2026"
---

# Radar: Coletar, Extrair e Gerar

## Objetivos de aprendizagem

Ao final do módulo, o trainee será capaz de:

- Dividir uma tarefa repetitiva em etapas e decidir quais precisam de um modelo.
- Extrair dados estruturados de páginas e PDFs, com validação e indicação de onde cada dado saiu.
- Entregar um resultado que uma pessoa consiga conferir e corrigir antes de usar.

---

## 1. Mapa do conceito

### O que é

Muitos projetos de IA não conversam com ninguém. São **pipelines**: entra um material bagunçado, passa por etapas fixas e
sai algo pronto para uso. É uma linha de montagem em que quase todas as máquinas são código comum e uma delas, a que lê
texto livre, é um LLM.

```mermaid
flowchart LR
    A[Coletar<br/>código] --> B[Limpar<br/>código]
    B --> C[Extrair ou<br/>analisar<br/>modelo]
    C --> D[Validar<br/>código]
    D --> E[Revisar<br/>pessoa]
    E --> F[Entregar<br/>código]
```

### Por que importa na Pi Júnior

**Web scraping**, leitura de documentos e relatórios automáticos são pedidos comuns, com retorno rápido para o cliente.
Costumam caber em poucas centenas de linhas. A dificuldade está em outro lugar: entradas fora do padrão, dados que não
existem no documento e saídas convincentes, mas erradas.

### Como se conecta com o resto

- **Vem antes:** prompts e saída estruturada (módulo 1).
- **Vem depois:** perguntar aos documentos coletados (módulo 3), operar e testar o programa (módulo 4).

### Reconheça em outros projetos

O mesmo desenho muda de roupa conforme o projeto.

| Projeto | Como o conceito aparece |
|---|---|
| Relatório a partir de sites ([PiScout](https://github.com/gabrieldonlopes/piScout)) | Coleta páginas, converte em texto limpo, cruza com o perfil da empresa e gera um relatório. |
| Leitura de documentos ([Pi-Editais](https://pijunior-ufmg.github.io/pi-lib/poc/pieditais/)) | Extrai o texto do PDF, preenche um formulário fixo, uma pessoa revisa e o sistema gera o documento final. |
| Classificação em lote ([Pi-Delivery](https://pijunior-ufmg.github.io/pi-lib/poc/pidelivery/)) | Coleta cardápios, descarta o óbvio com regras e só manda ao modelo o que sobrou, um prato por chamada. |
| Assistente de conversa (Helper, projeto privado) | Usa a mesma extração dentro da conversa: uma frase solta vira nome do produto e quantidade. |

### Vocabulário-chave

| Termo | O que significa (em uma linha) |
|-------|--------------------------------|
| Pipeline | Sequência fixa de etapas em que a saída de uma é a entrada da outra. |
| Extração estruturada | Transformar texto livre em campos definidos. |
| Esquema (*schema*) | Descrição dos campos, tipos e valores permitidos. |
| Evidência | Trecho do original que sustenta um dado extraído. |
| Camada de texto | Texto selecionável de um PDF; uma digitalização pode não ter. |
| OCR | Reconhecimento de texto em imagens. |
| Lote | Conjunto de itens processados em uma mesma execução. |

---

## 2. Mínimo para começar

### O essencial

- **Use código onde a regra é clara.** Baixar, limpar, somar, comparar datas e montar o arquivo final não precisam de modelo.
- **Limpe antes de enviar:** menus, scripts e rodapés custam tokens e confundem o modelo.
- **Confira se há texto:** uma página vazia ou um PDF digitalizado não dá erro, e o modelo pode preencher o vazio com invenção.
- **Deixe o modelo dizer "não consta".** Um campo obrigatório sem essa opção é um convite para inventar.
- **Peça dados e deixe a aparência com o código:** o modelo preenche os campos; um template monta o relatório.
- **Peça a evidência:** com o trecho original ao lado, a conferência leva segundos, e o código verifica se o trecho existe.
- **Coletar também tem regras:** veja o `robots.txt` e os termos do site, espere entre acessos e não guarde dados pessoais sem necessidade.

Três tipos de erro que pedem correções diferentes:

| Erro | Exemplo | Onde procurar a causa |
|---|---|---|
| Omissão | O prazo está na página, mas veio vazio | Limpeza que cortou demais, texto muito longo |
| Invenção | Não há valor, mas veio R$ 10.000 | Esquema sem opção de ausência |
| Troca | Veio a data do resultado, não a do prazo | Descrição do campo ambígua |

### Preparação do ambiente

Continue na mesma pasta do Radar e acrescente as dependências:

```bash
uv add beautifulsoup4 pymupdf jinja2
```

Confira, a partir da pasta do Radar, com este programa:

```python
from pathlib import Path

import pymupdf
from bs4 import BeautifulSoup

pasta = Path("../../../../data/oportunidades")

html = (pasta / "op-01.html").read_text(encoding="utf-8")
sopa = BeautifulSoup(html, "html.parser")
for ruido in sopa(["nav", "footer", "script", "style"]):
    ruido.decompose()
limpo = sopa.get_text("\n", strip=True)
print("página:", len(html), "->", len(limpo), "caracteres")

with pymupdf.open(pasta / "op-10.pdf") as pdf:
    texto = "\n".join(pagina.get_text() for pagina in pdf)
print("pdf:", len(texto), "caracteres")
```

Resultado esperado: a página encolhe para menos da metade, e o PDF mostra algumas centenas de caracteres.

### Referências curadas

| Recurso | Tipo | Idioma | Tempo | O que aproveitar |
|---------|------|--------|-------|------------------|
| [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc.ptbr/) | documentação oficial | pt | 20 min | Busca por tags e extração de texto. |
| [PyMuPDF: Text](https://pymupdf.readthedocs.io/en/latest/recipes-text.html) | tutorial oficial | en | 10 min | "How to Extract all Document Text". |
| [Pydantic: Models](https://pydantic.dev/docs/validation/latest/concepts/models/) | documentação oficial | en | 20 min | "Nested models" e "Error handling". |
| [Introdução ao robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro?hl=pt-br) | documentação oficial | pt | 10 min | Para que serve e quais são as limitações. |
| [Pi-Editais: Tratamento com IA](https://pijunior-ufmg.github.io/pi-lib/poc/pieditais/tratamento-com-ia/) | projeto da Pi Júnior | pt | 20 min | O esquema com campos opcionais, os dois prompts e "O prompt de sistema e o esquema falam línguas diferentes". |
| [Pi-Editais: Extração de texto do PDF](https://pijunior-ufmg.github.io/pi-lib/poc/pieditais/extracao-de-pdf/) | projeto da Pi Júnior | pt | 10 min | Problemas 1 e 2: PDF digitalizado e documento maior que a janela. |

### Estou pronto para o desafio?

- [ ] Consigo explicar com minhas palavras o que o mapa do conceito descreve.
- [ ] Meu ambiente está funcionando (verificação acima).
- [ ] Sei onde consultar a documentação oficial quando travar.

---

## 3. Desafio aberto

### Contexto

Saber a área não basta. Na segunda-feira, alguém da Órion Júnior ainda abre cada chamada, copia prazo e valor para uma planilha
e tenta lembrar quais servem.

### Enunciado

Faça o **Radar** ler a pasta `data/oportunidades/`, extrair os dados de cada chamada, comparar com `data/perfil_empresa.md` e gerar
um relatório que permita à equipe decidir, em cinco minutos, quais propostas escrever.

### Requisitos e restrições

- Os campos de cada chamada são os de `esperado` em `data/oportunidades_rotuladas.jsonl`. O que não consta fica vazio, nunca inventado.
- A `area` usa as mesmas opções do módulo 1. Aproveite as regras que você já mediu.
- Prazo e valor vêm com o **trecho original** que os sustenta, e o código confere se o trecho existe no documento.
- Um arquivo com problema não interrompe os outros e aparece no relatório com o motivo.
- A recomendação separa o que é **regra** (prazo, faixa de valor), calculado em código, do que é **interpretação** (combina com o que fazemos?), feita pelo modelo com justificativa.
- A data de referência é um parâmetro. Use `2027-03-01` nos testes.
- O relatório em Markdown é montado por um template, e não escrito pelo modelo.
- Uma pessoa consegue corrigir um campo extraído e gerar o relatório de novo **sem** chamar o modelo.
- Um comando compara a extração com os rótulos e mostra acertos por campo, separando omissão, invenção e troca.
- Os rótulos servem só para medir: não entram no prompt.
- **Tempo sugerido:** 5 h 30.

### Pistas

Abra uma pista por vez, só quando estiver realmente travado.

??? tip "Pista 1: por onde começar"
    Faça três chamadas à mão, anotando de onde tirou cada dado. As dúvidas que aparecerem são as regras que faltam no esquema.

??? tip "Pista 2: uma ferramenta ou conceito útil"
    Guarde o resultado de cada etapa em um arquivo. Assim você refaz só a etapa que mudou e economiza chamadas.

??? tip "Pista 3: um ponto de atenção"
    Leia o código-fonte das páginas, não só o que o navegador mostra. E repare que nem toda página publicada é uma
    oportunidade nova, nem todo PDF tem texto.

### Critérios de pronto

- [ ] Um comando processa os 12 arquivos e gera o relatório; nenhum some sem explicação.
- [ ] A tabela de acertos por campo está na entrega, com a análise de cada erro.
- [ ] A nota explica o que aconteceu com a chamada retificada, a repetida, a digitalizada e a que tenta dar ordens ao modelo.
- [ ] Uma correção manual aparece no relatório gerado de novo.
- [ ] O desenho do pipeline, na nota, indica em cada etapa quem trabalha: código, modelo ou pessoa.
- [ ] O custo em tokens por documento e por execução está registrado.

**Para ir além (opcional):** publique as páginas em um servidor local (`python -m http.server`) e colete por HTTP, com identificação do programa e intervalo entre acessos. Só depois pense em um site real.

---

## 4. Pergunta de pesquisa

### A pergunta

Quando vale a pena usar um LLM para extrair um dado em vez de uma regra fixa, como uma expressão regular ou um seletor da página?

### Por que essa pergunta

As duas opções resolvem o mesmo pedido com custo, precisão e manutenção muito diferentes. Quem faz a proposta ao cliente precisa saber escolher e, às vezes, combinar.

### Por onde começar (opcional)

- Palavras-chave para buscar: *LLM vs regex extraction*, *structured extraction*, *hybrid extraction pipeline*

### Como responder

Escreva de 3 a 6 linhas na sua nota: a resposta com suas palavras, as fontes consultadas (com link) e, se possível, como você
testou a resposta na prática.

---

## 5. Entregável documentado

1. O resultado do desafio, conforme os critérios de pronto.
2. Uma **nota em Markdown**, `docs/nota-m02.md`, seguindo o [modelo da nota](../modelo-nota.md).

**Onde entregar:** na pasta do Radar, `entregas/<seu-nome>/ia/radar/`, por meio de um **Pull Request** do seu fork para a `main`.

- **Branch:** `feat/ia-m02-<seu-nome>`
- **Título do PR e dos commits:** `feat(ia-m02): descrição curta`

O que este módulo acrescenta à pasta:

```text
entregas/<seu-nome>/ia/radar/
├── docs/nota-m02.md
├── src/                       # coleta, limpeza, extração, regras, relatório e prompts/
└── entregaveis/               # relatório gerado, extrações salvas e tabela de acertos
```

---

Links verificados em: 17/12/2026.

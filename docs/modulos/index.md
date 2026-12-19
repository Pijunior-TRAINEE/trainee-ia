# A trilha

Um único projeto, o **Radar**, cresce a cada módulo. Ele começa classificando um anúncio de uma frase e termina lendo documentos,
respondendo a perguntas e rodando nas mãos de outra pessoa.

## Os módulos

Siga a ordem: cada módulo usa o que o anterior deixou pronto. A carga total é de cerca de **20 horas**.

| Módulo | O que o Radar ganha | Tempo |
|---|---|---|
| 1. [Fundamentos de LLM](modulo-01-fundamentos-llm.md) | Diz a área de um anúncio, com acerto medido | 4 h |
| 2. [Radar: Coletar, Extrair e Gerar](modulo-02-automacoes.md) | Lê páginas e PDFs e gera um relatório conferível | 7 h |
| 3. [RAG: Perguntar aos Documentos](modulo-03-rag.md) | Responde a perguntas e mostra a fonte | 3 h |
| 4. [Operar e Testar](modulo-04-operar-e-testar.md) | Lida com falhas, limita o gasto e avisa quando piora | 5 h |
| 5. [Diagnóstico](modulo-05-diagnostico.md) | Nada: agora é você que decide o que um cliente precisa | 1 h |

Os módulos 1 a 4 seguem o mesmo formato: mapa do conceito, mínimo para começar, desafio aberto, pergunta de pesquisa e entregável.

## O que você leva para qualquer projeto

| Pergunta | Módulo |
|---|---|
| O que o modelo precisa saber, e como sei que ele acerta? | 1 |
| Quais etapas precisam de um modelo e quais não? | 2 |
| De onde vem a informação, e como provo que é verdadeira? | 3 |
| O que acontece quando algo falha ou alguém muda o código? | 4 |
| Qual é a solução mais simples que atende a este cliente? | 5 |

## Para ir além da trilha

Estes temas ficam na Pi lib, para quando um projeto pedir. Não são necessários aqui.

- [Memória em conversas](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/ia/memoria-em-conversas/)
- [Agentes e orquestração](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/ia/agentes/)
- [Avaliação de sistemas com LLM](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/ia/avaliacao-de-sistemas-com-llm/)
- [Operação de automações](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/ia/operacao-de-automacoes/)

### Projetos conceito

Três projetos da Pi Júnior usam o que o Radar ensina, com prompts na íntegra e os erros encontrados no código:

| Projeto | O que mostra | Módulos |
|---|---|---|
| [Pi-Editais](https://pijunior-ufmg.github.io/pi-lib/poc/pieditais/) | PDF → campos validados → revisão humana → relatório | 2 |
| [Pi-Delivery](https://pijunior-ufmg.github.io/pi-lib/poc/pidelivery/tratamento-com-ia/) | Classificação de milhares de itens em lote, com checkpoint e custo medido | 2 e 4 |
| [Pi-Importadora](https://pijunior-ufmg.github.io/pi-lib/poc/piimportadora/tratamento-com-ia/) | Vários agentes pequenos, cada um com um prompt, sob uma máquina de estados | 1 e 4 |

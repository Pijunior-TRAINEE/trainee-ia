# Pendências antes de publicar

## Decisões a confirmar

- [ ] Autorização para citar o **Helper** pelo nome em um site público. Ele aparece como referência privada, só com ideias gerais.
- [ ] A POC de leitura de documentos aparece sem nome, porque o nome parece identificar um cliente. Confirmar se pode ser citada.
- [ ] Como distribuir `interno/mapa-projetos.md` (ignorado pelo Git) a quem tem acesso aos repositórios privados.
- [ ] Quem paga as chaves de API: chave da equipe com limite de gasto, chave própria ou só Ollama.
- [ ] Nome do repositório (`trainee-ia`) e URL de publicação no GitHub Pages.
- [ ] **Carga horária:** os módulos somam 74 horas sugeridas. Opção para o perfil Base: módulos 1, 2, 5 e 7, com diagnóstico e primeira versão em dupla (cerca de 40 horas). Nesse caso, ajustar os pré-requisitos do módulo 7.

## Em todos os módulos

- [ ] Preencher `autor` e `revisor` no frontmatter.
- [ ] Resolver cada desafio com cronômetro e recalibrar `tempo_estimado` (2 a 3x o tempo do autor). Os valores atuais são chutes iniciais.
- [ ] Pedir a outra pessoa que resolva e revise.
- [ ] Testar com pelo menos um trainee.
- [ ] Revisar os rótulos dos arquivos de `data/` com uma segunda pessoa.

## O que não foi verificado

- [ ] Chamadas a um modelo real: triagem (módulo 1), extração (módulo 2), agentes (módulo 4) e avaliador (módulo 6).
- [ ] Se o orçamento de 1.000 tokens do módulo 1 é viável com o modelo escolhido.

## Propostas de novas páginas na Pi lib

- [ ] Embeddings e bancos vetoriais (Qdrant).
- [ ] Testes com pytest, a partir do "Guia de Avaliação de LLMs".
- [ ] Extração de texto de PDFs e páginas, com limpeza e OCR.
- [ ] Operação de automações: tempo limite, novas tentativas e idempotência.

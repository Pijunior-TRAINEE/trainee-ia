# Pendências antes de publicar

## Decisões a confirmar

- [ ] Autorização para citar o **Helper** pelo nome em um site público. Ele aparece como referência privada, só com ideias gerais.
- [ ] A POC de leitura de documentos aparece sem nome, porque o nome parece identificar um cliente. Confirmar se pode ser citada.
- [ ] Como distribuir `interno/mapa-projetos.md` (ignorado pelo Git) a quem tem acesso aos repositórios privados.
- [ ] Quem paga as chaves de API: chave da equipe com limite de gasto, chave própria ou só Ollama.
- [ ] Nome do repositório (`trainee-ia`) e URL de publicação no GitHub Pages.
- [ ] **Publicar sem o histórico antigo.** O commit `versao completa inicial` contém `docs/projetos-referencia.md`, que descreve o fluxo de um projeto privado. Enviar esta branch, ou a `main`, publica esse commit. Ver "Como publicar", abaixo.
- [ ] **Carga horária:** 4 + 7 + 3 + 5 + 1 = 20 horas, ainda estimadas.
- [ ] **Uma pasta só para o Radar**, com um PR por módulo e branches encadeadas. Confirmar se a correção funciona bem assim.

## Em todos os módulos

- [ ] Preencher `autor` e `revisor` no frontmatter.
- [ ] Resolver cada desafio com cronômetro e recalibrar `tempo_estimado` (2 a 3x o tempo do autor). Os valores atuais são chutes iniciais.
- [ ] Pedir a outra pessoa que resolva e revise.
- [ ] Testar com pelo menos um trainee.
- [ ] Revisar os rótulos dos arquivos de `data/` com uma segunda pessoa.

## O que não foi verificado

- [ ] Chamadas a um modelo real: classificação (módulo 1), extração (módulo 2) e resposta com fonte (módulo 3). A busca do módulo 3 foi testada: o documento certo aparece entre os três primeiros nas 9 perguntas com resposta.
- [ ] Os rótulos de `anuncios_rotulados.jsonl` e `perguntas_rotuladas.jsonl`, criados nesta versão.

## Como publicar

1. Publicar a seção "Aprofundamento" da Pi lib. Os módulos apontam para ela.
2. Criar uma `main` sem o histórico antigo e conferir antes de enviar:

   ```bash
   git switch --orphan publicacao
   git checkout docs/reestrutura-trilha -- .
   git status   # não pode haver projetos-referencia.md, mapa-projetos.md nem respostas-pesquisa.md
   ```

## O que saiu da trilha

- Projeto Balcão, agentes, memória e avaliador com LLM: o conteúdo conceitual está na Pi lib; os desafios e as bases, só no commit `versao completa inicial` (local).
- `interno/mapa-projetos.md` (local) ainda cita a numeração antiga dos módulos.

## Propostas de novas páginas na Pi lib

- [ ] Extração de texto de PDFs e páginas, com limpeza e OCR.
- [ ] Testes com pytest.

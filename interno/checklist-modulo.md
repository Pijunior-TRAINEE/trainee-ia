# Checklist de pull request para autores de módulo

Use este checklist ao abrir PRs que **alteram o material didático** (`docs/`, `mkdocs.yml`, `interno/`).
Para PRs de **entrega de trainee**, vale o template padrão de `.github/PULL_REQUEST_TEMPLATE.md`.

Para abrir um PR de autoria com este texto: copie o conteúdo abaixo na descrição do PR.

```markdown
## O que muda

<!-- Descreva o módulo ou a correção. Título do PR no padrão `docs(<trilha>-m0X): descrição`. -->

## Definição de pronto do módulo

- [ ] Objetivos, pré-requisitos, tempo estimado e checklist de saída preenchidos.
- [ ] O que já existe na Pi lib está referenciado, e não reescrito.
- [ ] O desafio foi resolvido e testado por alguém que não o escreveu.
- [ ] `uv run mkdocs build --strict` passa (valida links internos; links externos são conferidos à mão e a data fica no rodapé do módulo).
- [ ] A revisão cruzada foi aprovada.
```

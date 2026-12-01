# politica-de-privacidade-agronorte

## Pull Requests e Issues

- Criar, preparar ou revisar PR, ou abrir issue: carregue a skill **`abrir-pr`**
  (`.claude/skills/abrir-pr/SKILL.md`). Ela traz título, descrição, associação com
  issue e o critério dos labels.
- **Todo PR e toda issue levam exatamente um label de cada grupo: `type:*`, `work:*` e
  `impact:*`** (padrão da organização, o mesmo do `yard-control`). É por eles que as
  atividades são identificadas e medidas. Passe-os na criação
  (`gh pr create --label "type:...,work:...,impact:..."`, `gh issue create --label ...`);
  em PR ou issue que já existe sem eles, `gh pr edit`/`gh issue edit --add-label`.
- PR que fecha uma issue repete os três labels dela.
- Nunca invente `work:*` ou `impact:*`: se o contexto não deixar claro, pergunte ao
  desenvolvedor. Use só os labels que já existem; não crie label novo.
- PR com base `main` e `--assignee @me`. Não faça merge sem instrução explícita.

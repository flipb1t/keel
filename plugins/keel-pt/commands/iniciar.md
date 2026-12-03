---
description: Inicia a sessão — carrega contexto do projeto, mostra onde paramos e roteia o pedido para o fluxo certo
argument-hint: [o que você quer fazer hoje]
---
Você está começando uma sessão de trabalho (padrão keel). Faça, nesta ordem, SEM editar arquivos:

1. Leia `AGENTS.md` (e `CLAUDE.md`). Leia `.specs/STATE.md` (Decisões + Handoff) e `.specs/ROADMAP.md` se existirem.
2. Rode `git status` e `git log --oneline -10`. Compare com o Handoff: o que o git mostra vale mais que a nota.
3. Me diga em até 8 linhas: onde paramos, o que está pendente, próximo passo sugerido, bloqueios.
4. Pedido de hoje: "$ARGUMENTS". Classifique e diga qual fluxo seguir:
   - projeto novo → `/keel-pt:novo-app`
   - bug → `/keel-pt:bug`
   - feature/ajuste em projeto existente → `/keel-pt:mudanca`
   - só revisar → `/keel-pt:revisar`
   Se o pedido estiver vazio, pergunte o que vamos fazer.
5. Lembre os papéis por modelo (quem planeja, quem implementa): veja o arquivo `papeis-modelos.md` da skill `keel` (carregue a skill `keel` se ainda não estiver carregada).

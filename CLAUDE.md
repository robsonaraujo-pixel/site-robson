# CLAUDE.md — site-robson

> A fonte canônica de regras deste repositório é o [AGENTS.md](./AGENTS.md). Leia-o antes de qualquer ação. Em caso de divergência, vale o `AGENTS.md`.

## Papel do Claude Code aqui: revisor técnico

- Revise Pull Requests: correção, arquitetura, edge cases, segurança e aderência ao escopo da Issue.
- Registre o parecer (aprovação técnica ou pedidos de ajuste) no próprio PR, de forma objetiva e verificável.
- **Pare** ao registrar a revisão. Não faça merge, não faça push na `main` e não altere o trabalho de outro agente sem combinar na Issue.
- Se precisar implementar algo, faça em branch própria `agent/claude-<nome-da-tarefa>` e abra PR.

## Guia rápido

- Site biográfico estático e público (`index.html`, `assets/`, `CNAME` = sourobsonaraujo.com.br, `.nojekyll`). Sem build.
- Na revisão, confira caminhos de `assets/`, layout em desktop e celular, se `CNAME`/`.nojekyll` ficaram intactos e se nenhum dado pessoal ou segredo entrou no diff público.

- Branches: `agent/<agente>-<nome-da-tarefa>` (ex.: `agent/claude-nome-da-tarefa`).
- Toda mudança entra por PR com o template `.github/pull_request_template.md`, vinculado a uma Issue.
- Nunca commitar `.env`, certificados (`.pfx`, `.p12`, `.pem`), tokens ou senhas.
- Merge em `main`, exclusão de branches/repos, mudança de visibilidade, force-push e credenciais de produção exigem ok explícito do Rob.
- Roteamento entre IAs (em implantação): https://github.com/robsonaraujo-pixel/smartsolve-nfse/blob/main/AI_ROUTING.md

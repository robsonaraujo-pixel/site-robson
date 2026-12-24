# AGENTS.md — site-robson

> Regras para qualquer agente de IA (Codex, ChatGPT, Grok Build, Claude/Claude Code e agentes do Rob) que trabalhe neste repositório. Este é o documento canônico de governança; o `CLAUDE.md` aponta para cá.

## Visão geral

**Site biográfico público** de Robson Araújo, publicado como site estático com domínio próprio `sourobsonaraujo.com.br` (arquivo `CNAME`). É um único `index.html` com a pasta `assets/` (fotos e logos). O arquivo `.nojekyll` indica publicação estática pelo GitHub Pages sem processamento Jekyll. Não há `package.json`, build nem dependências.

Como o repositório é **público**, qualquer arquivo commitado fica visível para qualquer pessoa.

- Repositório: `robsonaraujo-pixel/site-robson` (público)
- Branch principal: `main`

## Estrutura do repositório

```
.nojekyll
CNAME               # sourobsonaraujo.com.br
README.md
index.html          # página biográfica (HTML com CSS embutido)
assets/             # fotos e logos usados pela página
.gitignore
```

Para visualizar, abra `index.html` no navegador ou sirva a pasta com um servidor estático local.

## Convenções

- Mantenha o site estático: não introduza build, framework ou dependências sem Issue aprovada.
- Preserve os caminhos relativos de `assets/` usados pelo `index.html`.
- Não altere `CNAME` (domínio) nem `.nojekyll` sem ok explícito do Rob.
- Conteúdo biográfico (textos, fotos, família) só muda se a Issue pedir.
- Como a `main` pode estar ligada à publicação, trate qualquer merge nela como mudança em produção.
- Valide visualmente a página no navegador (desktop e celular) antes de abrir o PR e descreva o que conferiu.

## Matriz de papéis das IAs (onde cada uma começa e onde para)

| Papel | Quem | Onde começa | Onde para |
|---|---|---|---|
| **Constrói código** | Codex / Grok Build | Pega uma Issue atribuída, cria a branch `agent/codex-<tarefa>` ou `agent/grok-build-<tarefa>` a partir da `main` e implementa features, refatorações, testes e correções. | Ao abrir um PR validado (testes/checagens executados e descritos no PR). Não faz merge. |
| **Revisa** | Claude Code | Lê o PR aberto, o diff, a Issue vinculada e este arquivo. Faz code review técnico: arquitetura, edge cases, segurança. | Ao registrar a revisão ou aprovação técnica no PR. Não implementa a própria revisão sem nova Issue e não faz merge. |
| **Governa** | Engenheiro GitHub | Cuida de repositórios, branches, Issues, templates, documentação de contexto, segurança e higiene de PRs. | Pausa e pede ok explícito do Rob antes de merge em `main` ou de qualquer ação irreversível. |
| **Coordena fluxos** | Engenheiro de Processos | Quebra demandas em Issues com objetivo e critérios de aceite, define o agente responsável e orquestra integrações. | Na passagem de bastão entre agentes, registrada na Issue ou no PR. |

Regra geral: uma Issue = um agente responsável = uma branch. Antes de começar, confira as Issues e PRs abertos para não editar a mesma área que outro agente.

## Padrão obrigatório de branches por agente

Formato: `agent/<agente>-<nome-da-tarefa>`, em minúsculas, com hífens.

- `agent/codex-<nome-da-tarefa>` (ex.: `agent/codex-nome-da-tarefa`)
- `agent/grok-build-<nome-da-tarefa>` (ex.: `agent/grok-build-nome-da-tarefa`)
- `agent/claude-<nome-da-tarefa>` (ex.: `agent/claude-nome-da-tarefa`)
- `agent/github-<nome-da-tarefa>` (ex.: `agent/github-nome-da-tarefa`)
- `agent/processos-<nome-da-tarefa>` (ex.: `agent/processos-nome-da-tarefa`)

- Toda branch de tarefa sai da `main` atualizada.
- Nunca faça commit ou push direto na `main`. Toda mudança entra por Pull Request.
- Branches antigas fora desse padrão (ex.: `codex/...`, `feat/...`) continuam válidas até serem concluídas; não as renomeie nem apague sem ok do Rob.

## Fluxo de trabalho

1. A demanda vira uma **Issue** (use os templates em `.github/ISSUE_TEMPLATE/`) com objetivo, contexto, critérios de aceite e agente responsável.
2. O agente construtor cria sua branch no padrão acima e trabalha só no escopo da Issue.
3. O agente abre um **Pull Request** para `main` usando `.github/pull_request_template.md`, vinculado à Issue.
4. Claude Code revisa tecnicamente e registra o parecer no PR.
5. O **merge em `main` só acontece com ok explícito do Rob**.

## Roteamento entre IAs

Para saber qual IA acionar para cada tipo de demanda, consulte o documento central (em implantação):
https://github.com/robsonaraujo-pixel/smartsolve-nfse/blob/main/AI_ROUTING.md

## Segurança

- **Nunca** commitar `.env` (nem variações como `.env.local`), certificados digitais (`.pfx`, `.p12`, `.pem`, `.key`), tokens, senhas, chaves de API ou dados reais de clientes.
- Segredos ficam apenas no cofre de segredos do ambiente ou em um `.env` local não versionado. Use os arquivos de exemplo (`.env.example`) só com placeholders.
- Se encontrar um segredo versionado, pare e avise o Engenheiro GitHub e o Rob. Não copie o valor para chat, Issue ou PR.
- O repositório é **público**: qualquer dado pessoal, contato privado ou segredo commitado fica exposto. Revise o diff com atenção redobrada.

## O que não mexer sem ok explícito do Rob

- Merge em `main` (ou em qualquer branch de produção).
- Excluir branches com trabalho ativo, ou excluir repositórios.
- Alterar a visibilidade do repositório (privado ↔ público).
- Force-push ou reescrever histórico.
- Alterar permissões de acesso ou colaboradores.
- Credenciais, segredos e configurações de produção.
- Desativar proteções, guardas de segurança ou testes.

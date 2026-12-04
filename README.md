# 🔥 .github — Doom-RPG

Repositório de configuração da organização **Doom-RPG** no GitHub.
Ele guarda o perfil público da organização, os arquivos padrão que todos os
repositórios herdam automaticamente e as **automações compartilhadas** (workflows
reutilizáveis e modelos de workflow).

> ℹ️ Este repositório é **público** por exigência do GitHub (é isso que exibe o perfil,
> distribui os arquivos padrão e libera os workflows reutilizáveis). Por isso, **nada interno**
> deve ser colocado aqui: sem segredos, tokens ou dados de jogadores.

---

## 📁 Estrutura

```
.github/                              (raiz deste repositório)
├── profile/
│   └── README.md                     # Página pública da organização
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml                # Formulário de bug
│   ├── feature_request.yml           # Formulário de sugestão de funcionalidade
│   ├── tarefa.yml                    # Formulário de tarefa / backlog
│   ├── regra_conteudo.yml            # Proposta ou correção de regra do Protocolo Argent
│   └── config.yml                    # Desativa issues em branco, aponta para segurança e docs
├── PULL_REQUEST_TEMPLATE.md          # Checklist padrão de Pull Request
├── SECURITY.md                       # Política de segurança e relato privado
├── .github/
│   ├── dependabot.yml                # Atualiza as actions DESTE repositório
│   └── workflows/
│       ├── ci-node.yml               # ♻️ Reutilizável: testes + build (Node/Vite)
│       ├── release-node.yml          # ♻️ Reutilizável: versão automática + Release
│       ├── auto-assign.yml           # ♻️ Reutilizável: atribui responsável a issue/PR
│       └── validate.yml              # CI deste repositório (actionlint + formulários)
├── workflow-templates/               # Modelos que aparecem em "Actions → New workflow"
│   ├── ci.yml / ci.properties.json
│   ├── release.yml / release.properties.json
│   └── auto-assign.yml / auto-assign.properties.json
├── templates/
│   └── dependabot.yml                # Modelo para copiar em cada repositório
└── README.md                         # Este arquivo
```

## 🧭 O que cada parte faz

| Arquivo | Efeito |
|---|---|
| `profile/README.md` | Vira a página inicial em `github.com/Doom-RPG` |
| `ISSUE_TEMPLATE/` | Formulários padrão de issue em todo repositório que não tiver os seus |
| `PULL_REQUEST_TEMPLATE.md` | Checklist padrão em todo PR (testes, regras, segredos) |
| `SECURITY.md` | Exibido na aba **Security** dos repositórios; diz como reportar uma falha em privado |
| `.github/workflows/*-node.yml`, `auto-assign.yml` | Workflows reutilizáveis (`workflow_call`) chamados pelos outros repositórios |
| `workflow-templates/` | Modelos prontos em **Actions → New workflow → By Doom-RPG** |
| `.github/workflows/validate.yml` | Bloqueia PR que quebre YAML de workflow, formulário ou template |

Um repositório pode substituir qualquer arquivo padrão criando o seu próprio
(por exemplo, `.github/PULL_REQUEST_TEMPLATE.md` dentro dele). O arquivo local tem prioridade.

## ⚙️ Automações

### ♻️ CI — `ci-node.yml`

Instala dependências com `npm ci`, roda `npm run test:coverage`, roda `npm run build` e guarda
a cobertura como artifact por 7 dias.

```yaml
# .github/workflows/ci.yml no repositório de código
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  ci:
    uses: Doom-RPG/.github/.github/workflows/ci-node.yml@main
```

| Input | Padrão | Para quê |
|---|---|---|
| `node-version` | `22` | Versão do Node |
| `working-directory` | `.` | Pasta do `package.json` |
| `test-script` | `test:coverage` | Script de testes (vazio pula) |
| `build-script` | `build` | Script de build (vazio pula) |
| `coverage-path` | `coverage/` | Pasta da cobertura |

### 🚀 Release — `release-node.yml`

Cada push na `main` gera um Release `vX.Y.Z` com o build zipado
(`<repositório>-vX.Y.Z.zip`) e notas geradas a partir dos PRs.

- **Versão:** o `package.json` define `major.minor`; o patch sobe sozinho a partir da última
  tag `vX.Y.*`. Para subir minor/major, mude a versão para `X.Y.0` no PR.
- **Gate:** os testes rodam antes; se falharem, nada é publicado.
- **Sincronia:** depois do Release, a versão publicada é gravada de volta no `package.json`
  (e no `package-lock.json`) das branches de `sync-branches`, com commit `[skip ci]`.
- **Ensaio:** rodando por `workflow_dispatch` fora da `main`, gera o zip como artifact, sem tag.

```yaml
# .github/workflows/release.yml no repositório de código
name: Release
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: write
jobs:
  release:
    uses: Doom-RPG/.github/.github/workflows/release-node.yml@main
    with:
      sync-branches: "main"
```

> Se a `main` tiver proteção de branch que bloqueie o `github-actions[bot]`, o passo de
> sincronia só deixa um aviso no log; o Release sai normalmente.

### 👤 Auto Assign — `auto-assign.yml`

Atribui um responsável a cada issue ou PR aberto. Veja o modelo em
[`workflow-templates/auto-assign.yml`](workflow-templates/auto-assign.yml).

### 🤖 Dependabot

O GitHub **não herda** o `dependabot.yml`. Copie [`templates/dependabot.yml`](templates/dependabot.yml)
para `.github/dependabot.yml` em cada repositório de código: npm semanal (minor/patch agrupados,
majors separados) e GitHub Actions mensal.

## ➕ O que **não** é herdado daqui

Estes itens precisam existir em **cada repositório** de código:

- `dependabot.yml` (use o modelo em `templates/`)
- Os workflows que **chamam** os reutilizáveis (use os modelos em `workflow-templates/`)
- `CODEOWNERS`
- `.gitignore` com `.env`, `node_modules`, `dist` e `coverage`
- Labels usadas pelos formulários: `bug`, `triage`, `enhancement`, `tarefa`, `regra`,
  `needs-rules-review`, `dependencies`, `ci`, `frontend`

## 🔐 Configuração necessária na organização

1. Este repositório precisa ser **público** (perfil e workflows reutilizáveis dependem disso).
2. **Settings → Actions → General** da organização: permitir as actions usadas
   (`actions/*`, `softprops/action-gh-release`, `pozil/auto-assign-issue`).
3. Nos repositórios com Release: **Settings → Actions → General → Workflow permissions**
   com leitura e escrita, ou mantenha o `permissions: contents: write` no workflow chamador.

## ✏️ Como alterar

1. Crie uma branch a partir da `main`.
2. Edite o arquivo e abra um Pull Request.
3. Espere o **Validar configuração** passar e confira que não há dado sensível.
4. Faça o merge. A mudança vale para os outros repositórios assim que chega na `main`
   (os workflows chamam `@main`).

## 🔗 Links

- Organização: [github.com/Doom-RPG](https://github.com/Doom-RPG)
- Política de segurança: [SECURITY.md](SECURITY.md)

---

<sub>Doom-RPG · Projeto de fã, sem fins comerciais</sub>

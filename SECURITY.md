# Política de Segurança

O **Portal Argent** e os demais repositórios da organização **Doom-RPG** são um projeto de fã,
sem fins comerciais. Mesmo assim, guardamos fichas e dados dos jogadores, então levamos a
segurança a sério.

## 🔒 Como reportar uma vulnerabilidade

Se você encontrou uma falha de segurança em qualquer repositório da organização:

1. **Não abra uma issue pública** nem comente em PRs.
2. Use o relato privado do GitHub no repositório afetado:
   **Security → Report a vulnerability**.
3. Descreva o que encontrou, onde (repositório, arquivo ou rota), como reproduzir e o impacto
   que você imagina.

Responderemos em até **7 dias corridos** confirmando o recebimento e, depois da análise,
informaremos o plano de correção.

## ⚠️ Se você encontrar uma credencial exposta

Tokens, chaves de API ou senhas visíveis em código, histórico de commits, logs ou imagens:

1. **Revogue ou gere uma nova credencial imediatamente** no serviço de origem.
2. Só depois remova o segredo do repositório.
3. Avise pelo relato privado acima, para que o histórico seja revisado.

Apagar o arquivo **não basta**: o segredo continua no histórico do Git.

## 🧾 Dados dos jogadores

- Fichas, nomes e fotos de jogadores **nunca** entram em commits, issues, capturas de tela ou logs.
- Use nomes e imagens fictícios em testes e exemplos.

## 🛡️ Boas práticas do projeto

- Segredos ficam em variáveis de ambiente ou **GitHub Secrets**, nunca no código.
- O arquivo `.env` está sempre no `.gitignore`.
- Autenticação em duas etapas recomendada para todos os membros da organização.
- Dependabot e verificação de segredos ativos nos repositórios.
- Actions de terceiros fixadas por versão (ou SHA) e atualizadas pelo Dependabot.

## 📌 Escopo

Esta política vale para todos os repositórios da organização **Doom-RPG**.
Não há programa de recompensas (*bug bounty*).

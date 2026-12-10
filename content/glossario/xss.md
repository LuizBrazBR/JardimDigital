---
title: XSS
---

> [!abstract] Definição
> **Ataque que permite executar conteúdo malicioso no contexto de uma página vulnerável.** Pode usar as permissões que a página tem no navegador da vítima.

Uma página que trata um comentário recebido como código executável pode abrir espaço para esse ataque. `HttpOnly` impede a leitura do cookie pela interface de cookies do JavaScript, mas não impede todas as ações que o código malicioso pode executar. Ver a aula [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|5.5 Cookies, sessão e uma introdução a CORS]].

## De onde vem a palavra

É a abreviação inglesa de *Cross-Site Scripting*, aproximadamente “execução de scripts entre sites”. O X representa *cross*. O nome histórico não limita os ataques atuais a código que venha de outro site: o conteúdo malicioso também pode estar armazenado na própria aplicação.

Fontes: [MDN, XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) · [MDN, glossário de XSS](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting)

---
title: CSRF
---

> [!abstract] Definição
> **Ataque que induz o navegador de um usuário autenticado a enviar uma ação indesejada a uma aplicação.** Pode explorar credenciais que o navegador envia automaticamente, como cookies.

Um site malicioso pode tentar provocar uma alteração na conta de alguém conectado a outro site. Restringir cookies com `SameSite` ajuda, e a aplicação pode exigir um token contra CSRF para verificar a ação. Bloquear a leitura da resposta por CORS não garante impedir o envio do pedido. Ver a aula [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|5.5 Cookies, sessão e uma introdução a CORS]].

## De onde vem a palavra

É a sigla inglesa de *Cross-Site Request Forgery*, “falsificação de requisição entre sites”. O nome descreve um pedido provocado por outro site, que a aplicação pode confundir com uma ação desejada pelo usuário.

Fontes: [MDN, CSRF](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)

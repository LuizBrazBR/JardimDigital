---
title: Rotação de token
---

> [!abstract] Definição
> **Substituição de um token por um novo, invalidando o anterior.** Na rotação de refresh tokens, o serviço entrega outro token de renovação a cada renovação do acesso.

Por exemplo: o aplicativo apresenta `renovacao-1`, recebe um novo token de acesso e também `renovacao-2`. Guarda o segundo para a próxima renovação; o primeiro deixa de ser aceito. Isso acontece sem pedir outro login ao usuário. O servidor mantém a relação entre os valores para ajudar a detectar a reutilização de tokens antigos, que pode indicar uma cópia roubada. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

Do latim *rotatio*, relacionado ao ato de rodar. Em português, rotação também pode indicar uma sucessão ou alternância. No uso técnico descrito aqui, um valor novo ocupa o lugar do anterior; a expressão em inglês é *refresh token rotation*.

Fontes: [Wikcionário — rotação](https://pt.wiktionary.org/wiki/rotação) · [RFC 9700 — rotação de tokens de renovação](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2)

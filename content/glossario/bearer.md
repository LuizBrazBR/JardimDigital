---
title: Bearer
---

> [!abstract] Definição
> **Esquema de autenticação HTTP em que o cliente apresenta um token que possui.**

Em `Authorization: Bearer token-exemplo`, o cliente informa o esquema e o valor. A API verifica se o token é válido para o acesso solicitado. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

O token pode expirar e ter permissões limitadas. Bearer não exige JWT nem define o fluxo de login: define a apresentação da credencial. Quem obtiver uma cópia válida poderá apresentá-la, por isso o token precisa ser protegido. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

Em inglês, *bearer* significa “portador”. Vem de *bear*, “carregar”, com *-er*, que indica quem pratica a ação. Em HTTP, o nome faz referência a quem apresenta o token.

Fontes: [Wiktionary, bearer](https://en.wiktionary.org/wiki/bearer) · [RFC 6750, Authorization](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1)

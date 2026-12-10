---
title: Authorization
---

> [!abstract] Definição
> **Cabeçalho de requisição HTTP usado pelo cliente para apresentar uma credencial.**

Em `Authorization: Bearer token-exemplo`, `Bearer` é o esquema e `token-exemplo` representa o token. O servidor pode usar a credencial para reconhecer a conta antes de conferir a permissão. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

No Basic, o cliente apresenta usuário e senha codificados em Base64; no Bearer, apresenta um token. O nome do cabeçalho não elimina a etapa de conferir permissões. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

Em inglês, *authorization* é “autorização”. A palavra pertence à família de *authorize*, verbo usado para conceder permissão. No HTTP, esse nome identifica o cabeçalho pelo qual a credencial é apresentada.

Fontes: [Wiktionary, authorization](https://en.wiktionary.org/wiki/authorization) · [RFC 9110, Authorization](https://www.rfc-editor.org/rfc/rfc9110.html#section-11.6.2)

---
title: Basic
---

> [!abstract] Definição
> **Esquema de autenticação HTTP que apresenta usuário e senha codificados em Base64.** O cliente envia o resultado depois de `Basic` no cabeçalho `Authorization`.

Para `admin:senha123`, o valor é `Basic YWRtaW46c2VuaGExMjM=`. A codificação é reversível sem chave; use HTTPS para proteger a transmissão. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

Do inglês *basic*, “básico”, formado de *base* com o sufixo *-ic*. Na autenticação HTTP, é o nome do esquema simples baseado em usuário e senha, definido atualmente pela RFC 7617.

Fontes: [Wiktionary, basic](https://en.wiktionary.org/wiki/basic) · [RFC 7617, Basic](https://www.rfc-editor.org/rfc/rfc7617.html#section-2)

---
title: WWW-Authenticate
---

> [!abstract] Definição
> **Cabeçalho de resposta HTTP que indica as formas de autenticação aceitas para o recurso pedido.**

Uma resposta `401` deve enviar pelo menos uma forma aceita. `WWW-Authenticate: Bearer` indica que o cliente pode apresentar um token no esquema `Bearer`. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

No desafio `WWW-Authenticate: Basic realm="Equipe"`, Basic informa o esquema e `realm` nomeia a área de proteção. O cliente apresenta a credencial em outro cabeçalho, Authorization, no pedido seguinte. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

`WWW` vem de *World Wide Web*. *Authenticate* é “autenticar”, no sentido de conferir a identidade. Juntos, os termos dão nome ao cabeçalho pelo qual o servidor indica como o cliente pode se autenticar.

Fontes: [RFC 9110, WWW-Authenticate](https://www.rfc-editor.org/rfc/rfc9110.html#section-11.6.1) · [W3C, World Wide Web](https://www.w3.org/History/19921103-hypertext/hypertext/WWW/TheProject.html) · [Cambridge Dictionary, authenticate](https://dictionary.cambridge.org/dictionary/english/authenticate)

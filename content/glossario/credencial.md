---
title: Credencial
---

> [!abstract] Definição
> **Informação apresentada para comprovar uma identidade ou um direito de acesso.**

Uma API pode exigir, por exemplo, um token de acesso. Para um recurso protegido, a ausência de uma credencial válida pode levar a `401`. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

Em Basic, a credencial apresenta usuário e senha codificados; em Bearer, apresenta um token. Ambos precisam de proteção durante o transporte e nos sistemas que os manuseiam. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

A palavra vem do italiano *credenziale*, usada para algo que dá crédito ou comprova um direito. Em informática, a ideia se aplica à informação que o sistema recebe e verifica.

Fontes: [Priberam, credencial](https://dicionario.priberam.org/credencial) · [RFC 9110, 401](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.2)

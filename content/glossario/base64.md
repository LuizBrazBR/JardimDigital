---
title: Base64
---

> [!abstract] Definição
> **Codificação que representa dados usando um alfabeto de 64 caracteres.** Pode usar `=` no final como preenchimento; não exige chave secreta para recuperar os dados.

Codificar é converter para a representação; decodificar é fazer a conversão inversa. No Basic, `admin:senha123` vira `YWRtaW46c2VuaGExMjM=`. Essa transformação não criptografa a senha. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

O nome técnico combina *base* com o número 64, referente às 64 posições do alfabeto de representação. A RFC 4648 descreve esse alfabeto e o preenchimento. O sinal `=` é adicional: não é um dos 64 caracteres usados para representar os dados.

Fontes: [RFC 4648, Base64](https://www.rfc-editor.org/rfc/rfc4648.html#section-4) · [MDN, Base64](https://developer.mozilla.org/en-US/docs/Glossary/Base64)

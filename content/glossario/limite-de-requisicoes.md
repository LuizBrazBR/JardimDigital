---
title: Limite de requisições
---

> [!abstract] Definição
> **Regra que restringe quantas requisições um cliente pode fazer em determinado intervalo.**

Por exemplo, um serviço pode aceitar dez pedidos por minuto e responder `429 Too Many Requests` quando o cliente passa desse limite. Ver a aula [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|4.1 As classes de status code: 1xx a 5xx]].

Quando a API responde `429`, o cabeçalho `Retry-After` pode informar quando será possível tentar novamente. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

## De onde vem a palavra

*Limit*, em inglês, veio pelo francês antigo do latim *līmes*, “fronteira”. Na expressão inglesa *rate limit*, *rate* é a frequência medida por tempo, como pedidos por minuto. A fronteira passa a ser o máximo permitido nesse intervalo.

Fontes: IETF: [RFC 6585, 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) · Wiktionary: [limit](https://en.wiktionary.org/wiki/limit), [rate](https://en.wiktionary.org/wiki/rate)

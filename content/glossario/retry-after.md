---
title: Retry-After
---

> [!abstract] Definição
> **Cabeçalho de resposta HTTP que indica quanto esperar antes de uma próxima requisição.**

`Retry-After: 30` indica 30 segundos. O valor também pode ser uma data e hora. Pode acompanhar `429 Too Many Requests` ou `503 Service Unavailable`. Ver a aula [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|4.1 As classes de status code: 1xx a 5xx]].

## De onde vem a palavra

Em inglês, *retry* é “tentar de novo”, de *re-* e *try*. *After* é “depois” e vem do inglês antigo *æfter*. O nome do cabeçalho pode ser lido como “tente de novo depois”.

Fontes: IETF: [RFC 9110, Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3) · Wiktionary: [retry](https://en.wiktionary.org/wiki/retry), [after](https://en.wiktionary.org/wiki/after)

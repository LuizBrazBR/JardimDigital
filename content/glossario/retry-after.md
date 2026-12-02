---
title: Retry-After
---

> [!abstract] Definição
> **Cabeçalho de resposta HTTP que indica quanto esperar antes de uma próxima requisição.**

`Retry-After: 30` indica 30 segundos. O valor também pode ser uma data e hora. Pode acompanhar `429 Too Many Requests` ou `503 Service Unavailable`. Ver a aula [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|4.1 As classes de status code: 1xx a 5xx]].

Em uma resposta `429` com `Retry-After: 60`, espere 60 segundos após receber a resposta. A mesma consulta pode ser feita depois da espera, se continuar necessária. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

Em uma resposta `503` com `Retry-After: 120`, os 120 segundos indicam a espera sugerida enquanto o serviço está temporariamente indisponível. Ver a aula [[programacao/protocolos-da-web/modulo-4/05-5xx-e-a-escolha-do-status-certo|4.5 5xx e a escolha do status certo]].

## De onde vem a palavra

Em inglês, *retry* é “tentar de novo”, de *re-* e *try*. *After* é “depois” e vem do inglês antigo *æfter*. O nome do cabeçalho pode ser lido como “tente de novo depois”.

Fontes: IETF: [RFC 9110, Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3) · Wiktionary: [retry](https://en.wiktionary.org/wiki/retry), [after](https://en.wiktionary.org/wiki/after)

---
title: If-None-Match
---

> [!abstract] Definição
> **Cabeçalho de requisição HTTP que permite condicionar o pedido a nenhuma das etiquetas enviadas coincidir com a etiqueta atual.** Em um `GET` de conferência do cache, uma coincidência leva a uma resposta `304` sem corpo.

Com `If-None-Match: "v1"`, o servidor compara `"v1"` com o `ETag` da versão atual. Ver a aula [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|4.3 3xx: redirecionamentos]].

## De onde vem a palavra

O nome vem do inglês *if* (“se”), *none* (“nenhuma”) e *match* (“coincidir”). O verbo *match* vem de um termo do inglês antigo associado a par ou companheiro. No nome do cabeçalho, a ideia é verificar se nenhuma das etiquetas listadas coincide com a atual.

Fontes: [RFC 9110, If-None-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2) · [Wiktionary, match](https://en.wiktionary.org/wiki/match#English)

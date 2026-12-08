---
title: If-Modified-Since
---

> [!abstract] Definição
> **Cabeçalho de requisição HTTP que condiciona a transferência à existência de alteração posterior à data informada.** Em um GET, permite receber `304` sem corpo quando não houve alteração posterior.

O cliente pode devolver a data recebida em [[glossario/last-modified|Last-Modified]]. A comparação por data tem precisão de segundos; se o pedido também trouxer `If-None-Match`, a condição por etiqueta tem precedência. Ver a aula [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|5.3 Cache: Cache-Control, ETag e o 304]].

## De onde vem a palavra

Do inglês *if* (“se”), *modified* (“modificado”) e *since* (“desde”): “se foi modificado desde”. *Since* passou pelo inglês médio; aqui introduz o instante usado como referência para a condição HTTP.

Fontes: [MDN, If-Modified-Since](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/If-Modified-Since) · [Wiktionary, since](https://en.wiktionary.org/wiki/since#English)

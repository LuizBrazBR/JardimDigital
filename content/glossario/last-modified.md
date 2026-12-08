---
title: Last-Modified
---

> [!abstract] Definição
> **Cabeçalho HTTP de resposta que informa quando a versão enviada ou consultada foi alterada pela última vez, segundo o servidor.**

Um [[glossario/head|HEAD]] pode trazer a data de modificação de um arquivo sem transferir seu corpo. `GMT` vem do inglês *Greenwich Mean Time*, o horário de referência usado na data HTTP. Ver a aula [[programacao/protocolos-da-web/modulo-3/04-delete-head-e-options-remover-e-consultar|3.4 DELETE, HEAD e OPTIONS: remover e consultar]].

O cliente pode devolver a data em [[glossario/if-modified-since|If-Modified-Since]] para conferir uma cópia. Essa data tem precisão de segundos e pode ser menos adequada que uma etiqueta para distinguir alterações muito próximas. Ver a aula [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|5.3 Cache: Cache-Control, ETag e o 304]].

## De onde vem a palavra

O nome inglês combina *last*, «mais recente», e *modified*, «modificado», do verbo *modify*. A expressão identifica a data da última alteração informada pelo servidor.

Fontes: [RFC 9110, Last-Modified](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.8.2) · [RFC 9110, data HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#section-5.6.7) · [Wiktionary, last](https://en.wiktionary.org/wiki/last#English) · [Wiktionary, modify](https://en.wiktionary.org/wiki/modify#English)

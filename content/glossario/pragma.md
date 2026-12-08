---
title: Pragma
---

> [!abstract] Definição
> **Cabeçalho HTTP antigo cujo uso `Pragma: no-cache` em requisições servia à compatibilidade com caches HTTP/1.0.** Em respostas, não tem significado definido como substituto de Cache-Control.

Em configurações atuais, use [[glossario/cache-control|Cache-Control]] para expressar as regras de cache. Pragma ainda pode aparecer em mensagens de sistemas antigos. Ver a aula [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|5.3 Cache: Cache-Control, ETag e o 304]].

## De onde vem a palavra

O inglês técnico *pragma* designa uma instrução ou orientação para um programa. O Wiktionary registra a relação com *pragmatic* e com o grego *prâgma*, “ato” ou “coisa feita”. No HTTP, o nome foi empregado para um campo de instruções; seu uso histórico de cache ficou associado a `no-cache`.

Fontes: [RFC 9111, Pragma](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.4) · [Wiktionary, pragma](https://en.wiktionary.org/wiki/pragma#English)

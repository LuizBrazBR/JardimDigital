---
title: Expires
---

> [!abstract] Definição
> **Cabeçalho de resposta HTTP que indica a data e hora após as quais a resposta é considerada vencida para fins de cache.** Se houver `Cache-Control: max-age`, essa duração tem precedência sobre Expires.

Por exemplo, `Expires: Tue, 08 Dec 2026 12:01:00 GMT` informa um instante, enquanto `max-age=60` informa uma duração em segundos. Ver a aula [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|5.3 Cache: Cache-Control, ETag e o 304]].

Dentro de `Set-Cookie`, `Expires` também pode ser um atributo que indica o vencimento do cookie; esse uso é diferente do cabeçalho separado para cache. Ver a aula [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|5.5 Cookies, sessão e uma introdução a CORS]].

## De onde vem a palavra

Do inglês *expires*, “expira” ou “vence”, forma do verbo *expire*. O verbo veio pelo francês do latim *exspirare*, originalmente “soltar o ar”. No cabeçalho HTTP, usa o sentido de chegar ao fim da validade.

Fontes: [RFC 9111, Expires](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.3) · [Wiktionary, expire](https://en.wiktionary.org/wiki/expire#English)

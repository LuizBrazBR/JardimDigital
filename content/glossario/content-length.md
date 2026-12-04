---
title: Content-Length
---

> [!abstract] Definição
> **Cabeçalho que informa o tamanho do conteúdo em bytes.** Quando uma mensagem HTTP/1.1 transporta um corpo com tamanho declarado por esse campo, o leitor pode usá-lo para saber onde o corpo termina.

Em `Content-Length: 4`, o número pode corresponder ao texto `chá` em UTF-8. Em resposta a `HEAD`, o campo pode indicar o tamanho que um `GET` teria, mesmo com a resposta sem corpo. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

## De onde vem a palavra

O inglês *content* significa “conteúdo” e remonta ao latim *continēre*, “conter”. *Length*, “comprimento”, vem do inglês antigo *lengþ*, da família de *long*, “longo”. No HTTP, o comprimento é medido em bytes.

Fontes: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.6) · [Wiktionary, content](https://en.wiktionary.org/wiki/content#English) · [Wiktionary, length](https://en.wiktionary.org/wiki/length#English)

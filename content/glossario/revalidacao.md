---
title: Revalidação
---

> [!abstract] Definição
> **Conferência com o servidor para decidir se uma resposta guardada em cache ainda pode ser reutilizada.** Um pedido condicional pode permitir essa conferência sem transferir novamente o corpo.

Em um GET com `If-None-Match`, uma etiqueta coincidente permite responder `304 Not Modified`; o cliente reutiliza o corpo guardado. Isso pode ocorrer após o vencimento de `max-age` ou por exigência de `no-cache`. Ver a aula [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|5.3 Cache: Cache-Control, ETag e o 304]].

## De onde vem a palavra

Combina o prefixo *re-*, no sentido de “novamente”, com *validação*, o ato de validar. A família de *validar* remonta ao latim *validare*, associado a tornar válido. No HTTP, corresponde ao inglês *revalidation*: conferir novamente a possibilidade de uso da cópia.

Fontes: [RFC 9111, validação](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.3) · [Wiktionary, validate](https://en.wiktionary.org/wiki/validate#English) · [Priberam, revalidar](https://dicionario.priberam.org/revalidar)

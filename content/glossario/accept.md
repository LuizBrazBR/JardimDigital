---
title: Accept
---

> [!abstract] Definição
> **Cabeçalho que informa os formatos que seu remetente aceita receber.** Num pedido, ele indica quais formatos de resposta o cliente pode usar.

Um aplicativo pode enviar `Accept: application/json` para pedir JSON. O servidor informa o tipo que de fato enviou no [[glossario/content-type|Content-Type]]. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

É possível listar alternativas: em `Accept: application/json, application/xml;q=0.5`, JSON tem peso padrão `1` e XML tem peso `0.5`. O peso indica preferência entre formatos aceitos. Ver a [[programacao/protocolos-da-web/modulo-5/02-content-type-e-accept-a-negociacao-de-conteudo|aula 5.2]].

## De onde vem a palavra

O inglês *accept* veio do francês *accepter*, do latim *acceptāre*, “receber, aceitar”. No HTTP, o nome alude ao que o destinatário aceita receber.

Fontes: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-12.5.1) · [Wiktionary, accept](https://en.wiktionary.org/wiki/accept#English)

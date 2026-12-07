---
title: Content-Type
---

> [!abstract] Definição
> **Cabeçalho que informa o tipo de mídia do conteúdo da própria mensagem HTTP.** `application/json` identifica um conteúdo em JSON.

Pode descrever o que o cliente envia num `POST` ou o que o servidor devolve na resposta. O destinatário usa o tipo para decidir como interpretar os dados. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

Ele descreve sempre o corpo da mensagem em que aparece. No mesmo pedido, `Content-Type: application/json` pode descrever o JSON enviado e `Accept: text/plain` pode pedir texto simples na resposta. A [[programacao/protocolos-da-web/modulo-5/02-content-type-e-accept-a-negociacao-de-conteudo|aula 5.2]] mostra os dois campos juntos.

## De onde vem a palavra

O inglês *content*, “conteúdo”, remonta ao latim *continēre*, “conter”. *Type*, “tipo”, veio do latim *typus*, do grego *týpos*, “marca, modelo”. O nome do campo indica a categoria do conteúdo.

Fontes: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.3) · [Wiktionary, content](https://en.wiktionary.org/wiki/content#English) · [Wiktionary, type](https://en.wiktionary.org/wiki/type#English)

---
title: Negociação de conteúdo
---

> [!abstract] Definição
> **Escolha de uma versão do conteúdo HTTP entre as disponíveis para o mesmo recurso.** A escolha pode considerar, por exemplo, o formato ou o idioma que o cliente prefere.

O cliente envia `Accept: application/json`. Quando o servidor seleciona a versão em JSON, informa o formato com `Content-Type: application/json`. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

## De onde vem a palavra

A expressão corresponde ao inglês *content negotiation*. *Negotiation* remonta ao latim *negotiatio*, ligado a fazer negócios, e ganhou o sentido de buscar um acordo. No HTTP, a expressão se aplica à escolha da versão a entregar, considerando o que o cliente aceita.

Fontes: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-12) · [Wiktionary, negotiation](https://en.wiktionary.org/wiki/negotiation#English) · [Wiktionary, content](https://en.wiktionary.org/wiki/content#English)

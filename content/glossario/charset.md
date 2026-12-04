---
title: Charset
---

> [!abstract] Definição
> **Nome que identifica uma codificação de caracteres em protocolos como HTTP.** Ele informa como relacionar os bytes do texto aos caracteres que devem aparecer para o leitor.

Em `Content-Type: text/plain; charset=utf-8`, o texto simples deve ser lido na codificação [[glossario/utf-8|UTF-8]]. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

## De onde vem a palavra

O inglês *charset* é uma abreviação de *character set*, “conjunto de caracteres”. No vocabulário usado pelo HTTP, o nome identifica a codificação que permite ler esses caracteres a partir dos bytes.

Fontes: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.3.2) · [Wiktionary, charset](https://en.wiktionary.org/wiki/charset#English)

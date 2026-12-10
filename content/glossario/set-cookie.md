---
title: Set-Cookie
---

> [!abstract] Definição
> **Cabeçalho de resposta que instrui o cliente a registrar ou atualizar um cookie.** Também pode indicar condições para o envio futuro do cookie.

`Set-Cookie: sessao=az8; HttpOnly; Secure; Path=/` pede para guardar um identificador de [[glossario/sessao|sessão]]. Em um pedido HTTPS compatível, o navegador devolve `Cookie: sessao=az8`. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

`HttpOnly`, `Secure` e `SameSite` são atributos: suas regras ficam guardadas pelo navegador e não são devolvidas no cabeçalho `Cookie`. Ver a aula [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|5.5 Cookies, sessão e uma introdução a CORS]].

## De onde vem a palavra

*Set* significa “colocar” ou “definir” e vem do inglês antigo *settan*. *Cookie* designa o pequeno registro guardado pelo navegador. O nome do cabeçalho descreve a ação de definir esse registro.

Fontes: [RFC 6265](https://www.rfc-editor.org/rfc/rfc6265.html#section-4.1) · [Wiktionary, set](https://en.wiktionary.org/wiki/set#English) · [Wiktionary, cookie](https://en.wiktionary.org/wiki/cookie#English)

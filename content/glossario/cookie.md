---
title: Cookie
---

> [!abstract] Definição
> **Um pequeno registro de nome e valor que o navegador pode guardar e enviar automaticamente em pedidos compatíveis com as regras do cookie.** Um site pode usá-lo para reconhecer quem já fez login.

No fluxo iniciado por uma [[glossario/resposta|resposta]] com Set-Cookie, o servidor pede a criação e o navegador guarda e devolve o cookie. Dá para ver os cookies de um site no F12, na aba Application, em Storage e Cookies. Ver a aula [[programacao/protocolos-da-web/modulo-1/03-o-papel-do-navegador-e-do-servidor|1.3 O papel do navegador e do servidor]].

Na resposta, [[glossario/set-cookie|Set-Cookie]] pode definir o valor e as condições de envio. Por exemplo, `Set-Cookie: sessao=az8; Secure; Path=/` pode resultar em `Cookie: sessao=az8` num pedido posterior ao mesmo site por HTTPS. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

Cookies também podem guardar preferências sem identificar login. JavaScript pode definir cookies sem `HttpOnly`; o fluxo com `Set-Cookie` é a criação pelo servidor. Ver a aula [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|5.5 Cookies, sessão e uma introdução a CORS]].

## De onde vem a palavra

Em inglês, "biscoito", do holandês *koekje*, "bolinho". Na computação, *magic cookie* já era o nome de um pequeno dado que um programa recebe e devolve igual, sem mexer nele. Em 1994, Lou Montulli, programador da Netscape, usou a ideia no navegador e manteve o nome.

Fontes: MDN: [Cookies HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Guides/Cookies) · Wikipedia: [HTTP cookie](https://en.wikipedia.org/wiki/HTTP_cookie) · Wiktionary: [cookie](https://en.wiktionary.org/wiki/cookie)

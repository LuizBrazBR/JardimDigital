---
title: Autenticação
---

> [!abstract] Definição
> **Conferir quem está fazendo um pedido.** Responde à pergunta “quem é você?”. A [[glossario/autorizacao|autorização]] responde “o que você pode fazer?”.

Em um recurso protegido, o cliente pode apresentar uma [[glossario/credencial|credencial]] em cada [[glossario/requisicao|requisição]], como um [[glossario/cookie|cookie]] de sessão ou um [[glossario/token|token]] em [[glossario/authorization|Authorization]]. Se faltar uma credencial válida, o servidor pode responder `401`. Se reconhecer a conta e recusar o acesso por falta de permissão, pode responder `403`. Num prédio, a portaria que confere o documento e dá o crachá autentica. A catraca que decide se o crachá abre aquele andar autoriza. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

## De onde vêm as palavras

**Autenticar** vem de **autêntico**, do grego *authentikós*, "original, verdadeiro", de *authéntēs*, "quem age por conta própria, o autor": conferir que algo é verdadeiro. **Autorizar** vem do latim medieval *auctōrizāre*, de *auctor*, "autor, fiador, quem garante", de *augēre*, "aumentar". O mesmo *auctor* deu **autor** e **autoridade**.

Fontes: MDN: [401 Unauthorized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401), [403 Forbidden](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/403) · Wiktionary: [authentic](https://en.wiktionary.org/wiki/authentic), [auctor](https://en.wiktionary.org/wiki/auctor)

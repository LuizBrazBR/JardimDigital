---
title: Redirecionamento HTTP
---

> [!abstract] Definição
> **Resposta HTTP que orienta o cliente a usar outro endereço para acessar um recurso.**

Quando `/catalogo-antigo` muda permanentemente para `/catalogo`, o servidor pode responder `301` com `Location: /catalogo`. O navegador pode então pedir o novo endereço. Ver a aula [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|4.1 As classes de status code: 1xx a 5xx]].

Se o destino for temporário, o servidor pode responder `302` e o endereço de partida continua sendo a referência. Ver a aula [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|4.3 3xx: redirecionamentos]].

## De onde vem a palavra

O inglês *redirect* junta *re-* (“de novo”) e *direct* (“dirigir”, “orientar”). Dar uma nova direção virou, no HTTP, orientar o cliente a procurar o recurso em outro endereço.

Fontes: IETF: [RFC 9110, 301 Moved Permanently](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.2) · Wiktionary: [redirect](https://en.wiktionary.org/wiki/redirect)

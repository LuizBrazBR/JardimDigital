---
title: Expect e 100 Continue
---

> [!abstract] Definição
> **`Expect: 100-continue` é o cabeçalho com que o cliente anuncia que pretende aguardar um aviso antes de enviar o corpo da requisição.**

O servidor pode responder `100 Continue` para indicar que recebeu a primeira parte e que o cliente pode mandar o corpo. O resultado do pedido vem na resposta final. Ver a aula [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|4.1 As classes de status code: 1xx a 5xx]].

## De onde vem a palavra

O inglês *expect* significa “esperar” e vem do latim *exspectāre*, “aguardar”. *Continue* significa “prosseguir” e chegou ao inglês pelo francês antigo *continuer*, do latim *continuō*. Os nomes descrevem a espera do cliente e o aviso para prosseguir.

Fontes: IETF: [RFC 9110, Expect](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.1.1), [100 Continue](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.2.1) · Wiktionary: [expect](https://en.wiktionary.org/wiki/expect), [continue](https://en.wiktionary.org/wiki/continue)

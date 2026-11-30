---
title: Código de status
aliases:
  - status code
---

> [!abstract] Definição
> **Um número de três algarismos que informa o resultado de uma [[glossario/requisicao|requisição]] HTTP.** É enviado pelo servidor na [[glossario/resposta|resposta]]. Em inglês, *status code*.

`200` indica sucesso; `404`, que o recurso não foi encontrado; `204`, sucesso sem corpo. No HTTP/1.1, o código fica na primeira linha, como em `HTTP/1.1 200 OK`. O texto `OK` é uma explicação curta para a pessoa; o programa interpreta o número.

Ver a aula [[programacao/protocolos-da-web/modulo-2/02-a-anatomia-de-uma-resposta-http|2.2 A anatomia de uma resposta HTTP]] para localizar o código e a aula [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|4.1 As classes de status code: 1xx a 5xx]] para entender como o primeiro algarismo indica a [[glossario/classe-de-status|classe de status]].

Na classe de sucesso, `200 OK` confirma que a operação deu certo, `201 Created` confirma a criação de um recurso e `204 No Content` confirma que a operação deu certo e a resposta termina após os cabeçalhos. Ver a aula [[programacao/protocolos-da-web/modulo-4/02-2xx-a-requisicao-deu-certo|4.2 2xx: a requisição deu certo]].

## De onde vem a palavra

*Status* vem do latim *status*, “posição” ou “condição”, de *stare*, “estar de pé”. No HTTP, descreve a situação do pedido por meio de um número com significado definido pelo protocolo.

Fontes: IETF: [RFC 9110, códigos de status](https://www.rfc-editor.org/rfc/rfc9110.html#section-15) · MDN: [HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) · Merriam-Webster: [status](https://www.merriam-webster.com/dictionary/status)

---
title: Allow
---

> [!abstract] Definição
> **Cabeçalho HTTP de resposta que lista os métodos anunciados para um recurso.**

Em `Allow: GET, HEAD, OPTIONS`, as vírgulas separam os nomes dos métodos. O cabeçalho também aparece em respostas `405 Method Not Allowed`. Ver a aula [[programacao/protocolos-da-web/modulo-3/04-delete-head-e-options-remover-e-consultar|3.4 DELETE, HEAD e OPTIONS: remover e consultar]].

Ao responder `405`, o servidor deve incluir `Allow`. Assim, o cliente pode verificar quais métodos o recurso oferece. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

## De onde vem a palavra

Do inglês *allow*, «permitir». O nome do cabeçalho indica quais métodos podem ser usados naquele endereço.

Fontes: [RFC 9110, Allow](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.1) · [Wiktionary, allow](https://en.wiktionary.org/wiki/allow#English)

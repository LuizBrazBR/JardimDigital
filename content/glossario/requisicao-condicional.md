---
title: Requisição condicional
---

> [!abstract] Definição
> **Requisição HTTP que inclui uma condição a ser verificada antes de o servidor executar o pedido.** Em um `GET`, uma condição pode evitar que o servidor envie de novo um conteúdo já guardado pelo cliente.

Um navegador pode enviar `If-None-Match: "v1"` ao conferir uma cópia em cache. Se a etiqueta coincidir, o servidor responde `304` e o navegador usa a cópia guardada. Ver a aula [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|4.3 3xx: redirecionamentos]].

## De onde vem a palavra

*Requisição* é da família do latim *requīrō*, “procurar” ou “pedir”. *Condicional* vem do latim *condicionale*, “sujeito a uma condição”. No HTTP, a expressão corresponde ao inglês *conditional request*. O cliente faz o pedido e inclui nele a condição que deve ser conferida.

Fontes: [RFC 9110, requisições condicionais](https://www.rfc-editor.org/rfc/rfc9110.html#section-13) · [Wiktionary, requīrō](https://en.wiktionary.org/wiki/requiro) · [Dicio, condicional](https://www.dicio.com.br/condicional/)

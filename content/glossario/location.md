---
title: Location
---

> [!abstract] Definição
> **Cabeçalho de resposta HTTP que identifica um endereço cujo papel depende do código de status.**

Com `301`, aponta para o destino do redirecionamento. Com `201 Created`, identifica o recurso principal que acabou de ser criado. Por exemplo, um pedido a `POST /livros` pode receber `Location: /livros/13`, indicando o caminho do novo livro no mesmo site. Ver as aulas [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|4.1 As classes de status code: 1xx a 5xx]] e [[programacao/protocolos-da-web/modulo-4/02-2xx-a-requisicao-deu-certo|4.2 2xx: a requisição deu certo]].

O destino pode ser um endereço completo ou um caminho como `/manutencao`, que o cliente interpreta a partir da URL que pediu. Ver a aula [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|4.3 3xx: redirecionamentos]].

## De onde vem a palavra

Em inglês, *location* significa “localização”. A palavra vem do latim *locatio*, ligada a *locare*, “colocar”, e a *locus*, “lugar”. No HTTP, o lugar é indicado por um endereço.

Fontes: IETF: [RFC 9110, Location](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.2) · Wiktionary: [location](https://en.wiktionary.org/wiki/location)

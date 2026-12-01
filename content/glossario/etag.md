---
title: ETag
---

> [!abstract] Definição
> **Cabeçalho de resposta HTTP que traz uma etiqueta associada à versão do conteúdo que o servidor selecionou para enviar.** O cliente pode guardar a etiqueta junto com a resposta e usá-la para conferir a cópia mais tarde.

Se o servidor envia `ETag: "v1"`, o navegador pode enviar `If-None-Match: "v1"` em um `GET` posterior. Ver a aula [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|4.3 3xx: redirecionamentos]].

## De onde vem a palavra

`ETag` é a forma curta do inglês *entity tag*. *Entity* significa “entidade” e *tag*, “etiqueta”. Nas primeiras especificações do HTTP/1.1, *entity* era o termo para as informações transferidas sobre o recurso. A especificação atual usa *representation* (“representação”) e conserva o nome do cabeçalho.

Fontes: [RFC 9110, ETag](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.8.3) · [RFC 2068, terminologia](https://www.rfc-editor.org/rfc/rfc2068.html#section-1.3) · [Wiktionary, tag](https://en.wiktionary.org/wiki/tag#English)

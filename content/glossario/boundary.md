---
title: Boundary
---

> [!abstract] Definição
> **Boundary é o marcador que separa as partes de um corpo multipart.** O valor indicado no cabeçalho precisa corresponder aos marcadores usados no corpo.

Em `multipart/form-data; boundary=abc123`, cada parte começa depois de `--abc123`. Ver a aula [[programacao/protocolos-da-web/modulo-5/02-content-type-e-accept-a-negociacao-de-conteudo|5.2 Content-Type e Accept: a negociação de conteúdo]].

## De onde vem a palavra

O inglês *boundary* significa “limite” ou “fronteira” e se formou de *bound*, “limite”, com o sufixo *-ary*. No formulário multipart, o nome indica onde uma parte termina e outra começa.

Fontes: [RFC 7578](https://www.rfc-editor.org/rfc/rfc7578.html#section-4.1) · [Wiktionary, boundary](https://en.wiktionary.org/wiki/boundary#English)

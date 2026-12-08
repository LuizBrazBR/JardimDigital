---
title: Cache-Control
---

> [!abstract] Definição
> **Cabeçalho que orienta como os caches HTTP guardam e reutilizam respostas.** Na resposta, `no-store` instrui os caches a não armazená-la.

Os caches do navegador e de intermediários como um [[glossario/proxy|proxy]] seguem as diretrizes aplicáveis. Uma requisição também pode incluir preferências de cache. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

Na resposta, `no-cache` permite guardar, mas exige revalidação antes de reutilizar; `max-age=60` permite reutilizar enquanto a idade for inferior a 60 segundos. `private` restringe o armazenamento a caches privados e `public` permite também caches compartilhados, sujeito às outras regras. Cada instrução é uma diretiva. `immutable` declara que o conteúdo daquela URL não mudará durante o prazo de validade. Ver a aula [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|5.3 Cache: Cache-Control, ETag e o 304]].

## De onde vem a palavra

*Cache* veio do francês *cache*, “esconderijo”, e ganhou na informática o sentido de armazenamento para reaproveitamento. *Control* veio do francês e carrega o sentido de controlar. O campo fornece as regras para esse armazenamento.

Fontes: [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2) · [Wiktionary, cache](https://en.wiktionary.org/wiki/cache#English) · [Wiktionary, control](https://en.wiktionary.org/wiki/control#English)

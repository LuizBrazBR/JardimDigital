---
title: Realm
---

> [!abstract] Definição
> **Nome de uma área de proteção na autenticação HTTP.** Ajuda a identificar o conjunto de recursos ao qual determinada autenticação se aplica em um servidor.

Em `WWW-Authenticate: Basic realm="Equipe"`, `Equipe` nomeia a área; não informa senha nem endereço. O parâmetro é obrigatório no desafio de Basic. Ver a aula [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|5.4 Authorization: Bearer e Basic]].

## De onde vem a palavra

Em inglês, *realm* significa “reino” ou “domínio”. Chegou pelo inglês médio, a partir do francês antigo *realme*. A origem anterior é incerta; costuma ser associada a uma combinação de palavras latinas para governo e realeza. No HTTP, a ideia de domínio passou a nomear uma área de proteção.

Fontes: [Wiktionary, realm](https://en.wiktionary.org/wiki/realm) · [RFC 9110, área de proteção](https://www.rfc-editor.org/rfc/rfc9110.html#section-11.5) · [RFC 7617, Basic](https://www.rfc-editor.org/rfc/rfc7617.html#section-2)

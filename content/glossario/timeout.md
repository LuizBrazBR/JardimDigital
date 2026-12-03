---
title: Timeout
---

> [!abstract] Definição
> **Limite de tempo de uma espera, ou o fim dessa espera quando o limite é atingido.**

Quem configura um [[glossario/gateway|gateway]] pode definir por quanto tempo ele espera uma resposta de outro servidor. Se o prazo acabar enquanto o gateway ainda espera, ele pode retornar `504 Gateway Timeout`. Ver a aula [[programacao/protocolos-da-web/modulo-4/05-5xx-e-a-escolha-do-status-certo|4.5 5xx e a escolha do status certo]].

## De onde vem a palavra

O inglês *timeout* vem de *time out*, expressão usada para uma pausa ou um tempo esgotado. Na informática, o termo também designa o limite que dispara a interrupção de uma espera.

Fontes: IETF: [RFC 9110, 504 Gateway Timeout](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.5) · Wiktionary: [timeout](https://en.wiktionary.org/wiki/timeout)

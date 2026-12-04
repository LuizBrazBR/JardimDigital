---
title: Date (HTTP)
---

> [!abstract] Definição
> **Cabeçalho HTTP que informa a data e a hora de origem da mensagem.** O horário segue o formato de data do HTTP, com dia da semana, dia do mês, mês, ano, hora e a indicação `GMT`.

Em `Date: Fri, 10 Jul 2026 14:32:01 GMT`, a resposta foi gerada na sexta-feira, 10 de julho de 2026, às 14h32min01s no horário de referência. Um cache pode usar essa informação para estimar a idade da resposta. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

## De onde vem a palavra

O inglês *date* veio do francês antigo *date*, do latim medieval *data*, “dada”, associado à indicação de quando um documento foi emitido. No HTTP, o nome marca a data de emissão da mensagem.

Fontes: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-6.6.1) · [Etymonline, date](https://www.etymonline.com/word/date)

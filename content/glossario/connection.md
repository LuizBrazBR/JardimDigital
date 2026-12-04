---
title: Connection
---

> [!abstract] Definição
> **Cabeçalho HTTP/1.1 que dá instruções válidas para a conexão entre dois participantes diretamente ligados.** `Connection: close` sinaliza que a conexão será fechada após a troca.

Com uma [[glossario/conexao-persistente|conexão persistente]], o cliente pode fazer outro pedido sem abrir uma nova conexão. `keep-alive` significa “manter ativa”. HTTP/2 e HTTP/3 usam os próprios mecanismos para controlar a conexão. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

## De onde vem a palavra

O inglês *connection* remonta ao latim *connexio*, “ligação”, de um verbo com o sentido de “unir, ligar”. O cabeçalho trata da ligação imediata pela qual a mensagem passa.

Fontes: [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-7.6.1) · [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.3) · [Wiktionary, connection](https://en.wiktionary.org/wiki/connection#English)

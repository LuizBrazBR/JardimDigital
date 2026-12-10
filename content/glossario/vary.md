---
title: Vary
---

> [!abstract] Definição
> **Cabeçalho de resposta que informa quais cabeçalhos do pedido influenciaram a escolha da resposta.** Ajuda caches a distinguir versões destinadas a pedidos diferentes.

Se a permissão de CORS muda conforme a origem recebida, `Vary: Origin` indica que o cache precisa considerar esse cabeçalho ao decidir se pode reutilizar a resposta. Ver a aula [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|5.5 Cookies, sessão e uma introdução a CORS]].

## De onde vem a palavra

É o verbo inglês *vary*, “variar”. O nome padronizado do cabeçalho descreve que a resposta pode variar conforme os campos indicados.

Fontes: [MDN, Vary](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Vary)

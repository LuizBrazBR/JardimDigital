---
title: "4.4 4xx: o erro é do cliente"
tags:
  - protocolos-da-web
  - http
---

Na [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|aula 4.3]], vimos que o [[glossario/cliente|cliente]] pode receber um `3xx` e seguir outro endereço ou aproveitar uma cópia guardada. Com um `4xx`, o [[glossario/servidor|servidor]] indica por que o pedido foi recusado ou ficou sem atendimento.

> [!abstract] Definição
> **Um [[glossario/codigo-de-status|código de status]] `4xx` indica que há um problema do lado da [[glossario/requisicao|requisição]] ou nas condições em que ela foi feita.** O código completo orienta o próximo passo. Corrigir o corpo, obter permissão e esperar o limite liberar são respostas a problemas diferentes.

No HTTP, o cliente é o programa que enviou a requisição, como o navegador ou o código que chama uma [[glossario/api|API]]. Um `4xx` classifica a resposta. O motivo pode ser um endereço antigo usado pelo programa, uma conta com acesso limitado ou o excesso de pedidos, por exemplo.

| Status | Nome | Quando aparece |
| --- | --- | --- |
| `400` | Bad Request | O servidor detectou um problema na requisição, como um corpo JSON malformado. |
| `401` | Unauthorized | Faltam credenciais válidas para o recurso pedido. |
| `403` | Forbidden | O servidor entendeu o pedido e se recusa a atendê-lo. |
| `404` | Not Found | O servidor não encontrou o recurso ou optou por não informar se ele existe. |
| `405` | Method Not Allowed | O servidor conhece o método, mas o recurso pedido não o oferece. |
| `409` | Conflict | O pedido entra em conflito com o estado atual do recurso. |
| `422` | Unprocessable Content | O servidor entende o formato e a sintaxe do corpo, mas não consegue aplicar o que ele pede. |
| `429` | Too Many Requests | O cliente fez mais pedidos do que o limite permite no intervalo. |

## 401 e 403 — identidade e permissão

**[[glossario/autenticacao|Autenticação]]** é conferir quem está fazendo o pedido. **[[glossario/autorizacao|Autorização]]** é conferir o que essa pessoa pode fazer. A [[programacao/protocolos-da-web/modulo-1/05-o-que-e-um-back-end-e-o-que-ele-faz|aula 1.5]] mostra essas duas decisões no back-end.

> [!example] A portaria e a sala de reuniões
> A portaria confere seu documento e entrega um crachá. Na entrada de uma sala reservada, o leitor confere se seu crachá abre aquela porta. Chegar sem identificação lembra um `401`. Apresentar um crachá reconhecido que só dá acesso a outros andares lembra um `403`. A comparação ajuda a separar as duas verificações. No HTTP, o servidor comunica o resultado com um status e pode indicar por cabeçalho como o cliente deve se autenticar.

### 401 Unauthorized — apresente uma credencial válida

Uma [[glossario/credencial|credencial]] é uma informação apresentada para comprovar identidade ou acesso. Um [[glossario/token|token]] de acesso é um exemplo. Se estiver ausente, inválido ou expirado, o servidor pode responder `401`.

Um `401` deve incluir o [[glossario/cabecalho|cabeçalho]] [[glossario/www-authenticate|WWW-Authenticate]]. Nesse exemplo, o servidor pede uma credencial no esquema [[glossario/bearer|Bearer]], palavra que significa “portador”. Para apresentar o token, o cliente usa outro cabeçalho, o [[glossario/authorization|Authorization]], na nova requisição.

Os blocos abaixo mostram as partes relevantes das mensagens HTTP/1.1. Primeiro, o cliente pede o relatório sem apresentar o token.

```http
GET /admin/relatorios HTTP/1.1
Host: biblioteca.example
```

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
Content-Type: application/json

{"erro":"Apresente um token de acesso"}
```

### 403 Forbidden — a ação foi recusada

Agora o cliente apresenta um token aceito pela API do exemplo. O servidor reconhece a conta, mas o relatório é exclusivo de administradores. Como a conta tem acesso de leitor, a resposta é `403`.

```http
GET /admin/relatorios HTTP/1.1
Host: biblioteca.example
Authorization: Bearer token-leitor-exemplo
```

```http
HTTP/1.1 403 Forbidden
WWW-Authenticate: Bearer error="insufficient_scope"
Content-Type: application/json

{"erro":"Relatório restrito a administradores"}
```

| Pedaço | Quem envia | O que faz |
| --- | --- | --- |
| `WWW-Authenticate: Bearer` | Servidor, na resposta | Informa qual forma de autenticação o recurso aceita. |
| `Authorization: Bearer token-leitor-exemplo` | Cliente, na requisição | Informa o esquema `Bearer` e apresenta o token. O valor usado aqui é fictício. |
| `Bearer error="insufficient_scope"` | Servidor, no `WWW-Authenticate` do `403` deste exemplo | Informa que as permissões associadas ao token são insuficientes para o relatório. |
| `Content-Type: application/json` | Servidor, nesses exemplos | Informa que o corpo da resposta está em JSON. |

> [!info]- O servidor precisa saber quem fez o pedido para responder 403?
> A falta de permissão de uma conta reconhecida é um caso comum. O HTTP também permite `403` por outros motivos, como quando o servidor bloqueia um pedido por uma regra que vale para qualquer conta. Para diagnosticar, leia a resposta e a documentação da API. [RFC 9110, 403](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.4) · [RFC 6750, erros do esquema Bearer](https://www.rfc-editor.org/rfc/rfc6750.html#section-3.1)

## 400 e 422 — ler o pedido e conferir os dados

A [[glossario/sintaxe|sintaxe]] do [[glossario/json|JSON]] diz como escrever seus valores, aspas e chaves. A [[glossario/validacao|validação]] confere se os dados atendem às exigências da aplicação. Uma loja, por exemplo, pode ter a [[glossario/regra-de-negocio|regra de negócio]] de que todo pedido precisa incluir pelo menos uma unidade.

No primeiro pedido abaixo, a chave de fechamento `}` vem logo depois dos dois-pontos, sem valor para `quantidade`. O servidor falha ao ler o JSON e pode responder `400`. No segundo, o zero é um valor que o servidor consegue ler. A loja pode usar `422` porque zero viola a quantidade mínima.

```http
POST /pedidos HTTP/1.1
Host: loja.example
Content-Type: application/json
Content-Length: 15

{"quantidade":}
```

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"erro":"JSON malformado"}
```

```http
POST /pedidos HTTP/1.1
Host: loja.example
Content-Type: application/json
Content-Length: 16

{"quantidade":0}
```

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/json

{"erro":"Dados inválidos","campos":{"quantidade":"Informe ao menos uma unidade"}}
```

| O que veio no corpo | O que o servidor consegue ler | Próximo passo |
| --- | --- | --- |
| `{"quantidade":}` | O texto contém a chave, seguida de `:` e sem valor. | Corrigir a sintaxe do JSON. |
| `{"quantidade":0}` | A chave `quantidade` tem o valor numérico `0`. | Enviar um valor que respeite o mínimo do pedido. |

O objeto `campos` é uma escolha dessa API para indicar o dado que precisa ser corrigido. Em outra API, o erro pode vir em um formato diferente. A [[programacao/protocolos-da-web/modulo-2/01-a-anatomia-de-uma-requisicao-http|aula 2.1]] explica `Content-Type`, que indica o formato, e `Content-Length`, que conta os bytes do corpo.

> [!info]- Por que aparece Unprocessable Entity em alguns lugares?
> `Unprocessable Entity` era o nome da especificação que introduziu o código. A especificação atual chama `422` de `Unprocessable Content`. O `400` tem um sentido mais amplo que erro de sintaxe e algumas APIs também o usam para dados inválidos. Se a API recusa o formato de conteúdo enviado, por exemplo um tipo que o recurso não aceita, existe um código específico para isso, `415 Unsupported Media Type`. [RFC 4918, 422](https://www.rfc-editor.org/rfc/rfc4918.html#section-11.2) · [RFC 9110, 415](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.16) · [RFC 9110, 422](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.21)

## 404, 405, 409 e 429

### 404 Not Found — o recurso não foi encontrado

Se a loja recebe `GET /produtos/900` e não tem um produto nesse endereço, pode responder `404`. Confira o caminho e o identificador que o cliente pediu. Um servidor também pode usar `404` para evitar revelar a existência de um recurso protegido. É o que a API do GitHub documenta para acessos sem autenticação adequada a recursos privados, como um repositório privado. [RFC 9110, 404](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.5) · [Documentação da API do GitHub](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api#404-not-found-for-an-existing-resource)

### 405 Method Not Allowed — confira o método

Um [[glossario/endpoint|endpoint]] é um ponto de acesso da API. Suponha que `GET /horarios` liste os horários, mas o [[glossario/metodo-http|método]] `DELETE` não esteja disponível nesse endereço. A resposta a `DELETE /horarios` pode ser `405`, e o servidor deve mandar [[glossario/allow|Allow]] com os métodos oferecidos pelo recurso. Assim, o cliente consegue descobrir que pode consultar os horários usando `GET`.

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
Content-Length: 0
```

### 409 Conflict — confira o estado atual

O [[glossario/estado|estado]] é o conjunto de informações que o sistema tem naquele momento. Dois clientes veem a mesma vaga livre. O primeiro confirma a reserva. Se o segundo fizer o pedido depois, pode receber `409`, pois a vaga já foi ocupada. Algo parecido acontece se a API aceita apenas um cadastro por e-mail e aquele endereço já está registrado. Um e-mail vazio pode falhar na validação com `422`. Um e-mail já cadastrado pode causar `409` porque o servidor consultou os cadastros e encontrou um conflito. Leia a resposta e use a conta que já existe ou procure uma vaga livre, conforme o caso. [RFC 9110, 409](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.10)

### 429 Too Many Requests — espere para tentar de novo

Um [[glossario/limite-de-requisicoes|limite de requisições]], ou *rate limit*, diz quantos pedidos um cliente pode fazer em certo intervalo. Se a API permite 20 consultas por minuto para a conta, a 21ª consulta dentro do mesmo minuto pode receber `429`. A API pode enviar [[glossario/retry-after|Retry-After]] para dizer quando tentar novamente. Neste caso, `60` quer dizer 60 segundos a partir da resposta. Depois da espera, o cliente pode enviar a mesma consulta se ainda precisar dela. [RFC 6585, 429](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) · [RFC 9110, Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
Content-Type: application/json

{"erro":"Limite de consultas atingido"}
```

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Entrada na área da equipe
> Uma API só mostra `GET /escala` a supervisores. No primeiro pedido, o cliente não envia token. No segundo, ele envia um token válido de uma conta sem acesso de supervisor. Que status cabe em cada caso? Em qual resposta o servidor deve indicar o esquema de autenticação e com qual cabeçalho?
>
> > [!success]- Resposta
> > No primeiro, `401`, acompanhado de `WWW-Authenticate` para indicar o esquema aceito. No segundo, `403`, pois a conta é reconhecida e a API recusa o acesso por falta de permissão.

> [!question] 2. Três pedidos de reserva
> Uma API espera JSON com o campo `email` preenchido e só aceita uma reserva por e-mail. No primeiro pedido, o cliente escreve `{"email":}`. No segundo, escreve `{"email":""}`. No terceiro, envia um e-mail válido que já tem reserva. Escolha `400`, `422` ou `409` em cada caso e diga o que o cliente pode fazer.
>
> > [!success]- Resposta
> > `400` no primeiro, porque falta um valor e o cliente precisa corrigir o JSON. `422` no segundo, porque a API consegue ler a string vazia e exige um endereço preenchido. `409` no terceiro, porque o pedido conflita com uma reserva existente, que o cliente pode consultar.

> [!question] 3. Caminho e método
> Uma API oferece apenas `GET` e `HEAD` em `/mapa`. O cliente envia `DELETE /mapa`. Em outro pedido, envia `GET /mapaa`, caminho que a API não oferece. Qual status cabe em cada pedido e o que o primeiro pode informar sobre os métodos?
>
> > [!success]- Resposta
> > `DELETE /mapa` recebe `405`, com `Allow: GET, HEAD` para listar os métodos oferecidos. `GET /mapaa` recebe `404`, porque o caminho pedido não identifica um recurso disponível.

> [!question] 4. Consultas em sequência
> Um programa envia várias consultas e recebe a resposta abaixo. Quando ele pode tentar novamente? Precisa trocar o caminho ou os dados da consulta?
>
> ```http
> HTTP/1.1 429 Too Many Requests
> Retry-After: 15
> Content-Length: 0
> ```
>
> > [!success]- Resposta
> > Espere 15 segundos. O limite foi atingido pelo volume de pedidos no intervalo. Após a espera, o programa pode repetir a consulta com o mesmo caminho e os mesmos dados.

> [!tip] Para guardar
> Leia o código inteiro e depois os cabeçalhos e o corpo. No fluxo com token, `401` pede autenticação válida e `403` indica recusa de acesso. Ao comparar `400` e `422`, pergunte se o servidor conseguiu ler o JSON e qual regra os dados precisam cumprir. Para `429`, procure `Retry-After` e respeite o tempo indicado.

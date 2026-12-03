---
title: "4.5 5xx e a escolha do status certo"
tags:
  - protocolos-da-web
  - http
---

Na [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|aula 4.4]], vimos como os `4xx` descrevem problemas na requisição ou nas condições em que ela foi feita. Agora vamos acompanhar uma requisição que chega ao servidor, mas que o serviço falha ao atender.

> [!abstract] Definição
> **Um [[glossario/codigo-de-status|código de status]] `5xx` indica que o servidor encontrou um erro ou está impedido de atender à requisição.** O código completo pode distinguir uma falha interna, um problema num intermediário e uma indisponibilidade temporária.

## 500 Internal Server Error — falha interna inesperada

`500 Internal Server Error` é o status genérico que o [[glossario/servidor|servidor]] pode enviar quando um erro inesperado o impede de atender ao pedido.

1. O [[glossario/cliente|cliente]] envia `GET /produtos/42` para consultar o produto 42.
2. O servidor pede os dados do produto ao [[glossario/banco-de-dados|banco de dados]]. A conexão cai durante a consulta, antes de o resultado chegar.
3. A função que faz a consulta lança uma [[glossario/excecao|exceção]]. Nesse caso, lançar uma exceção significa interromper a consulta e avisar ao código do servidor que ela falhou.
4. O servidor tem um trecho de código preparado para rodar quando essa consulta falha. Esse trecho recebe o aviso e envia `500 Internal Server Error` com a mensagem `Não foi possível consultar o produto`.

**Tratar um erro** é executar o código que diz o que fazer quando algo falha. Aqui, esse código manda uma resposta HTTP ao cliente. A conexão com o banco pode continuar caída mesmo depois que o cliente recebe a resposta.

Se a consulta tivesse terminado e o banco tivesse informado que o produto 42 está ausente, o servidor poderia responder `404`. Com a conexão perdida, o servidor ainda não sabe se o produto existe.

### Quem registra o erro?

O **IIS (Internet Information Services)** é o servidor web da Microsoft. Ele pode gravar automaticamente um [[glossario/log|log]] de acesso com o método, o caminho e o status HTTP de cada requisição. Basta que o registro esteja habilitado e que esses campos estejam selecionados. Quem desenvolveu a aplicação pode usar esse recurso sem escrever código para registrar cada acesso. O NGINX também oferece log de acesso. [Microsoft Learn — Configurar logs no IIS](https://learn.microsoft.com/en-us/iis/manage/provisioning-and-managing-iis/configure-logging-in-iis) · [NGINX — Módulo de log](https://nginx.org/en/docs/http/ngx_http_log_module.html)

No exemplo do produto 42, cada registro responderia a uma pergunta diferente.

| Quem gera o registro | O que poderia aparecer | O que isso ajuda a descobrir |
| --- | --- | --- |
| IIS, no log de acesso | Método `GET`, caminho `/produtos/42` e status `500`. | Qual requisição recebeu `500`. |
| Aplicação, no log de erros | `Conexão com o banco perdida durante a consulta do produto 42`. | O que falhou durante a consulta, se o erro foi registrado. |

A aplicação também pode ter registro automático de erros. Uma ferramenta usada pela aplicação pode gravar a exceção quando ela acontece. A equipe também pode escrever uma mensagem própria quando precisa registrar um detalhe específico.

## 502 Bad Gateway — resposta inválida de outro servidor

Na [[programacao/protocolos-da-web/modulo-2/02-a-anatomia-de-uma-resposta-http|aula 2.2]], um [[glossario/proxy|proxy reverso]] recebia os pedidos no endereço público e encaminhava cada um à aplicação certa. No HTTP, esse intermediário na frente da aplicação também é chamado de [[glossario/gateway|gateway]]. Pense no caminho de uma consulta ao catálogo.

1. O navegador pede `GET /produtos/42` ao gateway.
2. O gateway encaminha o pedido ao servidor da loja, que faz a consulta e deveria devolver uma mensagem HTTP.
3. Se o gateway recebe uma mensagem inválida, como uma resposta com a linha de status truncada, ele gera o `502` que chega ao navegador.

> [!example] O balcão e o estoque
> Você pede a uma atendente que confira um produto no estoque. Ela consulta o setor responsável e recebe um recado ilegível. No HTTP, a atendente faz o papel do gateway e o recado ilegível corresponde à resposta inválida. No balcão, a atendente pode interpretar o recado ou pedir esclarecimento. O gateway decide pela mensagem que conseguiu receber e pelo tempo que tem para esperar.

As partes relevantes da resposta ao navegador podem ser estas.

```http
HTTP/1.1 502 Bad Gateway
Content-Type: application/json

{"erro":"Resposta inválida do servidor de aplicação"}
```

### Quanto tempo o gateway espera?

O [[glossario/timeout|timeout]] é o limite de tempo que o gateway aceita esperar. Quem administra o gateway pode escolher esse limite na configuração. Se deixar a configuração como veio, vale o padrão da ferramenta. Esse prazo evita que o navegador fique esperando indefinidamente por uma resposta. [NGINX — Exemplo de limite de leitura](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_read_timeout)

Imagine que o gateway aceite esperar até **5 segundos** pelos primeiros dados da resposta do catálogo. Nessa situação, o que importa é como a espera termina.

| O que aconteceu no servidor do catálogo | O que o gateway pode enviar ao navegador |
| --- | --- |
| Mandou uma resposta inválida após 2 segundos. | `502 Bad Gateway`. O gateway já sabe que a resposta recebida é inválida. |
| Fechou a conexão após 2 segundos, sem mandar uma resposta HTTP. | `502 Bad Gateway`. O gateway já sabe que a conexão terminou sem resposta. |
| Manteve a conexão aberta e ficou em silêncio pelos 5 segundos. | `504 Gateway Timeout`. O gateway parou de esperar porque o prazo acabou. |

[RFC 9110 — 502 e 504](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.3) · [AWS — Exemplo de 502 por conexão fechada](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html#http-502-issues)

> [!info]- E quando vence um token de acesso?
> Os dois casos têm um limite de tempo. No `504`, o limite diz **até quando esperar uma resposta**. No [[glossario/token|token de acesso]], a validade diz **até quando a API aceita aquele token**. Por exemplo, se o serviço que emite o token deu 15 minutos de validade a partir das 10h, ele expira às 10h15, mesmo que o aplicativo fique parado.
>
> Se tiver um **refresh token** válido, o aplicativo usa esse segundo token para pedir um novo token de acesso ao serviço que os emite. Sem um refresh token válido, ele precisa obter outro token pelo fluxo disponível. Num aplicativo em que você entra com uma conta, isso pode pedir que você faça login de novo. [RFC 6749 — Refresh token](https://www.rfc-editor.org/rfc/rfc6749.html#section-1.5)

## 503 Service Unavailable — indisponibilidade temporária

Uma loja pode suspender consultas enquanto publica uma nova versão ou faz manutenção. Também pode receber mais pedidos simultâneos do que consegue atender. Em ambos os casos, `503` informa que o serviço está temporariamente indisponível.

Imagine que a manutenção já começou quando chega `GET /produtos/42`. O servidor recebe a requisição, verifica que o catálogo está em manutenção e responde `503` antes de consultar o banco. No exemplo do `500`, a consulta chegou a começar e uma falha interna impediu que ela terminasse. O momento em que isso aconteceu ajuda a entender os exemplos. O que define o status é o motivo da falha. [RFC 9110 — Erros do servidor](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6)

O servidor pode incluir o [[glossario/cabecalho|cabeçalho]] [[glossario/retry-after|Retry-After]]. Neste exemplo, `120` pede que o cliente espere dois minutos antes de tentar novamente.

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 120
Content-Type: application/json

{"erro":"Catálogo em manutenção"}
```

| Parte da resposta | Como ler |
| --- | --- |
| `HTTP/1.1 503 Service Unavailable` | A primeira linha informa a versão do HTTP e o status da resposta. |
| `Retry-After: 120` | O servidor sugere a espera de 120 segundos antes de uma nova tentativa. |
| `Content-Type: application/json` | O corpo está em JSON. |
| `{"erro":"Catálogo em manutenção"}` | O corpo explica a indisponibilidade neste caso. |

> [!info]- E se houver um gateway na frente da aplicação?
> Se a aplicação envia uma resposta HTTP válida com `500` ou `503` dentro do prazo, o gateway pode repassar esse mesmo status ao cliente. Por exemplo, ele pode repassar o `503` de manutenção com o cabeçalho `Retry-After`. O gateway pode gerar `502` se a conexão com a aplicação fechar cedo sem resposta, ou `504` se o prazo de espera acabar. Esses dois casos dependem do que o gateway conseguiu receber da aplicação. [NGINX — Repasse de respostas de erro](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_intercept_errors) · [AWS — Erros 502 e 504](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html#http-502-issues)

> [!info]- Posso repetir qualquer pedido que recebeu 5xx?
> Uma consulta `GET` pode ser refeita se ainda for necessária. Se você enviou um `POST` para criar um pedido e recebeu `502` ou `504`, a aplicação pode já ter gravado o pedido antes de a resposta falhar. Confira o resultado ou siga o mecanismo de reenvio que a API oferecer. A [[programacao/protocolos-da-web/modulo-3/05-metodos-seguros-idempotentes-e-erros-comuns-de-semantica|aula 3.5]] explica quando repetir um pedido preserva o mesmo efeito. [RFC 9110, métodos idempotentes](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)

## Como escolher o status

Imagine uma API de catálogo. Para escolher o status, observe o que aconteceu com o pedido e use o código mais específico que descreve o resultado.

| O que aconteceu | Classe | Exemplo |
| --- | --- | --- |
| O servidor ainda está tratando a conversa e manda uma resposta provisória. | `1xx` | `100 Continue` permite que o cliente prossiga com o envio. |
| O pedido foi atendido. | `2xx` | `200` devolve o produto consultado, `201` indica a criação de um produto e `204` indica sucesso sem corpo. |
| O cliente precisa seguir outro endereço ou pode aproveitar a cópia que guardou. | `3xx` | `301` indica mudança permanente de endereço e `304` confirma que a cópia guardada ainda vale. |
| Há um problema no pedido ou nas condições em que foi feito. | `4xx` | `400` para JSON malformado, `404` para produto ausente e `422` para uma quantidade negativa. |
| O serviço falhou ou está impedido de atender. | `5xx` | `500` para uma falha inesperada e `503` para indisponibilidade temporária. |

## Por que o “200 mentiroso” causa problema

O cliente pediu o cadastro do usuário 99 com `GET /usuarios/99`. A API procurou e descobriu que ele não existe. Imagine duas versões da API respondendo a esse mesmo pedido. **A mensagem em JSON é a mesma nas duas. O que muda é o status HTTP**, que outras ferramentas podem usar para decidir se o pedido deu certo.

**Primeira versão.** A API manda `200 OK` na primeira linha e escreve `Usuário não encontrado` no [[glossario/corpo|corpo]]. Quem lê a mensagem entende o que aconteceu. Um painel que conta respostas pelo status registra um sucesso.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"erro":"Usuário não encontrado"}
```

**Segunda versão.** A API manda `404 Not Found` na primeira linha e mantém a mesma mensagem no corpo. O painel registra um `4xx`, e quem lê o corpo sabe qual cadastro faltou. [RFC 9110 — 404 Not Found](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.5)

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{"erro":"Usuário não encontrado"}
```

Esse é o motivo do exemplo. Um painel como o da [[programacao/protocolos-da-web/modulo-3/01-get-o-metodo-para-ler-dados|aula 3.1]] poderia contar 10 consultas a usuários inexistentes como 10 sucessos se todas viessem com `200`. Com `404`, as mesmas 10 consultas aparecem nas contagens de `4xx`.

> [!info]- Como ver essa diferença com o curl?
> A opção `-f` (ou `--fail`) faz `curl.exe` sinalizar falha ao receber um `404`. O [[glossario/saida|código de saída]] é o número que o comando devolve ao terminar. Nesse exemplo, o status HTTP veio da API e o código de saída veio do curl.
>
> - Com `200`, o curl mostra `{"erro":"Usuário não encontrado"}` e termina com código de saída `0` (sucesso), se a transferência ocorreu normalmente.
> - Com `404`, o curl termina com código de saída `22` e omite o corpo.
>
> Um programa que chama o curl pode usar esse número para decidir o próximo passo, como registrar que a consulta falhou. [Manual do curl, opção `--fail`](https://curl.se/docs/manpage.html#-f)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Erro na consulta
> A API recebe `GET /livros/7` e consulta o banco. O banco devolve o resultado, mas um bug na aplicação impede que ela monte a resposta com os dados do livro. Que status a API pode devolver?
>
> > [!success]- Resposta
> > `500 Internal Server Error`. Uma falha interna inesperada impediu o atendimento.

> [!question] 2. O intermediário tem um prazo
> O navegador pede uma lista ao gateway, que aceita esperar 8 segundos pelos primeiros dados. Na primeira tentativa, o servidor da lista manda uma resposta HTTP inválida. Na segunda, fecha a conexão após 1 segundo sem mandar resposta. Na terceira, mantém a conexão aberta e fica em silêncio pelos 8 segundos. Que status o gateway pode enviar em cada caso?
>
> > [!success]- Resposta
> > O gateway pode enviar `502` nos dois primeiros casos. Primeiro, recebeu uma resposta inválida. Depois, viu a conexão fechar sem resposta. No terceiro caso, pode enviar `504`, porque o prazo acabou enquanto ele ainda esperava.

> [!question] 3. Catálogo em manutenção
> A manutenção da loja já começou. Quando chega `GET /produtos/42`, o servidor vê que o catálogo está em manutenção e responde sem iniciar a consulta ao banco. Ele quer pedir ao cliente que espere 90 segundos antes de tentar de novo. Qual status e qual cabeçalho comunicam isso?
>
> > [!success]- Resposta
> > `503 Service Unavailable` com `Retry-After: 90`. O valor numérico do cabeçalho é contado em segundos.

> [!question] 4. O que o painel conta
> Um painel conta sucessos e erros somente pelo status HTTP. A API respondeu a três consultas de produtos ausentes com `200 OK` e o corpo `{"erro":"Produto não encontrado"}`. O que o painel conta? Que status a API poderia enviar para que o painel registrasse essas respostas como `4xx`?
>
> > [!success]- Resposta
> > O painel conta três sucessos porque as três respostas têm status `200`. Se a API respondesse `404 Not Found` nas três, o painel contaria três respostas `4xx`.

## De onde vêm as palavras

As origens de [[glossario/excecao|exceção]], [[glossario/gateway|gateway]] e [[glossario/timeout|timeout]] estão no glossário. Os nomes e os significados dos status estão no padrão HTTP. [RFC 9110, §15.6](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6)

> [!tip] Para guardar
> Escolha o status pelo resultado da requisição. Use o corpo para explicar o que aconteceu e, quando houver um próximo passo, use o cabeçalho apropriado para comunicá-lo.

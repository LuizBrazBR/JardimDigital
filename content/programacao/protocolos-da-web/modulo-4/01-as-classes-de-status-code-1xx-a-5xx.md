---
title: "4.1 As classes de status code: 1xx a 5xx"
tags:
  - protocolos-da-web
  - http
---

Na [[programacao/protocolos-da-web/modulo-3/05-metodos-seguros-idempotentes-e-erros-comuns-de-semantica|aula 3.5]], você viu que o método ajuda a decidir se um pedido pode ser repetido. Agora vamos olhar o outro lado da conversa. Na [[programacao/protocolos-da-web/modulo-2/02-a-anatomia-de-uma-resposta-http|aula 2.2]], `200 OK` apareceu na primeira linha de uma [[glossario/resposta|resposta]] HTTP/1.1. Com o primeiro algarismo desse número, o [[glossario/cliente|cliente]] já consegue reconhecer o tipo de resultado que o [[glossario/servidor|servidor]] está comunicando.

> [!abstract] Definição
> **O [[glossario/codigo-de-status|código de status]] é o número de três algarismos com que uma resposta HTTP informa a situação da [[glossario/requisicao|requisição]].** O primeiro algarismo indica a [[glossario/classe-de-status|classe de status]], ou seja, o grupo ao qual o código pertence. Os dois últimos distinguem os resultados dentro do grupo.

## Onde ler o código

Imagine que o navegador peça `GET /produtos/42` e receba `HTTP/1.1 200 OK`. A primeira linha da resposta HTTP/1.1 se chama **linha de status**. Dá para ler cada pedaço dela separadamente.

| Pedaço | Nome | O que informa |
| --- | --- | --- |
| `HTTP/1.1` | Versão do protocolo | O formato usado para transmitir a resposta |
| `200` | Código de status | O resultado que o cliente interpreta |
| `OK` | [[glossario/reason-phrase\|Reason phrase]] | Uma descrição curta que ajuda a pessoa a ler a linha |

Em `HTTP/1.1 404 Not Found`, a frase é `Not Found` (não encontrado) e o código é `404`. A frase pode variar ou ficar vazia. O programa usa o número para decidir o que fazer. Os [[glossario/cabecalho|cabeçalhos]] aparecem nas linhas seguintes. Depois da linha em branco vem o [[glossario/corpo|corpo]], quando existe. Ele pode conter uma explicação própria do site, como `{"erro":"Produto 42 não encontrado"}`.

> [!info]- Onde fica o código no HTTP/2 e no HTTP/3?
> As duas versões enviam o código no campo `:status`, como `:status: 200`. A frase `OK` é uma convenção do HTTP/1.x. A [[programacao/protocolos-da-web/modulo-2/04-as-versoes-do-http-1-1-2-e-3|aula 2.4]] mostra como muda a transmissão entre as versões.

## Como ler de `1xx` a `5xx`

Em `2xx`, o `2` é fixo e cada `x` ocupa o lugar de um algarismo de `0` a `9`. Leia como “códigos de 200 a 299”. `200 OK` e `204 No Content` começam com `2`, então ambos indicam sucesso. O `204` comunica um resultado mais específico, sucesso sem corpo. Esses intervalos agrupam os códigos pelo significado e há números ainda sem significado atribuído.

| Notação | Faixa | Nome na especificação | O que a resposta informa |
| --- | --- | --- | --- |
| `1xx` | 100 a 199 | Informational (informação) | O servidor envia um aviso enquanto atende ao pedido. |
| `2xx` | 200 a 299 | Success (sucesso) | O servidor aceitou o pedido. O código específico indica se a operação já terminou ou foi aceita para processamento. |
| `3xx` | 300 a 399 | Redirection ([[glossario/redirecionamento-http\|redirecionamento]]) | O cliente precisa de outro passo para usar o resultado, como seguir outra URL ou reaproveitar uma cópia guardada. |
| `4xx` | 400 a 499 | Client Error (erro do cliente) | O servidor encontrou um problema com o pedido ou com as condições em que o recebeu. |
| `5xx` | 500 a 599 | Server Error (erro do servidor) | O servidor encontrou uma falha ou não conseguiu atender ao pedido. |

> [!example] Um pedido no balcão da biblioteca
> Você pede um livro. “Já vou consultar” se parece com `1xx`. “Aqui está” se parece com `2xx`. “O livro agora fica em outra unidade” se parece com `3xx`. “O número informado não corresponde a um livro do catálogo” se parece com `4xx`. “O sistema da biblioteca está fora do ar” se parece com `5xx`.
>
> A comparação vai até o tipo de recado. No HTTP, o número tem um significado definido pelo protocolo. O próximo passo também pode depender do método, dos cabeçalhos e do corpo.

## `1xx` na prática com `100 Continue`

Suponha que um app vá mandar um arquivo grande. Ele pode enviar primeiro a linha do pedido e os cabeçalhos, incluindo [[glossario/expect|`Expect: 100-continue`]]. Esse cabeçalho avisa que o app pretende aguardar uma indicação antes de enviar o corpo. O servidor pode conferir o que já recebeu e devolver [[glossario/expect|`100 Continue`]]. A conversa fica assim.

| Passo | Quem fala | O que envia | Como ler |
| --- | --- | --- | --- |
| 1 | Cliente | `POST /arquivos` com `Expect: 100-continue` | Vou enviar o arquivo no corpo. Confira primeiro os cabeçalhos. |
| 2 | Servidor | `HTTP/1.1 100 Continue` | Recebi a primeira parte. Pode mandar o corpo. |
| 3 | Cliente | Os bytes do arquivo | Aqui está o corpo do pedido que comecei. |
| 4 | Servidor | `HTTP/1.1 201 Created`, se gravar o arquivo com sucesso | Terminei e criei o recurso. |

O `100` é uma resposta **intermediária**, enviada antes da resposta final. Vale usar essa espera quando o corpo é grande e o servidor pode recusá-lo só pelas informações do começo. Se faltar autorização, por exemplo, o servidor pode devolver logo `401 Unauthorized` e o cliente pode poupar a transferência. Uma [[glossario/biblioteca|biblioteca]] HTTP pode cuidar dessa troca para a aplicação. O `100` confirma que o envio pode continuar, e o resultado do processamento vem depois.

## Do `2xx` ao `5xx` nos pedidos do dia a dia

| Pedido | Resposta | O que o cliente pode fazer |
| --- | --- | --- |
| `GET /produtos/42` | `HTTP/1.1 200 OK` | Ler o corpo e mostrar o produto. |
| `GET /catalogo-antigo` | `HTTP/1.1 301 Moved Permanently` | Consultar o destino informado no cabeçalho [[glossario/location\|Location]]. |
| `GET /produtos/99` | `HTTP/1.1 404 Not Found` | Mostrar que o produto não foi encontrado e conferir o endereço se houver dúvida. |
| `GET /produtos/42` | `HTTP/1.1 500 Internal Server Error` | Informar que a consulta falhou e, se fizer sentido, tentar novamente mais tarde. |

### Como interpretar `4xx` e `5xx`

Use `4xx` quando o servidor puder apontar um problema no pedido ou nas condições para atendê-lo. Um `404` pode vir de um endereço digitado errado, de um link desatualizado ou de um produto removido. “Erro do cliente” é o nome da classe HTTP. O código sozinho diz pouco sobre quem criou o link ou por que o produto sumiu.

Use `5xx` quando o problema estiver no lado que atende ao pedido. Por exemplo, o servidor de produtos tenta consultar o banco de dados, encontra uma falha inesperada e responde `500`. Se a falha for temporária, uma [[glossario/retry|nova tentativa]] pode funcionar. Antes de repetir uma operação que cria algo, lembre da [[programacao/protocolos-da-web/modulo-3/05-metodos-seguros-idempotentes-e-erros-comuns-de-semantica|aula 3.5]]. Se o primeiro `POST` já gravou o pedido antes de falhar, a repetição pode criar outro.

> [!example] Sem corpo deu `500`. Com corpo deu `200`.
> Imagine uma API em que `POST /orcamentos/calcular` exige um corpo JSON como `{"quantidade":2}`. Sem o corpo, falta um dado obrigatório. A API pode conferir isso antes de calcular e responder `400 Bad Request` com `{"erro":"Envie um corpo JSON com a quantidade"}`. Ao receber um corpo válido e concluir o cálculo, ela pode responder `200 OK`.
>
> Se o código tentar ler `quantidade` antes de verificar se recebeu o corpo, essa leitura pode causar uma falha e acabar em `500 Internal Server Error`. Nesse cenário, o cliente precisa enviar o corpo, e o servidor precisa tratar a falta dele. Se você só observou os dois códigos, a leitura antes da verificação é uma possibilidade. Os [[glossario/log|logs]] do servidor ajudam a descobrir a causa exata.
>
> A regra depende da operação. Se `GET /orcamentos/42` foi criado para buscar o orçamento pelo número no endereço, o pedido pode chegar sem corpo e dar certo.

## Leia o código junto com o resto da resposta

### Para onde ir com `301`

Um [[glossario/redirecionamento-http|redirecionamento]] HTTP permite encaminhar o cliente quando uma página muda de endereço. Se o cliente pedir `/catalogo-antigo`, o servidor pode responder `301 Moved Permanently` com o cabeçalho [[glossario/location|`Location`]] igual a `/catalogo`. O código avisa que a mudança é permanente. O cabeçalho diz qual é o destino. O navegador pode fazer uma segunda requisição, agora para `/catalogo`. Um `304 Not Modified` também começa com `3`, mas indica que o cliente pode usar a cópia que já tem em [[glossario/cache|cache]].

### Quanto esperar com `429`

Um [[glossario/limite-de-requisicoes|limite de requisições]] é uma regra que restringe quantos pedidos um cliente pode enviar durante um intervalo. Se um serviço aceitar dez pedidos por minuto e o app enviar o décimo primeiro antes de a janela acabar, o servidor pode responder `429 Too Many Requests`. Com [[glossario/retry-after|`Retry-After: 30`]], ele orienta o cliente a esperar 30 segundos antes de uma nova tentativa. O cabeçalho também pode trazer uma data e hora em vez de uma contagem em segundos.

### Qual campo corrigir com `422`

Na [[programacao/protocolos-da-web/modulo-1/05-o-que-e-um-back-end-e-o-que-ele-faz|aula 1.5]], validar foi conferir se os dados serviam para o pedido. Imagine `POST /pedidos` com o corpo `{"quantidade":0}`. Esse texto é [[glossario/json|JSON]] válido, mas o serviço exige quantidade maior que zero. Ele pode responder `422 Unprocessable Content` com `Content-Type: application/json` e o corpo `{"campo":"quantidade","erro":"Use um número maior que zero"}`. O código informa que o servidor entendeu o conteúdo e encontrou uma instrução que não pôde processar. O corpo aponta o campo a corrigir.

## Veja o status no PowerShell e no Chrome

Inicie o `respostas.js` da [[programacao/protocolos-da-web/modulo-2/02-a-anatomia-de-uma-resposta-http|aula 2.2]] com `node respostas.js`. Em outro terminal do PowerShell, rode um comando por vez.

```powershell
curl.exe -i http://127.0.0.1:3000/produtos/42
curl.exe -i http://127.0.0.1:3000/produtos/99
curl.exe -i -X DELETE http://127.0.0.1:3000/carrinho/42
```

Os dois primeiros comandos enviam `GET`. O `-X DELETE` escolhe o método `DELETE` no terceiro. O `-i` inclui a linha de status e os cabeçalhos antes do corpo. Leia nessa ordem.

1. **Linha de status**. Procure `200 OK`, `404 Not Found` ou `204 No Content`, conforme o pedido.
2. **Cabeçalhos**. Nos dois `GET`, procure `Content-Type: application/json`, que avisa como interpretar o corpo.
3. **Corpo**. Depois da linha em branco, o `200` mostra os dados do produto e o `404` mostra uma mensagem de erro. O `204` termina depois dos cabeçalhos.

Para ver os dois `GET` no Chrome, abra o DevTools com **F12**, escolha **Network / Rede** e carregue um dos endereços dos produtos. Na lista, selecione `42` ou `99` e siga esta ordem.

1. Em **Headers / Cabeçalhos**, a seção **General / Geral** mostra o endereço, o método e o **Status Code**.
2. Logo abaixo, **Response Headers** mostra os cabeçalhos recebidos. **Request Headers**, na seção seguinte, mostra os cabeçalhos enviados.
3. Em **Response / Resposta**, abra o texto do corpo devolvido pelo servidor.

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Sucesso com resultados diferentes
> Um app recebe `200 OK` ao consultar um endereço e `204 No Content` ao apagar um item. Qual é a classe dos dois códigos? Em qual resposta o código indica que o servidor encerrou a resposta sem corpo?
>
> > [!success]- Resposta
> > Os dois começam com `2`, então estão na classe `2xx`, de sucesso. No `204`, a resposta termina depois dos cabeçalhos.

> [!question] 2. A primeira resposta do envio
> Um app envia os cabeçalhos de `POST /fotos` com `Expect: 100-continue` e recebe `HTTP/1.1 100 Continue`. O que pode fazer agora? Em que momento descobre se a foto foi gravada?
>
> > [!success]- Resposta
> > Pode enviar o corpo com a foto. O `100` é intermediário. A resposta final, como `201 Created`, informa o resultado da gravação.

> [!question] 3. Um caminho mudou
> O navegador pede `/horarios` e recebe `301 Moved Permanently` com `Location: /agenda/horarios`. O que você consegue descobrir só pelo número? Qual endereço o navegador pode pedir em seguida?
>
> > [!success]- Resposta
> > O `301` avisa que o endereço mudou permanentemente. O cabeçalho `Location` informa o caminho `/agenda/horarios`.

> [!question] 4. A mesma mensagem para dois problemas?
> Um app de reservas recebe `422 Unprocessable Content` com o corpo `{"campo":"lugares","erro":"Informe pelo menos um lugar"}`. Em outro pedido, recebe `503 Service Unavailable` com `Retry-After: 60`. Que ação faz sentido em cada caso?
>
> > [!success]- Resposta
> > No `422`, o app pode pedir que a pessoa corrija `lugares`. No `503`, o serviço está indisponível e pede uma espera de 60 segundos antes de tentar de novo. Se a operação cria uma reserva, o app também precisa verificar se repetir o pedido pode criar outra.

Fontes: IETF: [RFC 9110, códigos de status](https://www.rfc-editor.org/rfc/rfc9110.html#section-15), [RFC 9112, linha de status](https://www.rfc-editor.org/rfc/rfc9112.html#section-4), [RFC 6585, status 429](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) · [Manual do curl](https://curl.se/docs/manpage.html#-i) · [Chrome DevTools, painel Network](https://developer.chrome.com/docs/devtools/network/reference#headers)

## De onde vêm as palavras

O glossário explica a origem de [[glossario/classe-de-status|classe]], [[glossario/codigo-de-status|status]] e termos que aparecem nas mensagens, como [[glossario/reason-phrase|reason phrase]], [[glossario/location|Location]] e [[glossario/retry-after|Retry-After]].

> [!tip] Para guardar
> Leia primeiro o algarismo da esquerda. `1xx` informa o andamento, `2xx` indica sucesso, `3xx` pede outro passo, `4xx` aponta um problema ligado ao pedido e `5xx` indica uma falha no atendimento. Depois, leia o código inteiro, os cabeçalhos e o corpo para decidir o próximo passo.

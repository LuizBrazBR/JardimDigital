---
title: "5.2 Content-Type e Accept: a negociação de conteúdo"
tags:
  - protocolos-da-web
  - http
---

Na [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|aula 5.1]], vimos que os cabeçalhos ficam entre a linha inicial e o corpo da mensagem. Agora vamos usar dois deles para entender como um aplicativo envia dados em um formato e pede a resposta em outro.

> [!abstract] Definição
> **[[glossario/content-type|Content-Type]] informa o formato do corpo da mensagem em que aparece; [[glossario/accept|Accept]] informa os formatos de resposta que o cliente aceita receber.** A escolha de uma versão disponível para o mesmo [[glossario/recurso|recurso]] é chamada [[glossario/negociacao-de-conteudo|negociação de conteúdo]].

## Primeiro, veja os dois lados

Uma [[glossario/api|API]] pode oferecer a ficha de Ana em [[glossario/json|JSON]] ou [[glossario/xml|XML]]. São duas maneiras de representar a mesma pessoa. O aplicativo envia um `GET` sem corpo e pede JSON:

```http
GET /usuarios/7 HTTP/1.1
Host: api.example
Accept: application/json

```

Se a API oferece JSON, responde assim:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":7,"nome":"Ana"}
```

O `Accept` está **no pedido** e fala da resposta desejada. O `Content-Type` está **na resposta** e fala do corpo que chegou. A [[glossario/representacao-http|representação]] escolhida aparece depois da linha em branco.

> [!example] Escolher um cardápio
> Você diz que consegue ler um cardápio em português ou inglês; o restaurante entrega a versão em português e identifica qual entregou. `Accept` se parece com as opções que você aceita; `Content-Type`, com a identificação da versão entregue. A comparação termina aí: no HTTP, esses campos descrevem formatos de dados, e o servidor pode ter outras regras para escolher ou responder.

## Quando o cliente também envia um corpo

Num `POST`, o aplicativo pode enviar JSON e aceitar texto simples na resposta. Cada campo continua falando de uma direção diferente:

```http
POST /usuarios HTTP/1.1
Host: api.example
Content-Type: application/json
Accept: text/plain

{"nome":"Ana"}
```

```http
HTTP/1.1 201 Created
Content-Type: text/plain; charset=utf-8

Usuário criado
```

O servidor lê o JSON do pedido porque o pedido declara `application/json`. O aplicativo lê o texto da resposta porque ela declara `text/plain`. Use `Content-Type` quando enviar um corpo cujo formato o destinatário precisa reconhecer. Use `Accept` quando o cliente precisar indicar quais respostas sabe processar. Um `GET` normalmente não tem corpo; por isso, não precisa declarar o formato de um corpo inexistente.

> [!info] Declarar JSON torna o corpo um JSON válido?
> Não. `Content-Type: application/json` é uma declaração. Se o corpo for `{nome:Ana}`, faltam aspas exigidas pela sintaxe do JSON, e o servidor pode rejeitar o pedido por corpo inválido. Isso é diferente de rejeitar um **formato** que ele não aceita. A sintaxe do JSON será detalhada no módulo 6.

## Como ler os nomes dos formatos

O valor `application/json` é um [[glossario/tipo-de-midia|tipo de mídia]]: `application` é o tipo principal e `json` é o subtipo. A barra separa as duas partes. O valor inteiro identifica o formato; `json` sozinho não é o valor do cabeçalho.

| Valor de Content-Type | O que o corpo contém; quando aparece |
| --- | --- |
| `application/json` | Dados JSON, frequentes em APIs. |
| `application/xml` | Dados XML, outro formato estruturado. |
| `text/html` | Uma página HTML. |
| `text/plain` | Texto simples. |
| `application/x-www-form-urlencoded` | Campos de formulário em pares como `nome=Ana&cidade=Rio`. O `&` separa os campos. |
| `multipart/form-data` | Partes separadas, úteis para enviar campos e arquivos no mesmo formulário. |
| `image/png`, `image/jpeg` | Bytes de uma imagem PNG ou JPEG. |

Um [[glossario/formulario-web|formulário]] é um conjunto de campos preenchidos pelo usuário. Um [[glossario/upload|upload]] envia um arquivo do cliente ao servidor. Use `multipart/form-data` quando o formulário inclui um arquivo; o `Content-Type` ainda precisa indicar qual separador foi usado entre as partes.

### Parâmetros depois do ponto e vírgula

Em `text/plain; charset=utf-8`, `text/plain` é o tipo de mídia, `;` começa um parâmetro, e [[glossario/charset|charset]] indica como converter os bytes do texto em caracteres. `utf-8` é a codificação escolhida. Isso ajuda a ler corretamente letras como `á`.

Em `multipart/form-data; boundary=abc123`, [[glossario/boundary|boundary]] dá o marcador que separa as partes do corpo. O corpo usa `--abc123` antes de cada parte e `--abc123--` no encerramento. O servidor precisa do mesmo marcador para encontrar os limites. Em ferramentas como o navegador, deixe a ferramenta montar o corpo e esse cabeçalho juntos.

## Preferências com `q`

```http
GET /usuarios/7 HTTP/1.1
Host: api.example
Accept: application/json, application/xml;q=0.5, text/html;q=0.1

```

Leia o valor de `Accept` da esquerda para a direita, separando cada opção pela vírgula:

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `application/json` | Primeira opção | Aceita JSON; sem `q` escrito, o peso padrão é `1`. |
| `,` | Separador | Começa outra opção. |
| `application/xml;q=0.5` | Segunda opção e peso | Aceita XML com peso `0.5`. |
| `text/html;q=0.1` | Terceira opção e peso | Aceita HTML com peso `0.1`. |

O parâmetro `q` vai de `0` a `1`: valores maiores indicam maior preferência; `q=0` significa que a opção não é aceitável. Se a API tiver JSON e XML, JSON é a preferência declarada. Se tiver apenas XML, XML também serve. O servidor considera os formatos que consegue produzir e pode aplicar outras regras; a ordem escrita, sozinha, não obriga a escolha. O ponto em `0.5` é a marca decimal usada nesse cabeçalho. [RFC 9110, pesos](https://www.rfc-editor.org/rfc/rfc9110.html#section-12.4.2)

## Quando os formatos não combinam

| Situação | Resposta possível | Por quê |
| --- | --- | --- |
| O pedido declara `Content-Type: application/xml`, mas a rota só aceita JSON. | `415 Unsupported Media Type` | O servidor não aceita o **formato do corpo recebido** nessa rota. |
| O pedido aceita apenas `application/xml`, mas a rota só produz JSON e respeita essa restrição. | `406 Not Acceptable` | O servidor não tem uma **resposta em formato aceitável** para o cliente. |
| O pedido declara JSON, mas o corpo contém JSON malformado. | `400 Bad Request`, por exemplo | O formato declarado é aceito; o problema está nos dados enviados. |

> [!info]- O servidor sempre responde 406 se não conseguir atender `Accept`?
> Não necessariamente. A especificação HTTP permite que ele ignore a preferência e envie uma representação disponível; o cliente deve conferir o `Content-Type` que veio na resposta. Já `415` indica que o formato do corpo enviado não é aceito. [RFC 9110, Accept](https://www.rfc-editor.org/rfc/rfc9110.html#section-12.5.1) · [RFC 9110, 406](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.7) · [RFC 9110, 415](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.16)

## Veja os campos na prática

```powershell
curl.exe --http1.1 -v -H "Accept: text/html" https://example.com/
```

`curl.exe` executa o programa no PowerShell; `--http1.1` pede HTTP/1.1; `-v` mostra os detalhes; `-H` acrescenta o cabeçalho do pedido. Na saída, linhas com `>` são enviadas pelo cliente: procure `Accept`. Depois, linhas com `<` são recebidas: procure o status e `Content-Type`. O corpo vem após os cabeçalhos. O servidor público pode mudar o que devolve.

No DevTools, abra **Network**, selecione o pedido do documento e entre em **Headers**. A interface mostra **General** (URL, método e status), depois **Response Headers** (campos do servidor) e **Request Headers** (campos do navegador). Procure `Content-Type` na resposta e `Accept` no pedido. A aba **Response** mostra o corpo. [Chrome DevTools](https://developer.chrome.com/docs/devtools/network/reference/#headers)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Dois sentidos
> Um aplicativo envia `{"nome":"Bia"}` e só consegue ler uma resposta em texto simples. Quais cabeçalhos deve colocar no pedido?
>
> > [!success]- Resposta
> > `Content-Type: application/json` descreve o corpo enviado; `Accept: text/plain` informa o que aceita receber.

> [!question] 2. Qual status examinar?
> Uma rota só recebe JSON e só devolve HTML. O cliente envia um corpo XML e pede apenas HTML. Qual problema de formato existe e qual status o representa?
>
> > [!success]- Resposta
> > O corpo enviado está em XML, que a rota não aceita: `415 Unsupported Media Type`. Pedir HTML combina com a resposta disponível.

> [!question] 3. Segunda opção
> Um cliente envia `Accept: application/json, application/xml;q=0.5`. A API só produz XML. Ela consegue atender o pedido? Que `Content-Type` indica o corpo devolvido?
>
> > [!success]- Resposta
> > Sim. XML foi aceito como segunda opção. A resposta usa `Content-Type: application/xml` se devolver XML.

## De onde vêm as palavras

As origens de *Content-Type*, *Accept*, *XML*, *boundary* e *tipo de mídia* estão nas respectivas entradas do glossário.

> [!tip] Para guardar
> Olhe primeiro para a direção da mensagem: `Content-Type` descreve o corpo **dela**; `Accept` declara os formatos que o cliente aceita **na resposta**. `415` trata do formato enviado, e `406` pode tratar do formato pedido para receber.

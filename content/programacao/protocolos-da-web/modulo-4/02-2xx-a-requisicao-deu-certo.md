---
title: "4.2 2xx: a requisição deu certo"
tags:
  - protocolos-da-web
  - http
---

Na [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|aula 4.1]], vimos que o primeiro algarismo indica a [[glossario/classe-de-status|classe de status]]. Agora vamos usar o número inteiro para entender o que aconteceu quando o pedido deu certo. Consultar um livro, cadastrar outro e retirar um item do carrinho são três resultados diferentes.

> [!abstract] Definição
> **A classe `2xx` indica que o servidor recebeu, entendeu e aceitou a [[glossario/requisicao|requisição]].** O [[glossario/codigo-de-status|código de status]] específico informa o resultado. Nesta aula, `200` confirma sucesso, `201` confirma a criação de um [[glossario/recurso|recurso]] e `204` confirma sucesso com uma [[glossario/resposta|resposta]] que termina após os cabeçalhos.

| Código | O que informa | Quando usar |
| --- | --- | --- |
| `200 OK` | A operação deu certo. | Ao consultar um livro ou devolver os dados atualizados depois de uma edição. |
| `201 Created` | A operação criou um recurso. | Ao cadastrar um livro novo. |
| `204 No Content` | A operação deu certo e a resposta termina após os cabeçalhos. | Ao remover um item do carrinho e enviar só a confirmação. |

> [!example] Três pedidos no balcão da biblioteca
> Você pede a ficha de um livro e recebe a ficha. Isso lembra o `200`. Ao cadastrar um livro novo, recebe um comprovante com o número atribuído a ele. Isso lembra o `201`. Ao pedir a retirada de um livro de uma lista, pode receber só um “pronto”. Isso lembra o `204`.
>
> A comparação vale para o tipo de recado. No HTTP, o número faz parte da resposta, e um cliente pode ler os cabeçalhos mesmo quando a resposta termina sem corpo.

## `200 OK` ao devolver o resultado

Na [[programacao/protocolos-da-web/modulo-3/01-get-o-metodo-para-ler-dados|aula 3.1]], o `GET` servia para consultar um recurso. Neste exemplo, o aplicativo pede o livro de número `12`.

```http
GET /livros/12 HTTP/1.1
Host: api.example.org

```

O servidor encontra o livro e responde com os dados. O [[glossario/cabecalho|cabeçalho]] `Content-Type: application/json` diz que o [[glossario/corpo|corpo]], depois da linha em branco, está em [[glossario/json|JSON]]. `Content-Length: 33` indica quantos bytes tem o JSON em UTF-8, sem contar a quebra de linha usada para exibir o bloco.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 33

{"id":12,"titulo":"Mapa do Céu"}
```

Também cabe `200` quando um `PUT` ou um `PATCH` atualiza o livro e devolve os dados já atualizados. O aplicativo pode usar esses dados para atualizar a tela. Veja a [[programacao/protocolos-da-web/modulo-3/03-put-e-patch-atualizacao-total-e-parcial|aula 3.3]] para relembrar o que cada método altera.

> [!info]- Um `200` sempre tem corpo?
> O corpo depende do método e da operação. Na [[programacao/protocolos-da-web/modulo-3/04-delete-head-e-options-remover-e-consultar|aula 3.4]], vimos que um `HEAD` bem-sucedido pode responder `200` e termina após os cabeçalhos, como exige o método. O `204` é o código que por si só informa que a resposta termina após os cabeçalhos.

## `201 Created` ao criar um recurso

Na [[programacao/protocolos-da-web/modulo-3/02-post-o-metodo-para-criar-recursos|aula 3.2]], o cliente enviou um `POST` para o endereço da [[glossario/colecao|coleção]]. Aqui, a coleção é `/livros`. O cliente envia o título no corpo e o servidor escolhe o número do novo livro.

```http
POST /livros HTTP/1.1
Host: api.example.org
Content-Type: application/json
Content-Length: 23

{"titulo":"Maré Alta"}
```

O servidor cadastra o livro e atribui o número `13`. Esse é o [[glossario/identificador|identificador]], um valor que distingue o livro dos outros cadastrados, mesmo que dois tenham o mesmo título. No JSON abaixo, `id` é o nome do campo e `13` é o valor. O cabeçalho [[glossario/location|Location]] indica o caminho do novo recurso.

```http
HTTP/1.1 201 Created
Location: /livros/13
Content-Type: application/json
Content-Length: 31

{"id":13,"titulo":"Maré Alta"}
```

| Parte da resposta | O que diz ao cliente |
| --- | --- |
| `201 Created` | O livro foi cadastrado. |
| `Location: /livros/13` | O novo livro está no caminho `/livros/13` do mesmo site. O aplicativo pode consultar esse endereço depois. |
| Corpo com `"id":13` e `"titulo":"Maré Alta"` | Estes são os dados que o aplicativo já pode mostrar. |

> [!info]- Onde o cliente encontra o recurso se faltar `Location`?
> A regra do `201` usa o endereço da própria requisição quando a resposta vem sem `Location`. Isso faz sentido, por exemplo, se `PUT /livros/13` criar um livro exatamente nesse endereço. Já no `POST /livros` do exemplo, `Location` ajuda porque o pedido foi para a coleção e o livro ganhou um endereço próprio. O corpo com os dados é comum e pode ser omitido.

## `204 No Content` ao confirmar sem devolver dados

O aplicativo quer retirar o item de número `7` do carrinho. Ele já sabe qual item remover da tela depois da confirmação.

```http
DELETE /carrinho/itens/7 HTTP/1.1
Host: api.example.org

```

O servidor retira o item e responde `204`. Neste exemplo, a linha em branco logo abaixo da linha de status já fecha a seção de cabeçalhos.

```http
HTTP/1.1 204 No Content

```

Uma resposta `204` pode trazer cabeçalhos e termina na linha em branco depois deles. Ela vem sem corpo, portanto o aplicativo usa o status como confirmação e pode retirar o item da tela. Se a API quiser devolver o carrinho atualizado em JSON, pode usar `200`. Um `PUT` ou `PATCH` também pode devolver `204` quando a alteração foi aplicada e basta confirmar.

> [!info]- E se o servidor só aceitou o pedido para fazer depois?
> Um `202 Accepted` significa que o servidor aceitou o pedido para processamento e que a operação ainda está pendente. Por exemplo, o servidor aceitou preparar um relatório e ainda vai gerá-lo. Nos exemplos com `201` e `204` desta aula, o cadastro e a remoção já aconteceram.

## Veja a diferença no PowerShell

Com o `respostas.js` da [[programacao/protocolos-da-web/modulo-2/02-a-anatomia-de-uma-resposta-http|aula 2.2]] rodando, compare um `GET` e um `DELETE` do servidor de exercício.

```powershell
curl.exe -i http://127.0.0.1:3000/produtos/42
curl.exe -i -X DELETE http://127.0.0.1:3000/carrinho/42
```

O `-X DELETE` escolhe o método do segundo pedido. O `-i` inclui a linha de status e os cabeçalhos na saída. Leia primeiro o status, depois os cabeçalhos e, depois da linha em branco, o corpo quando existir. No primeiro comando, você verá `200` e os dados do produto. No segundo, verá `204` e a saída termina após os cabeçalhos, como no exemplo do carrinho.

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Salvar e atualizar a tela
> Um `PATCH /perfis/8` troca o nome exibido e devolve o perfil atualizado em JSON. Qual código entre `200`, `201` e `204` combina com a resposta? Por quê?
>
> > [!success]- Resposta
> > `200 OK`. O servidor atualizou um perfil que já existia e o corpo traz os dados para atualizar a tela.

> [!question] 2. Descobrir o endereço da nova reserva
> Um `POST /reservas` cria uma reserva. A resposta inclui `Location: /reservas/81` e o corpo `{"id":81}`. Qual código comunica a criação? Qual parte informa diretamente o caminho para consultar a reserva?
>
> > [!success]- Resposta
> > `201 Created` comunica a criação. `Location` indica o caminho `/reservas/81`. O corpo dá ao cliente o identificador da reserva.

> [!question] 3. Confirmar a remoção
> Um `DELETE /favoritos/6` remove o favorito. A API só precisa confirmar o sucesso. Qual código serve? O cliente deve esperar um JSON depois dos cabeçalhos?
>
> > [!success]- Resposta
> > `204 No Content`. O próprio código confirma a remoção e a resposta acaba após os cabeçalhos.

> [!question] 4. Dois pedidos com o mesmo método
> A API permite criar um documento novo com `PUT /documentos/9`. Na primeira vez, o documento ainda não existe e é criado. Na segunda, ele já existe e o servidor o substitui e devolve os novos dados em JSON. Quais códigos descrevem melhor os dois resultados?
>
> > [!success]- Resposta
> > `201 Created` na primeira vez, porque o documento passou a existir naquele endereço. `200 OK` na segunda, porque o servidor substituiu um documento que já existia e devolveu os dados atualizados.

Fontes: IETF: [RFC 9110, classe 2xx e códigos de sucesso](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3), [PUT](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.4), [Location](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.2) · [Manual do curl](https://curl.se/docs/manpage.html#-i)

## De onde vêm as palavras

O glossário explica as origens de [[glossario/codigo-de-status|status]], [[glossario/identificador|identificador]] e [[glossario/location|Location]].

> [!tip] Para guardar
> Use `200` para confirmar sucesso e devolver o resultado quando a operação pede dados, `201` para avisar que um recurso foi criado e `204` para confirmar sucesso sem corpo na resposta. O resultado da operação ajuda a escolher o código.

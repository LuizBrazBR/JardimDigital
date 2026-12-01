---
title: "4.3 3xx: redirecionamentos"
tags:
  - protocolos-da-web
  - http
---

Na [[programacao/protocolos-da-web/modulo-4/02-2xx-a-requisicao-deu-certo|aula 4.2]], vimos como o [[glossario/codigo-de-status|código de status]] `200 OK` indica que um `GET` deu certo e pode trazer o conteúdo pedido no [[glossario/corpo|corpo da resposta]]. Agora vamos ver como o [[glossario/cliente|cliente]] chega ao conteúdo quando recebe um `3xx`.

> [!abstract] Definição
> **Um status `3xx` indica que o cliente precisa de mais um passo para completar o pedido.** Com `301` e `302`, o passo é pedir outra [[glossario/url|URL]]. Com `304`, o passo é reaproveitar uma resposta guardada em [[glossario/cache|cache]].

| Status | Nome | Próximo passo |
| --- | --- | --- |
| `301` | Moved Permanently | Usar o novo endereço e atualizar as referências ao endereço antigo. |
| `302` | Found | Usar o endereço de destino desta vez e manter o endereço original como referência. |
| `304` | Not Modified | Usar o corpo que já está no cache. |

## Como o navegador segue um redirecionamento

No [[glossario/redirecionamento-http|redirecionamento HTTP]], o [[glossario/servidor|servidor]] informa o destino no [[glossario/cabecalho|cabeçalho]] [[glossario/location|Location]]. Quando o navegador segue essa indicação, ele envia uma segunda [[glossario/requisicao|requisição]]. Por isso, a barra de endereço pode mostrar só a página final, embora tenham ocorrido dois pedidos.

> [!example] A biblioteca mudou de endereço
> Você vai até a biblioteca e encontra um aviso com o endereço novo. Para pegar um livro, ainda precisa ir até lá. No HTTP, o aviso corresponde à primeira resposta, o endereço escrito no aviso corresponde ao `Location` e a segunda viagem corresponde ao novo `GET`. A comparação vai até os dois passos. Na web, o navegador costuma fazer o segundo pedido automaticamente.

### 301 Moved Permanently — a mudança é definitiva

Use `301` quando o destino passa a ser o endereço oficial do [[glossario/recurso|recurso]]. Exemplos: uma loja muda de [[glossario/dominio|domínio]], um site reorganiza seus endereços ou uma página passa a ser servida em [[glossario/https|HTTPS]]. Quem mantém os links pode atualizá-los para que futuras visitas comecem no endereço novo.

Primeiro, o navegador pede a página no domínio antigo. Os blocos mostram as partes relevantes de cada mensagem HTTP/1.1.

```http
GET /catalogo HTTP/1.1
Host: loja-antiga.example
```

```http
HTTP/1.1 301 Moved Permanently
Location: https://loja-nova.example/produtos
Content-Length: 0
```

Depois, o navegador usa o endereço completo do `Location` para pedir `/produtos` em `loja-nova.example`.

### 302 Found — a mudança é temporária

Use `302` quando o destino vale para aquela visita, mas o endereço original continua sendo a referência. Uma loja pode levar quem tenta abrir o pagamento a uma página de manutenção. Uma área restrita também pode levar alguém à tela de entrada enquanto a [[glossario/autenticacao|autenticação]] estiver pendente, ou seja, enquanto o site ainda precisar confirmar quem está acessando a conta.

```http
GET /pagamento HTTP/1.1
Host: loja.example
```

```http
HTTP/1.1 302 Found
Location: /manutencao
Content-Length: 0
```

Como `Location` começa com `/`, o navegador usa o mesmo domínio e o mesmo [[glossario/esquema|esquema]] (`https`, por exemplo), trocando o [[glossario/caminho|caminho]] por `/manutencao`. Quem quiser voltar ao pagamento continua usando o link `/pagamento`.

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `GET /pagamento HTTP/1.1` | Linha inicial da requisição | Pede o caminho `/pagamento` com o método `GET`. |
| `Host: loja.example` | Cabeçalho da requisição | Informa em qual domínio o cliente está fazendo o pedido. |
| `HTTP/1.1 302 Found` | Linha de status | Informa que o destino vale temporariamente. |
| `Location: /manutencao` | Cabeçalho da resposta | Indica o caminho que o cliente pode pedir agora. |
| `Content-Length: 0` | Cabeçalho da resposta | Informa que esta resposta específica tem zero bytes de corpo. |

> [!info]- Onde aparecem os dois pedidos no navegador?
> Em um site que redireciona, abra **DevTools → Network**, ative **Preserve log** para manter a lista durante a navegação e acesse o endereço inicial. Pela ordem de início, procure primeiro a linha do endereço inicial (`301` ou `302`) e depois a linha do endereço de destino (por exemplo, `200`). Ao selecionar a primeira linha, a aba **Headers** mostra **General**, com a URL e o status, e **Response Headers**, com o `Location`. Ao selecionar a segunda, **General** mostra a URL e o status desse novo pedido. [Documentação do Chrome DevTools](https://developer.chrome.com/docs/devtools/network/reference/#preserve-log)

## 304 Not Modified — reaproveite a cópia guardada

Quando o navegador já tem uma cópia em cache e precisa confirmar se ela ainda serve, ele pode enviar uma [[glossario/requisicao-condicional|requisição condicional]]. É um pedido cujo resultado depende de uma condição que o servidor verifica. No exemplo abaixo, a condição é que a etiqueta da versão atual seja diferente da etiqueta da cópia guardada. Se o servidor confirma que a cópia serve, responde `304` sem corpo. O navegador lê o corpo da resposta anterior no próprio cache e economiza o tráfego que seria gasto para baixar o mesmo conteúdo.

### ETag e If-None-Match

Ao responder o primeiro `GET /aviso.txt`, o servidor envia o aviso `Sala aberta` e o cabeçalho [[glossario/etag|ETag]]. `ETag` é o nome do cabeçalho e `"v1"` é o valor, uma etiqueta que diferencia versões do aviso.

```http
HTTP/1.1 200 OK
ETag: "v1"
Content-Type: text/plain
Content-Length: 11

Sala aberta
```

`Content-Type: text/plain` indica que o aviso é texto simples. O navegador guarda o aviso junto com a etiqueta. Quando precisa conferir a cópia, ele põe o valor guardado em outro cabeçalho, o [[glossario/if-none-match|If-None-Match]].

```http
GET /aviso.txt HTTP/1.1
Host: biblioteca.example
If-None-Match: "v1"
```

Nesse `GET`, leia `If-None-Match: "v1"` como “mande o conteúdo se a etiqueta atual for diferente de `"v1"`”. As aspas fazem parte do valor enviado no exemplo. O servidor compara a etiqueta enviada pelo navegador com a etiqueta que usaria para responder ao `GET` naquele momento.

| Etiqueta enviada | Etiqueta atual | Resposta do servidor | O que o navegador usa |
| --- | --- | --- | --- |
| `"v1"` | `"v1"` | `304` com a etiqueta atual e sem corpo. | O aviso `Sala aberta` que já estava guardado. |
| `"v1"` | `"v2"` | `200` com a nova etiqueta e o corpo atualizado. | O aviso `Sala fechada` que acabou de receber. |

Os dois resultados possíveis para esse exemplo aparecem abaixo, primeiro se a etiqueta coincide e depois se ela mudou.

```http
HTTP/1.1 304 Not Modified
ETag: "v1"
```

```http
HTTP/1.1 200 OK
ETag: "v2"
Content-Type: text/plain
Content-Length: 12

Sala fechada
```

> [!example] Confira a versão do aviso antes de pedir outra cópia
> Você já tem o aviso da biblioteca com a etiqueta `"v1"`. Se a biblioteca confirma que ainda usa `"v1"`, você consulta a folha que trouxe. Se a biblioteca está na `"v2"`, ela entrega a folha atualizada. A comparação vale para a decisão de aproveitar ou trocar a cópia. No HTTP, a comparação é feita pelas etiquetas e o `304` pode trazer cabeçalhos mesmo com o corpo ausente.

Use essa consulta quando houver uma resposta guardada que precise ser conferida antes de reaproveitar. O módulo 5 volta a esse fluxo na aula sobre cache. [RFC 9110, requisições condicionais](https://www.rfc-editor.org/rfc/rfc9110.html#section-13) · [RFC 9110, status 3xx](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Troca de endereço do cardápio
> Um restaurante trocou de domínio de vez. O cardápio saiu de `https://antigo.example/cardapio` e passou para `https://novo.example/menu`. Que status e cabeçalho o servidor antigo deveria enviar? Qual URL vai nos links publicados daqui em diante?
>
> > [!success]- Resposta
> > Envie `301 Moved Permanently` com `Location: https://novo.example/menu`. Os links publicados podem apontar direto para `https://novo.example/menu`.

> [!question] 2. A página da promoção
> Um navegador pede `https://loja.example/ofertas` e recebe esta resposta. Qual URL ele pede em seguida? Qual endereço você colocaria em um link permanente para as ofertas da loja?
>
> ```http
> HTTP/1.1 302 Found
> Location: /promocao-de-hoje
> Content-Length: 0
> ```
>
> > [!success]- Resposta
> > O navegador pede `https://loja.example/promocao-de-hoje`. Para o link permanente, use `https://loja.example/ofertas`, porque o `302` indica um destino temporário.

> [!question] 3. A cópia do horário
> O navegador tem uma cópia de `/horario.txt` com a etiqueta `"horario-a"`. Ao conferir a cópia, envia o pedido abaixo. Que resposta ele recebe se a etiqueta atual no servidor for `"horario-a"`? E se for `"horario-b"` e o arquivo continuar acessível?
>
> ```http
> GET /horario.txt HTTP/1.1
> Host: biblioteca.example
> If-None-Match: "horario-a"
> ```
>
> > [!success]- Resposta
> > Se a etiqueta atual for `"horario-a"`, o servidor responde `304 Not Modified` sem corpo e o navegador usa a cópia guardada. Se for `"horario-b"`, o servidor responde `200 OK` com `ETag: "horario-b"` e o novo horário no corpo.

> [!tip] Para guardar
> Leia o `Location` no `301` e no `302` para saber qual URL vem a seguir. Atualize os links quando a mudança for definitiva (`301`) e preserve a referência original quando for temporária (`302`). Ao receber `304` numa consulta ao cache, use o corpo que já estava guardado.

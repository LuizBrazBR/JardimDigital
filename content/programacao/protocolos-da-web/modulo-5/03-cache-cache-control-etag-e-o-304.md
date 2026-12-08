---
title: "5.3 Cache: Cache-Control, ETag e o 304"
tags:
  - protocolos-da-web
  - http
  - cache
---

Na [[programacao/protocolos-da-web/modulo-5/02-content-type-e-accept-a-negociacao-de-conteudo|aula 5.2]], vimos como o cliente pede um formato e o servidor identifica o corpo enviado. Agora vamos entender quando esse corpo pode ser guardado e reaproveitado, sem baixar os mesmos dados a cada acesso.

> [!abstract] Definição
> **O [[glossario/cache|cache HTTP]] guarda respostas para reutilizá-las conforme as regras de [[glossario/cache-control|Cache-Control]]. Quando precisa conferir uma cópia, o cliente pode enviar a etiqueta [[glossario/etag|ETag]] em [[glossario/if-none-match|If-None-Match]]; um `304 Not Modified` confirma o reaproveitamento do corpo guardado.**

## Primeiro, guardar e reutilizar

Pense em uma página que mostra o mesmo aviso várias vezes. O navegador faz este pedido:

```http
GET /aviso.txt HTTP/1.1
Host: site.example

```

O servidor responde:

```http
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Cache-Control: max-age=60
Content-Length: 3

Oi!
```

O corpo considerado aqui é exatamente `Oi!`, sem quebra de linha final: são 3 bytes em UTF-8. O navegador pode guardar o corpo e os cabeçalhos. Numa nova consulta, enquanto a resposta estiver dentro do prazo permitido, pode usar essa cópia sem enviar outro pedido ao servidor. Isso economiza tempo de espera e dados transmitidos.

`max-age=60` permite reutilizar uma resposta com idade inferior a 60 segundos. No caso simples de uma resposta recém-gerada, esse prazo fica próximo de um minuto após recebê-la. Uma cópia que já passou por outro cache pode chegar com parte desse tempo consumida; receber a resposta não reinicia automaticamente sua idade. [RFC 9111, idade](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.3)

> [!example] A cópia do cardápio
> Você guarda uma foto do cardápio e o restaurante avisa que pode consultá-la durante um minuto. Dentro desse prazo, olhar a foto dispensa perguntar tudo outra vez. Depois, você confere se algo mudou. A analogia termina aí: no HTTP, programas calculam a idade da resposta e seguem cabeçalhos; a fotografia não faz essa conferência sozinha.

## Cache-Control: guardar, conferir e escolher o prazo

Cada instrução dentro do valor de `Cache-Control` é chamada **diretiva**. As vírgulas separam instruções que devem ser consideradas juntas.

| Diretiva na resposta | O que determina | Quando usar |
| --- | --- | --- |
| `no-store` | Os caches não devem armazenar essa resposta. | Quando a resposta exige evitar armazenamento em cache, como em certos dados sensíveis. |
| `no-cache` | A resposta pode ser armazenada, mas cada reutilização exige conferência bem-sucedida com o servidor. | Quando é preciso confirmar a versão antes de usá-la novamente. |
| `max-age=60` | A resposta pode ser reutilizada enquanto sua idade for inferior a 60 segundos, respeitando as demais regras. | Quando uma pequena demora para enxergar mudanças é aceitável. |
| `public` | Autoriza armazenamento também em caches compartilhados, sujeito às outras regras. | Conteúdo destinado a várias pessoas, como um logotipo público. |
| `private` | Restringe o armazenamento a caches privados, como o do navegador. | Respostas específicas de um usuário. |

`no-cache` e `no-store` dão ordens diferentes: o primeiro permite guardar para conferir depois; o segundo manda não guardar. `private` também permite armazenamento, mas restringe **quem** pode armazenar. Essas regras orientam caches HTTP; `private` não criptografa os dados nem substitui o controle de acesso. [MDN, Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)

### Cache privado, proxy e CDN

Um cache **privado** atende a um usuário; um cache **compartilhado** pode atender a vários. Um [[glossario/proxy|proxy]] é um intermediário que recebe e encaminha mensagens e pode manter um cache compartilhado.

Uma [[glossario/cdn|CDN]] é uma rede de servidores distribuídos por vários locais para entregar conteúdo. Ela pode guardar uma imagem pública e entregar a mesma cópia a muitos visitantes, reduzindo pedidos ao servidor original. A resposta `Cache-Control: private, no-cache` permite que o navegador guarde uma ficha pessoal, exige conferência antes de reutilizá-la e impede seu armazenamento em caches compartilhados. [MDN, cache HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)

### Um arquivo que muda de endereço quando muda de conteúdo

Para um logotipo público, o servidor pode responder ao pedido de `/static/logo-v3.png` com:

```http
HTTP/1.1 200 OK
Content-Type: image/png
Cache-Control: public, max-age=31536000, immutable
```

Este bloco mostra apenas a linha de status e os cabeçalhos relevantes; os bytes da imagem foram omitidos.

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `public` | Permissão de compartilhamento | Permite armazenamento também por caches compartilhados. |
| `max-age=31536000` | Prazo em segundos | Define 365 dias: 365 vezes 24 horas, vezes 60 minutos, vezes 60 segundos. |
| `immutable` | Declaração de que não haverá mudança durante o prazo | Orienta a dispensar conferências desnecessárias enquanto a resposta estiver dentro da validade. |

`immutable` significa “imutável”. Use essa combinação quando o conteúdo daquela URL permanecer igual durante o prazo. Ao mudar a imagem, publique, por exemplo, `/static/logo-v4.png` e atualize o endereço na página. Trocar só o arquivo em `logo-v3.png` pode deixar visitantes vendo a cópia antiga por muito tempo. `immutable` não torna o prazo infinito. [RFC 8246](https://www.rfc-editor.org/rfc/rfc8246.html#section-2)

## Revalidação: perguntar se a cópia ainda serve

[[glossario/revalidacao|Revalidar]] é conferir com o servidor se uma resposta guardada ainda pode ser reutilizada. Isso acontece, por exemplo, quando `max-age` vence ou quando `no-cache` exige a conferência. Vencer o prazo não prova que o conteúdo mudou: significa que o cache já não pode confiar somente naquele prazo para reutilizá-lo.

O servidor pode fornecer um `ETag`, uma etiqueta da [[glossario/representacao-http|representação]] escolhida. A etiqueta pode parecer `"perfil-7-v1"` ou uma sequência de letras e números. O cliente guarda o valor e o devolve como recebeu, inclusive as aspas. **ETag é opcional**; o HTTP não exige que toda resposta tenha um.

### 1. Primeiro acesso: chega o corpo

```http
GET /api/perfil/7 HTTP/1.1
Host: api.example

```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: private, no-cache
ETag: "perfil-7-v1"
Content-Length: 27

{"id":7,"nome":"Ana Souza"}
```

O corpo [[glossario/json|JSON]] tem 27 bytes, sem quebra de linha final. O navegador pode guardá-lo com a etiqueta, mas precisa conferir antes de reutilizar.

### 2. Próximo acesso: o cliente envia a etiqueta

```http
GET /api/perfil/7 HTTP/1.1
Host: api.example
If-None-Match: "perfil-7-v1"

```

Isso é uma [[glossario/requisicao-condicional|requisição condicional]]: o cliente pede o recurso com uma condição. `If-None-Match` significa “se nenhuma coincidir”. Neste `GET`, leia: “envie o corpo se a etiqueta atual não coincidir com a que estou enviando”.

### 3. Se a versão continua igual: chega 304

```http
HTTP/1.1 304 Not Modified
Cache-Control: private, no-cache
ETag: "perfil-7-v1"

```

O `304` termina sem corpo. O navegador usa o corpo que já guardou e atualiza as informações de cache com os campos recebidos. Este exemplo omite campos adicionais, como `Date`, para destacar a comparação.

Como vimos na [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|aula 4.3]], `304` pertence à classe 3xx, mas aqui o cliente continua usando a cópia disponível para o mesmo recurso. Não há troca de endereço nesse processo.

### 4. Se a versão mudou: chega um novo 200

Se o nome passou a ser Ana Lima, a etiqueta anterior já não corresponde à representação atual. O servidor pode responder:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: private, no-cache
ETag: "perfil-7-v2"
Content-Length: 26

{"id":7,"nome":"Ana Lima"}
```

O navegador substitui o corpo antigo pelo novo, de 26 bytes, e guarda a nova etiqueta. As etiquetas deste exemplo são escolhidas pelo servidor; não são contas que o navegador precisa refazer. [RFC 9110, ETag](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.8.3) · [RFC 9110, 304](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.5)

> [!info] O que o 304 economiza?
> A transferência do corpo. Ainda existe uma ida ao servidor e uma resposta com cabeçalhos. O servidor também precisa verificar a condição; quanto trabalho interno ele poupa depende da aplicação. Já uma cópia reutilizada dentro do prazo pode dispensar inteiramente esse pedido. Se não houver um validador utilizável, como ETag ou data de alteração, pode ser necessário buscar uma resposta completa.

## Last-Modified e If-Modified-Since: conferir por data

[[glossario/last-modified|Last-Modified]] informa a data da última alteração segundo o servidor. [[glossario/if-modified-since|If-Modified-Since]] devolve essa data no pedido para consultar se houve mudança depois dela.

Uma primeira resposta pode trazer:

```http
HTTP/1.1 200 OK
Cache-Control: no-cache
Last-Modified: Tue, 08 Dec 2026 12:00:00 GMT
```

Este recorte mostra apenas os cabeçalhos relevantes; o corpo foi omitido. Depois de guardar a resposta, o cliente pode conferir assim:

```http
GET /aviso.txt HTTP/1.1
Host: site.example
If-Modified-Since: Tue, 08 Dec 2026 12:00:00 GMT

```

Sem alteração posterior à data informada, o servidor pode confirmar com:

```http
HTTP/1.1 304 Not Modified
Cache-Control: no-cache
Last-Modified: Tue, 08 Dec 2026 12:00:00 GMT

```

Com alteração posterior, envia `200` e o corpo atual. A [[glossario/date-http|data HTTP]] indica dia da semana, dia do mês, mês, ano, horário e `GMT`, o fuso de referência. Aqui, `Tue` é terça-feira e `Dec` é dezembro.

Use a data quando o servidor fornecer esse validador, especialmente se não houver ETag. Ela tem precisão de segundos e depende de o servidor determinar corretamente a última alteração; mudanças rápidas podem ser difíceis de distinguir só pela data. Quando os dois campos condicionais aparecem juntos, `If-None-Match` tem precedência. [MDN, If-Modified-Since](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/If-Modified-Since)

## Expires e Pragma: campos antigos que ainda aparecem

[[glossario/expires|Expires]] define uma data e hora para o fim da validade. Por exemplo, `Expires: Tue, 08 Dec 2026 12:01:00 GMT` indica esse instante, enquanto `max-age=60` indica uma duração. Quando `max-age` está presente, ele tem precedência sobre `Expires`.

[[glossario/pragma|Pragma]] é um campo antigo. `Pragma: no-cache` foi usado em pedidos para compatibilidade com caches HTTP/1.0; seu significado em respostas não foi definido como substituto confiável de `Cache-Control`. Em configurações atuais, use `Cache-Control` para declarar essas regras. [RFC 9111, Expires](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.3) · [RFC 9111, Pragma](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.4)

## Observe uma revalidação no navegador

No Chrome, abra o DevTools e a aba **Network**. Deixe **Disable cache** desmarcado, abra uma página e selecione um pedido que tenha `ETag` na resposta. A opção marcada desabilita o cache do navegador enquanto o DevTools está aberto e interfere na observação.

Em **Headers**, os blocos são **General** (URL, método e status), **Response Headers** (campos recebidos) e **Request Headers** (campos enviados). Procure `Cache-Control` e `ETag` na resposta. Recarregue normalmente a página e selecione o novo pedido: procure `If-None-Match` no pedido e confira o status em **General**.

O resultado depende das regras do site e da ação do navegador: pode aparecer `304`, um novo `200` ou uma indicação de uso de memória ou disco na coluna de tamanho. Um `200` servido do cache não prova que houve uma nova transferência pela rede. A aba **Response** pode mostrar o conteúdo guardado mesmo que a resposta de rede `304` não tenha corpo. [Chrome DevTools, Network](https://developer.chrome.com/docs/devtools/network/reference/)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Guardar uma ficha pessoal
> Uma API quer permitir que o navegador guarde a ficha do próprio usuário, impedir armazenamento em caches compartilhados e exigir conferência em cada reutilização. Que valor de `Cache-Control` atende a isso?
>
> > [!success]- Resposta
> > `Cache-Control: private, no-cache`. `private` restringe o armazenamento ao cache privado; `no-cache` exige revalidação antes de reutilizar. `no-store` impediria o armazenamento que o enunciado quer permitir.

> [!question] 2. O prazo venceu, o conteúdo mudou?
> Uma resposta recém-gerada tem `Cache-Control: max-age=60` e `ETag: "aviso-v1"`. Após 90 segundos, o cliente envia `If-None-Match: "aviso-v1"`. A etiqueta atual continua sendo `"aviso-v1"`. Qual status permite reaproveitar o corpo? O vencimento provava uma mudança?
>
> > [!success]- Resposta
> > `304 Not Modified`, sem corpo. Vencer o prazo exige uma nova decisão sobre a reutilização; não prova que houve alteração. A etiqueta coincidente permite confirmar a cópia.

> [!question] 3. A etiqueta mudou
> O cliente guardou o corpo com `ETag: "produto-v2"` e envia `If-None-Match: "produto-v2"` em um `GET`. A versão atual tem `ETag: "produto-v3"`. Considerando que o recurso existe e o acesso é permitido, o que o servidor deve devolver?
>
> > [!success]- Resposta
> > `200 OK`, com o corpo atual e a etiqueta `"produto-v3"`. A condição permite enviar o corpo porque a etiqueta guardada não coincide com a atual.

> [!question] 4. Logotipo antigo por muitos dias
> Um site publicou `/logo-v1.png` com `Cache-Control: public, max-age=31536000, immutable`. Depois trocou o conteúdo nesse mesmo endereço. Por que visitantes podem continuar vendo a imagem antiga? Como publicar a próxima versão respeitando essa estratégia?
>
> > [!success]- Resposta
> > Os caches receberam permissão para reutilizar a cópia por até 365 dias sem conferências desnecessárias dentro do prazo. Publique o novo conteúdo em outro endereço, como `/logo-v2.png`, e atualize a referência na página.

## De onde vêm as palavras

As origens de *cache*, *ETag*, *If-None-Match*, *revalidação*, *CDN* e dos cabeçalhos de data estão nas respectivas entradas do glossário.

> [!tip] Para guardar
> Primeiro pergunte se pode **guardar** e **reutilizar**: olhe `Cache-Control`. Se precisar **conferir**, envie o validador disponível. `304` permite usar o corpo guardado; `200` pode trazer um corpo novo. `no-cache` permite guardar com conferência; `no-store` manda não armazenar.

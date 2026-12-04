---
title: "5.1 Headers: o que são e para que servem"
tags:
  - protocolos-da-web
  - http
---

Na [[programacao/protocolos-da-web/modulo-4/05-5xx-e-a-escolha-do-status-certo|aula 4.5]], o status dizia como o pedido terminou, e o servidor podia acrescentar `Retry-After` para indicar quando tentar de novo. Esse aviso é um [[glossario/cabecalho|cabeçalho HTTP]], ou *header*. Agora vamos ver o que o cliente e o servidor dizem um ao outro nesses campos.

> [!abstract] Definição
> **Um cabeçalho HTTP é um campo com nome e valor que descreve algum aspecto da mensagem ou orienta seu tratamento.** Em `Content-Type: application/json`, `Content-Type` é o nome, e `application/json` é o valor que identifica o formato.

## Onde ler um cabeçalho

No HTTP/1.1, leia de cima para baixo. Primeiro vem a linha inicial, depois um cabeçalho por linha no formato `Nome: valor`. A primeira linha em branco fecha o bloco de cabeçalhos. Se a mensagem tiver [[glossario/corpo|corpo]], ele começa depois dela. Esse é o formato visto na [[programacao/protocolos-da-web/modulo-2/01-a-anatomia-de-uma-requisicao-http|aula 2.1]] e na [[programacao/protocolos-da-web/modulo-2/02-a-anatomia-de-uma-resposta-http|aula 2.2]].

O **nome** pode ser lido sem distinguir maiúsculas de minúsculas: `Content-Type` e `content-type` identificam o mesmo campo. Escrever com iniciais maiúsculas nas partes separadas por hífen é uma convenção comum nos exemplos de HTTP/1.1. Para interpretar o **valor**, siga a regra de cada campo. O nome pode mudar de caixa sem alterar o significado, mas mudar `sessao=az7` para `sessao=AZ7` pode trocar o identificador de sessão.

> [!info]- Por que às vezes tudo aparece em minúsculas?
> As versões HTTP/2 e HTTP/3 enviam os nomes dos campos em minúsculas e usam uma estrutura diferente das linhas de texto do HTTP/1.1. O DevTools pode apresentar os campos como uma lista em qualquer versão. Ver a [[programacao/protocolos-da-web/modulo-2/04-as-versoes-do-http-1-1-2-e-3|aula 2.4]]. [RFC 9113, campos HTTP](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.2) · [RFC 9114, campos HTTP](https://www.rfc-editor.org/rfc/rfc9114.html#section-4.2)

> [!example] A etiqueta na caixa
> Na caixa da aula 2.1, uma etiqueta diz o que vai dentro e outra indica o peso. Na mensagem, o corpo carrega os dados, e os cabeçalhos trazem [[glossario/metadados|metadados]] sobre eles. A analogia vai até as etiquetas. No HTTP, um campo também pode orientar uma ação, como pedir que o navegador guarde um cookie.

## O que cada lado envia

- O [[glossario/cliente|cliente]] envia cabeçalhos na [[glossario/requisicao|requisição]] para indicar, por exemplo, o site de destino, os formatos que consegue receber e as credenciais que apresenta.
- O [[glossario/servidor|servidor]] envia cabeçalhos na [[glossario/resposta|resposta]] para indicar, por exemplo, o formato devolvido, se a resposta pode ser guardada e se há um cookie para o navegador registrar.

Imagine uma loja que oferece a ficha de um produto como página [[glossario/html|HTML]] ou como dados em [[glossario/json|JSON]]. Um aplicativo pede JSON com `Accept: application/json`. A loja escolhe essa versão e avisa o que realmente devolveu com `Content-Type: application/json`. Usar as preferências do cliente para escolher entre versões disponíveis é [[glossario/negociacao-de-conteudo|negociação de conteúdo]], assunto da aula 5.2.

## Um pedido para ler a ficha de um produto

O aplicativo envia esta requisição HTTP/1.1 para `https://loja.example/produtos/42`. O endereço é ilustrativo, e o pedido termina na linha em branco porque aqui o `GET` vai sem corpo.

```http
GET /produtos/42 HTTP/1.1
Host: loja.example
User-Agent: CatalogoDemo/1.0
Accept: application/json
Accept-Language: pt-BR, pt;q=0.9
Connection: keep-alive
Cookie: sessao=az7

```

| Campo | Como ler e quando usar |
| --- | --- |
| [[glossario/host\|Host]] | `loja.example` identifica o site de destino. O campo é obrigatório no HTTP/1.1: um servidor pode atender vários sites no mesmo endereço de rede e precisa saber a qual deles o pedido se refere. Se a URL for `https://loja.example:8443/produtos/42`, o valor será `loja.example:8443`, com a [[glossario/porta\|porta]]. |
| [[glossario/user-agent\|User-Agent]] | O aplicativo se apresenta como `CatalogoDemo`, versão `1.0`. Navegadores, aplicativos e ferramentas como o curl podem declarar seus nomes e versões. Use essa informação para investigar diferenças entre clientes. O valor vem do próprio cliente. |
| [[glossario/accept\|Accept]] | `application/json` indica que o cliente aceita uma resposta em JSON. Use o campo para anunciar os formatos que seu programa consegue ler. |
| [[glossario/accept-language\|Accept-Language]] | `pt-BR` é português do Brasil e `pt` é português. Use quando o servidor oferece o conteúdo em mais de um idioma. |
| [[glossario/connection\|Connection]] | Neste HTTP/1.1, `keep-alive` pede para manter a conexão disponível para outros pedidos. A [[glossario/conexao-persistente\|conexão persistente]] já é o padrão dessa versão. `Connection: close` é a opção para sinalizar que a conexão deve fechar ao fim da troca. |
| [[glossario/cookie\|Cookie]] | `sessao=az7` é um valor que o cliente já guardou de uma resposta anterior. O servidor pode usá-lo para procurar a [[glossario/sessao\|sessão]] correspondente e recuperar, por exemplo, o carrinho. |

### Como ler a prioridade de idioma

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `pt-BR` | Idioma com região | Pede português do Brasil. Sem `q` explícito, seu peso é 1. |
| `,` | Separador | Passa para a próxima opção da lista. |
| `pt` | Idioma sem região | Indica português sem especificar a variante. |
| `;q=0.9` | Peso da opção `pt` | Dá a ela peso 0,9. Como 1 é maior que 0,9, o cliente prefere `pt-BR`. O ponto é a marca decimal escrita no cabeçalho. |

Se a loja tiver a ficha em português do Brasil, essa é a primeira opção do aplicativo. Se tiver apenas uma versão genérica em português, ela também serve. O servidor considera a preferência junto com as versões que realmente tem. [RFC 9110, pesos e preferências de idioma](https://www.rfc-editor.org/rfc/rfc9110.html#section-12.4.2) · [RFC 5646, etiquetas de idioma](https://www.rfc-editor.org/rfc/rfc5646.html)

### Cookie e Authorization são cabeçalhos diferentes

No pedido `GET /produtos/42` acima, o aplicativo envia `Cookie: sessao=az7` para a loja reconhecer a sessão. O exemplo com [[glossario/authorization|Authorization]] é **outro pedido**, para uma [[glossario/api|API]] que exige um [[glossario/token|token]] para consultar a conta.

| Cabeçalho enviado | O que o servidor faz neste exemplo |
| --- | --- |
| `Cookie: sessao=az7` | Lê o valor `az7` do cookie `sessao` e procura a sessão correspondente. |
| `Authorization: Bearer demo-42` | Lê o token fictício `demo-42` apresentado como [[glossario/bearer\|Bearer]] e verifica se ele dá acesso à conta. |

Para saber qual cabeçalho enviar para acessar uma conta, siga o que o servidor espera para aquele pedido. Se ele exige o cookie de sessão, envie `Cookie: sessao=az7`. Se a API exige um token Bearer, envie `Authorization: Bearer demo-42`. Colocar `demo-42` dentro de um cookie muda o campo em que o servidor recebe o valor. A API do exemplo procura o token em `Authorization`.

Os dois cabeçalhos podem aparecer juntos. Por exemplo, `Authorization: Bearer demo-42` apresenta uma credencial para acessar a conta, e `Cookie: idioma=pt-BR` devolve a preferência de idioma que o site pediu para guardar. O mesmo cabeçalho `Cookie` também pode levar um identificador de sessão, como `sessao=az7`. Para orientar o cache sobre quando guardar e reaproveitar uma resposta HTTP, o servidor usa [[glossario/cache-control|Cache-Control]].

> [!info]- E se os dois identificarem uma conta?
> Imagine que o cookie de sessão identifica a Ana, e o token em `Authorization` identifica o Bruno. Para um pedido que aceita os dois tipos de credencial, a aplicação precisa definir o que fazer, como rejeitar a requisição quando as identidades divergem. O HTTP permite enviar os dois campos e deixa essa decisão para a aplicação. Se a aplicação só usa um dos campos para identificar a conta, ela segue essa regra mesmo quando o outro está presente.

A aula 5.4 detalha Bearer e Basic, duas formas de apresentar credenciais em `Authorization`.

## A resposta da loja

```http
HTTP/1.1 200 OK
Date: Fri, 10 Jul 2026 14:32:01 GMT
Server: LojaDemo
Content-Type: application/json
Content-Length: 24
Cache-Control: no-store
Set-Cookie: sessao=az8; HttpOnly; Secure; Path=/

{"id":42,"nome":"Café"}
```

| Campo | Como ler e quando usar |
| --- | --- |
| [[glossario/date-http\|Date]] | Informa quando a resposta foi gerada. `Fri, 10 Jul 2026 14:32:01 GMT` é sexta-feira, 10 de julho de 2026, às 14h32min01s no horário de referência [[glossario/gmt\|GMT]] usado pelo HTTP. |
| [[glossario/server-http\|Server]] | `LojaDemo` é o nome que o software do servidor declara. O campo é opcional. O servidor pode omitir o nome ou a versão para reduzir os detalhes que divulga sobre a instalação. |
| [[glossario/content-type\|Content-Type]] | `application/json` informa como interpretar o corpo recebido. O aplicativo pode ler o JSON para extrair o identificador e o nome do produto. |
| [[glossario/content-length\|Content-Length]] | `24` é o tamanho do corpo em bytes. A linha de status, os cabeçalhos e a linha em branco ficam fora da contagem. |
| [[glossario/cache-control\|Cache-Control]] | `no-store` manda os [[glossario/cache\|caches]] do navegador e de [[glossario/proxy\|proxies]] intermediários não armazenarem esta resposta para reutilizá-la. Use quando essa cópia deve ficar fora do cache HTTP. |
| [[glossario/set-cookie\|Set-Cookie]] | Pede ao navegador para guardar o [[glossario/cookie\|cookie]] `sessao=az8`, atualizando o valor que ele já tinha, e usa atributos para dizer quando o navegador pode reenviá-lo. |

### Bytes, formato e leitura do texto

Um byte mede os dados enviados. Em [[glossario/utf-8|UTF-8]], uma regra para transformar texto em bytes, cada letra de `Caf` ocupa um byte e o `é` ocupa dois. O resto do JSON acima usa um byte por caractere. São 23 caracteres e 24 bytes, com o corpo terminando no `}`.

Em um corpo de texto simples, você pode ver `Content-Type: text/plain; charset=utf-8`. `text/plain` identifica um texto simples, e [[glossario/charset|charset]] é o nome da opção que diz qual regra usar para transformar os bytes de volta em letras. Para `application/json`, a especificação do JSON já exige UTF-8 nas trocas fora de um sistema fechado e não define o parâmetro `charset` para esse formato. [RFC 9110, tipos de mídia e charset](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.3) · [RFC 8259, codificação do JSON](https://www.rfc-editor.org/rfc/rfc8259.html#section-8.1)

### Do Set-Cookie ao Cookie

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `sessao=az8` | Nome e valor do cookie | Guarda `az8` com o nome `sessao`. |
| `HttpOnly` | Atributo do cookie | Impede que o JavaScript da página leia o cookie por meio de `document.cookie`. O navegador continua podendo enviá-lo em requisições. |
| `Secure` | Atributo do cookie | Restringe o envio a conexões seguras, como o HTTPS usado pela loja. |
| `Path=/` | Atributo de caminho | Faz o cookie valer para os caminhos do site, como `/produtos/42` e `/carrinho`. |

Numa requisição posterior compatível, o navegador monta `Cookie: sessao=az8`. Os atributos orientam o navegador na hora de guardar e enviar; o servidor recebe o par `sessao=az8`. A [[programacao/protocolos-da-web/modulo-2/03-http-nao-tem-memoria-stateless|aula 2.3]] mostra como isso ajuda a reconhecer uma sessão. [RFC 6265, cookies](https://www.rfc-editor.org/rfc/rfc6265.html#section-4)

### Quando entram ETag e Location

- Se outra resposta puder ser guardada, o servidor pode enviar [[glossario/etag|ETag]], como `ETag: "v2"`. O cliente guarda a etiqueta com a cópia e pode depois enviar `If-None-Match: "v2"` numa [[glossario/requisicao-condicional|requisição condicional]]. Se a versão continuar a mesma, o servidor pode responder `304 Not Modified`, e o cliente reaproveita o corpo guardado. A [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|aula 4.3]] mostra essa troca.
- [[glossario/location|Location]] dá um endereço cujo papel depende do status. Com `302 Found` e `Location: /catalogo`, o endereço é o destino do [[glossario/redirecionamento-http|redirecionamento]]. Com `201 Created` e `Location: /produtos/42`, ele indica onde está o produto criado, como na [[programacao/protocolos-da-web/modulo-4/02-2xx-a-requisicao-deu-certo|aula 4.2]].

## Content-Type pode aparecer nos dois lados

Se o aplicativo enviar uma nota como JSON, o pedido pode levar `Content-Type: application/json` e o corpo `{"nota":"chá"}`. Se a loja responder em texto simples, sua resposta pode levar `Content-Type: text/plain; charset=utf-8` e o corpo `Nota salva`. Em ambos os lados, o campo descreve o corpo da **mensagem em que aparece**. Já o `Accept` do aplicativo diz como ele aceita **receber a resposta**. Se ele precisar enviar JSON e preferir receber texto, pode usar os dois campos no mesmo pedido.

## Veja no curl e no DevTools

```powershell
curl.exe --http1.1 -v -H "Accept: text/html" https://example.com/
```

| Pedaço | O que faz |
| --- | --- |
| `curl.exe` | Executa o curl no PowerShell. |
| `--http1.1` | Seleciona o HTTP/1.1 para visualizar as linhas no formato estudado. |
| `-v` | Mostra os detalhes da troca, incluindo as linhas que o curl envia e recebe. |
| `-H "Accept: text/html"` | Configura o cabeçalho do pedido para anunciar que o cliente aceita HTML. As aspas agrupam o nome e o valor num único argumento. |
| `https://example.com/` | É o endereço público usado para experimentar. A loja dos exemplos anteriores é ilustrativa. |

Na saída, procure primeiro as linhas com `>`, da requisição. Você verá `GET / HTTP/1.1` e, entre os cabeçalhos, `Accept: text/html`. Depois, as linhas com `<` mostram o status e os cabeçalhos da resposta, entre eles `Content-Type`. O corpo HTML sai sem o prefixo `< ` que o curl usa para marcar cabeçalhos recebidos. [Manual do curl](https://curl.se/docs/manpage.html#-v)

No Chrome, abra **DevTools → Network**, acesse `https://example.com/` e selecione a linha do documento. Dentro de **Headers**, a interface mostra **General** primeiro, com URL, método e status, depois **Response Headers**, com os campos enviados pelo servidor, e **Request Headers**, com os campos enviados pelo navegador. A aba **Response** mostra o corpo. A ordem da interface é uma forma de organizar a leitura. Na troca, o pedido sai primeiro. [Documentação do Chrome DevTools](https://developer.chrome.com/docs/devtools/network/reference/#headers)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Enviar e receber em formatos diferentes
> Um aplicativo vai enviar um formulário em JSON e consegue ler apenas texto simples na resposta. Quais dois cabeçalhos ele põe na requisição? Qual valor descreve o corpo enviado?
>
> > [!success]- Resposta
> > Envia `Content-Type: application/json`, que descreve o corpo do pedido, e `Accept: text/plain`, que anuncia o formato que o aplicativo aceita receber.

> [!question] 2. Onde o corpo começa?
> O cliente recebe esta resposta HTTP/1.1. Qual é o último cabeçalho e quantos bytes tem o corpo em UTF-8?
>
> ```http
> HTTP/1.1 200 OK
> Content-Type: text/plain; charset=utf-8
> Content-Length: 4
>
> chá
> ```
>
> Considere que o corpo termina na letra `á`.
>
> > [!success]- Resposta
> > O último cabeçalho é `Content-Length: 4`. O corpo começa depois da linha em branco. Tem 4 bytes: um para `c`, um para `h` e dois para `á`.

> [!question] 3. O que volta ao servidor?
> Um site envia `Set-Cookie: lista=livros; HttpOnly; Secure; Path=/`. Qual campo o navegador envia quando depois pede `/favoritos` do mesmo site por HTTPS, com o cookie ainda válido?
>
> > [!success]- Resposta
> > Envia `Cookie: lista=livros`. `HttpOnly`, `Secure` e `Path` são instruções que o navegador aplica ao cookie.

> [!tip] Para guardar
> Em HTTP/1.1, leia a linha inicial, depois os cabeçalhos até a linha em branco e então o corpo, se houver. `Content-Type` descreve o conteúdo que veio na própria mensagem. `Accept` indica o que o cliente aceita receber, e o par `Set-Cookie` e `Cookie` permite acompanhar o que o servidor pediu para guardar e o que o cliente enviou de volta.

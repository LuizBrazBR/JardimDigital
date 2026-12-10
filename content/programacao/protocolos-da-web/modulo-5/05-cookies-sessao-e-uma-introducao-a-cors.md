---
title: "5.5 Cookies, sessão e uma introdução a CORS"
tags:
  - protocolos-da-web
  - http
  - cookies
  - cors
---

Na [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|aula 5.4]], o cliente apresentou uma credencial pelo cabeçalho `Authorization`. Agora veremos como o navegador pode guardar e enviar um [[glossario/cookie|cookie]] para identificar uma [[glossario/sessao|sessão]]. Depois, vamos separar isso das regras de acesso entre origens no navegador.

> [!abstract] Definição
> **Cookie é um registro de nome e valor guardado pelo navegador; sessão é o conjunto de dados que a aplicação associa ao usuário; [[glossario/cors|CORS]] é o mecanismo que permite ao servidor autorizar o acesso de outras origens às suas respostas no navegador.**

## Como reconhecer Ana no próximo pedido?

Na [[programacao/protocolos-da-web/modulo-2/03-http-nao-tem-memoria-stateless|aula 2.3]], vimos que HTTP é [[glossario/stateless|stateless]]: cada pedido precisa trazer as informações necessárias para ser entendido. A aplicação pode guardar [[glossario/estado|estado]], como o login, e associá-lo a um identificador recebido no próximo pedido.

### Cookie e sessão: onde ficam os dados?

Neste modelo, o navegador guarda `sessao=f9a8b7c6d5`. O servidor guarda a associação:

| Identificador de sessão | Usuário | Dados associados |
| --- | --- | --- |
| `f9a8b7c6d5` | Ana | Login válido e carrinho com um mouse. |

O valor é um [[glossario/identificador|identificador]]: permite encontrar um registro. Na prática, deve ser imprevisível e tratado como [[glossario/credencial|credencial]]. O valor curto acima é apenas ilustrativo.

Use esse modelo quando a aplicação precisar reconhecer o login entre pedidos. A sessão pode ficar na memória do servidor, num [[glossario/banco-de-dados|banco de dados]] ou num [[glossario/cache|cache]] compartilhado. Aqui, cache significa armazenamento rápido dos dados da sessão, enquanto na aula 5.3 estudamos cópias de respostas HTTP.

> [!example] O comprovante do guarda-volumes
> Você entrega uma mochila e recebe um número. Ao voltar, apresenta esse número para localizar a mochila. O cookie faz o papel do comprovante; os dados da sessão ficam no servidor, como a mochila no guarda-volumes.
>
> A analogia termina aí: cookies são dados digitais, podem ser copiados e também podem guardar preferências sem representar uma sessão.

### Identificador de sessão e chave de sessão

A expressão “chave que aponta para a sessão” quer dizer **identificador usado para consultar os dados**. Já a [[glossario/chave-de-sessao|chave de sessão do TLS]], vista na aula 2.5, é um segredo usado para cifrar a conexão. São funções diferentes.

## Como o cookie nasce e volta

Vamos acompanhar mensagens simplificadas de uma conexão HTTPS. O servidor já verificou o login de Ana e responde:

```http
HTTP/1.1 200 OK
Set-Cookie: sessao=f9a8b7c6d5; HttpOnly; Secure; SameSite=Lax; Max-Age=3600; Path=/
Content-Length: 0

```

[[glossario/set-cookie|Set-Cookie]] é o cabeçalho de **resposta** que pede ao navegador para guardar o cookie. O corpo desta resposta está vazio, por isso `Content-Length: 0`.

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `Set-Cookie` | Nome do cabeçalho | Instrui o navegador a definir um cookie. |
| `sessao` | Nome do cookie | Nome escolhido pela aplicação. Poderia ser `login`. |
| `=` | Separador | Separa o nome do cookie de seu valor. |
| `f9a8b7c6d5` | Valor do cookie | Identifica a sessão neste exemplo. |
| `;` | Separador | Separa o par nome e valor dos atributos e os atributos entre si. |
| `HttpOnly; Secure; ...` | Atributos | Definem condições de acesso, validade e envio. |

`sessao` é o nome do cookie; `sessao=f9a8b7c6d5` é o par completo. Em `tema=escuro`, o nome é `tema`, o valor é `escuro` e o cookie guarda uma preferência.

Ao abrir o carrinho no mesmo servidor, o navegador envia:

```http
GET /carrinho HTTP/1.1
Host: loja.example
Cookie: sessao=f9a8b7c6d5

```

`Cookie` é o cabeçalho de **requisição** que devolve os pares guardados. Os atributos não voltam nele. O servidor consulta `f9a8b7c6d5`, encontra Ana e verifica sua permissão para acessar aquele carrinho. O navegador só anexa cookies quando as regras de envio e suas políticas permitem. [RFC 6265](https://www.rfc-editor.org/rfc/rfc6265.html)

### Atributos: as condições do cookie

Um [[glossario/atributo-de-cookie|atributo de cookie]] é uma instrução depois do par nome e valor. `Secure`, por exemplo, aparece sozinho; `Path=/` tem um valor. Use os atributos ao definir as condições apropriadas para cada cookie.

| Atributo | O que faz e quando usar |
| --- | --- |
| `HttpOnly` | Impede que JavaScript da página leia esse cookie pela interface de cookies. É adequado para identificadores de login que o código da página não precisa ler. O navegador continua podendo enviá-lo em pedidos feitos por JavaScript. |
| `Secure` | Restringe o envio a HTTPS, com tratamento especial para desenvolvimento em `localhost`. Use em cookies de login de produção. |
| `SameSite` | Controla o envio conforme o site de onde o pedido parte. Ajuda a reduzir pedidos indevidos vindos de outros sites. Veremos os valores abaixo. |
| `Max-Age=3600` | Define duração em segundos: 3600 segundos são 60 minutos. `Max-Age=0` pede a remoção imediata. |
| `Expires` | Define uma data e hora de expiração. Quando os dois estão presentes, `Max-Age` prevalece. |
| `Path=/` | Permite envio aos caminhos do servidor. `Path=/conta` restringe a `/conta` e seus descendentes, como `/conta/perfil`. |
| `Domain=loja.example` | Inclui esse domínio e seus subdomínios. Sem `Domain`, o cookie fica restrito ao nome de servidor que o definiu. Um servidor não pode definir um cookie para um domínio alheio. |

Aqui, `Expires` é um **atributo dentro de Set-Cookie**. Na aula 5.3, [[glossario/expires|Expires]] era um **cabeçalho separado**, sobre a validade de uma resposta em cache.

> [!info] A validade do cookie e a validade da sessão
> O navegador pode conservar o cookie por uma hora, mas o servidor pode encerrar a sessão antes. No logout, a aplicação deve invalidar a sessão e pedir a remoção do cookie com o mesmo nome, domínio e caminho. Sem `Max-Age` e `Expires`, ele é um cookie de sessão do navegador; a restauração de sessões do navegador pode preservá-lo depois de reabrir o programa. `Path` orienta o envio e não deve ser usado como barreira de segurança entre aplicações. [MDN, Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

## XSS e CSRF: dois riscos diferentes

### XSS: código indevido dentro da página

[[glossario/xss|XSS]] ocorre quando uma falha permite executar conteúdo malicioso no contexto de uma página. Imagine que uma loja exiba um comentário como código executável em vez de texto. Esse código passa a agir dentro da página visitada.

`HttpOnly` dificulta o roubo do valor do cookie por esse código. Porém, o código ainda pode fazer pedidos na página usando a sessão. Use `HttpOnly` como uma proteção adicional e trate corretamente conteúdo recebido de usuários. [MDN, XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)

### CSRF: pedido induzido por outro site

[[glossario/csrf|CSRF]] ocorre quando um atacante induz o navegador de alguém autenticado a enviar uma ação indesejada a outro site. Imagine um site malicioso que provoca um envio para a loja onde Ana está conectada. Se o navegador anexar o cookie e a loja aceitar a ação sem conferir sua procedência, a operação pode usar o login de Ana.

`SameSite` ajuda a limitar esse envio automático. A aplicação também pode exigir uma prova específica para ações, como um token contra CSRF: um valor que ela fornece à sua página e confere quando recebe a ação. Use proteções contra CSRF em operações que alteram dados e dependem de cookies de autenticação. [MDN, CSRF](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)

## Site e origem: por que precisamos dos dois nomes?

### Origem: esquema, nome do servidor e porta

[[glossario/origem-web|Origem]] é formada pelo [[glossario/esquema|esquema]] (`https`), pelo nome do servidor (`app.loja.example`) e pela [[glossario/porta|porta]] (`443`, a padrão de HTTPS). O caminho não entra nessa identidade.

Compare cada endereço com `https://app.loja.example/inicio`:

| Outro endereço | Mesma origem? | Motivo |
| --- | --- | --- |
| `https://app.loja.example/carrinho` | Sim | Só o caminho mudou. |
| `https://api.loja.example/produtos` | Não | O nome do servidor mudou. |
| `http://app.loja.example/inicio` | Não | O esquema mudou. |
| `https://app.loja.example:8443/inicio` | Não | A porta mudou. |

### Site: o agrupamento usado por SameSite

Para cookies, [[glossario/site-web|site]] considera o esquema e o domínio registrável, como `loja.example`, sem distinguir os subdomínios nem as portas. Domínio registrável é a parte que uma organização pode registrar: em `app.exemplo.com.br`, seria `exemplo.com.br`, incluindo o nome anterior a `com.br`.

Assim, `https://app.loja.example` e `https://api.loja.example` são **origens diferentes do mesmo site**. Ser da mesma empresa, por si só, não determina essas classificações. Use “origem” para entender CORS e “site” para entender `SameSite`. [MDN, Site](https://developer.mozilla.org/en-US/docs/Glossary/Site)

### Os valores de SameSite

| Valor | Comportamento básico |
| --- | --- |
| `Strict` | Envia o cookie apenas em contexto do mesmo site. Um link vindo de outro site pode abrir a página sem esse cookie no primeiro pedido. |
| `Lax` | Também permite certas navegações principais vindas de outro site com método seguro, como abrir um link por `GET`. Não libera genericamente os pedidos JavaScript de outros sites. |
| `None` | Permite envio em contexto entre sites, sujeito às demais regras e políticas do navegador. Exige `Secure`. |

Escolha conforme o fluxo necessário. Um recurso que precisa de cookies entre sites pode exigir `None; Secure`, mas o navegador ainda pode bloquear cookies de terceiros. `SameSite` não substitui a verificação de permissões pelo servidor. [MDN, Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value)

## Same-Origin Policy e CORS

### A política de mesma origem

A [[glossario/same-origin-policy|Same-Origin Policy]], ou política de mesma origem, limita como uma página interage com recursos de outra origem. Ela ajuda a impedir que o JavaScript de um site leia, por exemplo, dados da conta aberta em outro.

Há uma precisão importante em relação à aula original: **certos pedidos podem ser enviados e processados mesmo quando a página não tem permissão para ler a resposta**. Por isso, bloquear a leitura não basta para evitar CSRF. [MDN, Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)

### CORS: autorização para compartilhar a resposta

Use CORS quando uma página precisar acessar uma [[glossario/api|API]] de outra origem pelo navegador. A página em `https://app.loja.example` quer ler os produtos de `https://api.loja.example`:

```http
GET /produtos HTTP/1.1
Host: api.loja.example
Origin: https://app.loja.example

```

O navegador informa a origem da página em `Origin`. A API responde, neste exemplo sem corpo:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.loja.example
Vary: Origin

```

`Access-Control-Allow-Origin` informa qual origem pode acessar a resposta.

### Vary: quando a resposta depende do pedido

[[glossario/vary|Vary]] orienta caches a considerar certos cabeçalhos do pedido ao escolher uma resposta guardada. Use `Vary: Origin` quando a resposta varia conforme a origem recebida: uma resposta preparada para uma origem não deve ser reaproveitada indiscriminadamente para outra. [MDN, Vary](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Vary)

Se a permissão estiver ausente ou incorreta, o navegador não entrega a resposta ao JavaScript. Uma resposta `200` também pode sofrer esse bloqueio. CORS trata de acesso à resposta pelo navegador; a API continua responsável por autenticar o cliente e autorizar cada operação. [MDN, CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

> [!example] Ler uma informação no balcão
> Imagine que a API é um balcão e a página é alguém pedindo uma informação. O navegador verifica se aquele balcão autorizou entregar a informação à página.
>
> A analogia termina aí: dependendo do pedido, ele pode chegar ao servidor antes dessa verificação de leitura. As regras não equivalem a uma portaria que impede toda entrada.

## Preflight: consultar antes de enviar

[[glossario/preflight-cors|Preflight]] é a consulta prévia por [[glossario/options|OPTIONS]], apresentada na [[programacao/protocolos-da-web/modulo-3/04-delete-head-e-options-remover-e-consultar|aula 3.4]]. O navegador a faz em certos pedidos entre origens, por exemplo um `POST` com `Content-Type: application/json`. Não é só uma questão de método raro: esse formato de conteúdo também exige a consulta.

Antes desse `POST`, o navegador pode enviar:

```http
OPTIONS /pedidos HTTP/1.1
Host: api.loja.example
Origin: https://app.loja.example
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type

```

A API autoriza:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.loja.example
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Content-Type
Vary: Origin

```

| Cabeçalho | Como ler |
| --- | --- |
| `Access-Control-Request-Method: POST` | O navegador pergunta se pode enviar `POST`. |
| `Access-Control-Request-Headers: content-type` | O navegador pergunta se pode usar esse cabeçalho no pedido pretendido. |
| `Access-Control-Allow-Methods: POST` | A API permite esse método. |
| `Access-Control-Allow-Headers: Content-Type` | A API permite esse cabeçalho. |

Com a aprovação, o navegador envia o `POST`. **A resposta ao próprio POST também precisa dos cabeçalhos de CORS apropriados.** Se o preflight falhar, o navegador não envia esse pedido pretendido. Permissões anteriores podem ser guardadas, então nem toda repetição mostra um novo `OPTIONS`. [Fetch, CORS](https://fetch.spec.whatwg.org/#http-cors-protocol)

## E quando a API usa cookie de sessão?

Em um pedido JavaScript entre origens com cookies, há condições diferentes a cumprir:

1. O código da página precisa solicitar o uso de credenciais em pedidos entre origens, pela configuração da ferramenta de requisições utilizada.
2. O cookie precisa permitir o envio ao destino, conforme domínio, caminho, `Secure`, `SameSite` e políticas do navegador.
3. Para compartilhar a resposta com credenciais, a API precisa responder com a origem explícita e com `Access-Control-Allow-Credentials: true`.

```http
Access-Control-Allow-Origin: https://app.loja.example
Access-Control-Allow-Credentials: true
Vary: Origin
```

`true` significa que o servidor permite compartilhar a resposta num pedido com credenciais. Nesse caso, `Access-Control-Allow-Origin: *` não serve: o asterisco significa qualquer origem, e a regra exige uma origem explícita. O servidor deve conferir uma lista de origens permitidas antes de devolver essa autorização.

Se o cookie foi definido por `api.loja.example` sem `Domain`, ele pode acompanhar um pedido **para a API**; não precisa ser compartilhado com `app.loja.example`. Esses endereços já pertencem ao mesmo site, embora CORS seja necessário por terem origens diferentes. Um preflight comum não leva o cookie de sessão. [MDN, CORS e credenciais](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS#requests_with_credentials)

## Como observar no navegador

Use uma aplicação de teste em que você possa entrar na conta. Nos DevTools do Chrome ou Edge:

1. Abra `F12` → **Network** e faça login. Na lista, selecione a requisição de login.
2. Em **Headers**, leia **General** para URL, método e status; **Response Headers** para `Set-Cookie`; **Request Headers** para o que foi enviado. A ordem visual dos blocos pode variar: confira os títulos.
3. Abra o carrinho e selecione a nova requisição. Procure `Cookie` em **Request Headers**.
4. Em **Application** → **Storage** → **Cookies**, selecione o endereço. A tabela mostra nome, valor e atributos; avisos podem explicar cookies rejeitados.
5. Em um fluxo entre origens, procure `Origin` no pedido e `Access-Control-Allow-Origin` na resposta. Se houver preflight, selecione também a linha `OPTIONS` e compare os cabeçalhos descritos acima.

O navegador pode mostrar uma resposta na ferramenta mesmo quando o JavaScript está impedido de lê-la. `curl.exe` ajuda a inspecionar HTTP, mas não aplica a política de CORS como um navegador. [MDN, Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. O que volta no pedido?
> Um servidor HTTPS respondeu com:
>
> ```http
> Set-Cookie: sessao=abc; HttpOnly; Secure; Path=/conta
> ```
>
> Depois, o navegador faz um pedido compatível para `/conta/perfil`. Qual cabeçalho leva o cookie? Os atributos voltam junto? E um pedido para `/produtos` recebe esse cookie?
>
> > [!success]- Resposta
> > O cabeçalho é `Cookie: sessao=abc`. Os atributos ficam nas regras guardadas pelo navegador e não voltam nesse cabeçalho. `/produtos` não corresponde ao caminho `/conta`, então esse cookie não o acompanha.

> [!question] 2. Mesmo site ou mesma origem?
> Uma página em `https://app.loja.example` consulta `https://api.loja.example`. Compare o site e a origem. `SameSite=Lax` elimina a necessidade de CORS?
>
> > [!success]- Resposta
> > É o mesmo site, pois esquema e domínio registrável coincidem. São origens diferentes, pois os nomes de servidor mudam. `SameSite=Lax` trata do envio do cookie, enquanto CORS trata do acesso entre origens; a API ainda precisa permitir a leitura da resposta.

> [!question] 3. O pedido foi necessariamente impedido?
> Um JavaScript fez um `GET` entre origens, sem cabeçalhos que exigissem preflight. A API processou o pedido e respondeu `200`, mas omitiu `Access-Control-Allow-Origin`. O navegador pode bloquear a leitura mesmo assim? Isso garante proteção contra ações indevidas?
>
> > [!success]- Resposta
> > Sim. O pedido chegou à API, mas a resposta não fica disponível ao JavaScript da página. Esse bloqueio de leitura não garante proteção contra ações indevidas. A aplicação precisa conferir identidade, permissões e, quando pertinente, proteção contra CSRF. `GET` deve manter sua semântica de leitura.

> [!question] 4. Uma autorização incompleta
> Uma página faz um pedido entre origens com credenciais habilitadas. A API responde:
>
> ```http
> Access-Control-Allow-Origin: *
> Access-Control-Allow-Credentials: true
> ```
>
> Isso permite que a página leia a resposta? O que o servidor deve ajustar?
>
> > [!success]- Resposta
> > Não. Para compartilhar uma resposta a um pedido com credenciais, a API precisa indicar a origem explícita autorizada, por exemplo `https://app.loja.example`, e manter `Access-Control-Allow-Credentials: true`. Deve primeiro conferir se essa origem está permitida. As regras do cookie também precisam permitir seu envio.

## De onde vêm as palavras

As origens de cookie, sessão, CORS, preflight e das siglas de segurança estão nas entradas do glossário. Os nomes dos atributos também são explicados em [[glossario/atributo-de-cookie|atributo de cookie]].

> [!tip] Para guardar
> **Set-Cookie define; Cookie devolve.** A sessão pode ficar no servidor, identificada pelo valor do cookie. `HttpOnly`, `Secure` e `SameSite` cuidam de aspectos diferentes. CORS permite compartilhar respostas entre origens no navegador, e o servidor continua verificando quem pode fazer cada ação.

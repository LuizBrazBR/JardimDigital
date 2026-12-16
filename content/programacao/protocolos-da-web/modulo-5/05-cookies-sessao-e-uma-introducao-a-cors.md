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
| `SameSite` | Define em quais contextos o cookie pode acompanhar um pedido: dentro do mesmo site ou vindo de outro site. Veja os exemplos de `Strict`, `Lax` e `None` abaixo. |
| `Max-Age=3600` | Define duração em segundos: 3600 segundos são 60 minutos. `Max-Age=0` pede a remoção imediata. |
| `Expires` | Define uma data e hora de expiração. Quando os dois estão presentes, `Max-Age` prevalece. |
| `Path=/` | Permite envio aos caminhos do servidor. `Path=/conta` restringe a `/conta` e seus descendentes, como `/conta/perfil`. |
| `Domain=loja.example` | Permite enviar o cookie para `loja.example` e seus subdomínios, como `app.loja.example`. Sem `Domain`, só o nome de servidor que definiu o cookie pode recebê-lo. Veja a comparação abaixo. |

Aqui, `Expires` é um **atributo dentro de Set-Cookie**. Na aula 5.3, [[glossario/expires|Expires]] era um **cabeçalho separado**, sobre a validade de uma resposta em cache.

### Domain: para quais nomes de servidor o cookie pode ir?

Um [[glossario/dominio|domínio]] é um nome como `loja.example`. Um **subdomínio** é um nome dentro dele, como `app.loja.example` ou `api.loja.example`.

Imagine que a resposta de `https://app.loja.example/login` contém uma destas alternativas:

```http
Set-Cookie: sessao=abc; Secure; Path=/
```

```http
Set-Cookie: sessao=abc; Domain=loja.example; Secure; Path=/
```

A diferença é o alcance dos nomes de destino. Considere somente essa regra na tabela; as demais condições também precisam permitir o envio.

| Destino do pedido | Sem `Domain`, definido por `app.loja.example` | Com `Domain=loja.example` |
| --- | --- | --- |
| `https://app.loja.example/perfil` | Permitido. | Permitido. |
| `https://api.loja.example/perfil` | Não permitido. | Permitido. |
| `https://loja.example/perfil` | Não permitido. | Permitido. |
| `https://outra.example/perfil` | Não permitido. | Não permitido. |

**Sem `Domain`, o navegador guarda o nome exato do servidor que definiu o cookie.** Com `Domain=loja.example`, o alcance inclui esse domínio e todos os seus subdomínios. Use esse atributo quando houver necessidade de compartilhar o cookie entre esses nomes. Se só a API precisa recebê-lo, ela pode defini-lo sem `Domain`.

O servidor `app.loja.example` pode escolher `Domain=loja.example`, mas não `Domain=outra.example` nem `Domain=api.loja.example`. O navegador rejeita essa tentativa: o nome escolhido precisa ser o próprio nome do servidor ou um domínio acima dele que seja permitido para cookies. Sufixos públicos, como `com.br`, também não servem para compartilhar cookies entre todos os seus domínios. [MDN, Domain](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#domaindomain-value)

### Domain e Path olham o destino, não a página

**`Domain` e `Path` são comparados com o endereço para onde o pedido vai. A página que fez o pedido não entra nessa conta.**

Exemplo: o cookie foi definido por `api.loja.example`, sem `Domain` e com `Path=/`. A página aberta é `https://app.loja.example`, e o JavaScript dela faz:

```js
fetch("https://api.loja.example/pedidos", { credentials: "include" })
```

O navegador pergunta: "o **destino** `api.loja.example/pedidos` combina com esse cookie?" Combina: o host é o mesmo que o definiu, e o caminho está dentro de `/`. O cookie vai. Que a página esteja em `app.` não muda nada.

| Pedido | Destino | Cookie sem `Domain`, definido por `api.` |
| --- | --- | --- |
| `fetch` da página `app.` para a API | `api.loja.example` | **Vai.** |
| Navegador abrindo a página `app.loja.example` | `app.loja.example` | Não vai: outro host. |

Por isso, **se só a API usa o cookie, não use `Domain`**. Ele só é necessário quando `app.` também precisa receber o cookie.

O `Path` funciona do mesmo jeito: é comparado com o **caminho do destino**, e não com o caminho da página. Com `Path=/conta`:

| Caminho do destino | O cookie vai? |
| --- | --- |
| `/conta` | Sim. |
| `/conta/perfil` | Sim: está dentro de `/conta`. |
| `/contabil` | Não: o nome só começa igual, não é um caminho dentro de `/conta`. |
| `/produtos` | Não. |

Uma página em `/produtos` pode fazer um `fetch` para `/conta/perfil`, e o cookie vai, porque o destino está dentro de `/conta`.

> [!warning] Cuidado: sem Path, o padrão pode surpreender
> Se o `Set-Cookie` não tiver `Path`, o navegador usa como caminho a "pasta" da URL que o definiu. Um login em `/api/Auth/login` sem `Path` gera um cookie restrito a `/api/Auth`, e ele **não vai** para `/api/Cidade`. Para um cookie de login, declare `Path=/` explicitamente.

> [!example] O comprovante e as unidades da loja
> Retomando o guarda-volumes: imagine que o comprovante indique em quais unidades ele é aceito. Sem `Domain`, apenas a unidade que o emitiu; com `Domain=loja.example`, as unidades cujos nomes estão dentro desse domínio.
>
> A analogia termina aí: o navegador compara nomes. Estar na mesma empresa não permite compartilhar cookies entre domínios diferentes.

> [!info] A validade do cookie e a validade da sessão
> Há duas coisas com durações próprias: **o cookie guardado no navegador** e **a sessão de login reconhecida pelo servidor**. O navegador pode conservar o cookie por uma hora, mas o servidor pode encerrar o login antes.
>
> Sem `Max-Age` e `Expires`, não há uma data de vencimento definida pelo servidor para o cookie: ele é um **cookie de sessão do navegador**, que normalmente é descartado quando essa sessão termina. O navegador define quando ela termina e pode restaurar cookies ao recuperar as abas depois de reabrir o programa. Por isso, fechar a janela não garante a remoção.
>
> **Isso não significa que ele nunca morre.** Ele pode ser descartado ao terminar a sessão do navegador, apagado pelo usuário ou removido por uma resposta com `Max-Age=0`. E continuar guardado não garante continuar conectado: se o servidor encerrou a sessão de login, o identificador antigo já não dá acesso à conta.
>
> Exemplo: o navegador restaura `sessao=abc` no dia seguinte. O servidor recebe esse valor, verifica que o login expirou e exige entrar novamente. O cookie sobreviveu; o login venceu. Para limitar o tempo de acesso, o servidor precisa conferir a validade da sessão a cada pedido.
>
> No logout, a aplicação deve invalidar a sessão e pedir a remoção do cookie com o mesmo nome, domínio e caminho. `Path` orienta o envio e não deve ser usado como barreira de segurança entre aplicações. [MDN, Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

## XSS e CSRF: dois riscos diferentes

### XSS: código indevido dentro da página

[[glossario/xss|XSS]] ocorre quando uma falha permite executar código de um atacante na página que outra pessoa visita. **O navegador executa esse código com o acesso que o JavaScript daquela página tem**: ele pode, por exemplo, ler ou alterar o conteúdo exibido e fazer pedidos para a loja usando o login aberto. É isso que significa executar código “no contexto da página”.

#### Como um comentário pode virar código?

Uma loja tem um campo para comentar um produto. Alguém escreve `Entrega rápida!`, e a loja mostra essas palavras aos visitantes.

Agora considere este outro comentário, mostrado aqui apenas como texto:

`<img src="x" onerror="alert('Teste')">`

[[glossario/html|HTML]] é a linguagem que descreve os elementos de uma página, como imagens e parágrafos. O comentário acima tem a forma de uma instrução HTML. Leia cada pedaço:

| Pedaço | Significado |
| --- | --- |
| `<img ...>` | Descreve um elemento de imagem. Os sinais `<` e `>` delimitam essa marcação. |
| `src="x"` | Indica onde buscar a imagem. Neste exemplo, suponha que não exista uma imagem válida nesse endereço. |
| `onerror="..."` | Indica o JavaScript a executar se ocorrer um erro ao carregar a imagem. |
| `alert('Teste')` | Chama a função JavaScript `alert`, que abre uma caixa de mensagem com o texto `Teste`. As aspas delimitam o texto e os parênteses indicam o que entregar à função. |

O resultado depende de como o código da loja coloca o comentário na página:

| Tratamento dado ao comentário | O que o visitante vê e o que o navegador faz |
| --- | --- |
| Inserido como texto. | Vê os caracteres `<img src="x" onerror="alert('Teste')">` escritos. O navegador não cria uma imagem a partir deles. |
| Interpretado como HTML sem tratamento adequado. | O navegador cria uma imagem, tenta carregá-la e, se ela falhar e a execução for permitida, abre a caixa `Teste`. |

**A falha está em permitir que o conteúdo escrito pelo visitante seja interpretado como instruções da página.** A caixa de mensagem é uma demonstração inofensiva de execução. Num ataque real, o código poderia alterar informações exibidas ou tentar agir usando o acesso de quem está lendo o comentário. Se a loja guardar o comentário e exibi-lo depois, outros visitantes também podem ser atingidos. [MDN, XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)

Para comentários que só precisam de texto, a aplicação deve inserir o conteúdo como texto. Se ela permitir formatação em HTML, precisa tratar o conteúdo e permitir apenas as marcações e os atributos apropriados antes de exibi-lo. [MDN, prevenção de XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS#defenses_against_xss)

#### “Contexto da página” é a página que a pessoa abriu?

Sim. Neste exemplo, é a página do produto na loja. A seção de comentários faz parte dessa página; ela não limita o código a mexer apenas nos comentários.

1. Um atacante publica o comentário malicioso na loja.
2. Ana, outra cliente, abre a página do produto no navegador dela.
3. A loja inclui o comentário na página e, por uma falha, permite que ele seja interpretado como HTML com código executável.
4. No exemplo da imagem, o navegador tenta carregá-la. Se houver erro e a execução for permitida, executa o JavaScript de `onerror`. Ana não precisa clicar no comentário nem terminar de lê-lo.
5. Esse código roda no navegador de Ana, como parte da página da loja, com o acesso que o JavaScript dessa página tem. Pode, por exemplo, alterar o conteúdo exibido ou tentar fazer pedidos à loja usando o login de Ana.

**“Contexto da página” descreve onde o código roda e com qual acesso: dentro da página legítima, no navegador de quem a abriu.** O código não fica limitado à seção onde o comentário apareceu. Isso também não lhe dá acesso livre a todos os arquivos do computador ou a todas as outras abas.

> [!info] Então é um ataque interno?
> Você pode pensar que o código executa “por dentro da página”, mas chamar isso de **ataque interno** pode confundir com um ataque feito por funcionário ou alguém com acesso interno à empresa. Aqui, o atacante pode ser uma pessoa de fora que apenas usou o campo de comentários. A falha da loja permite que o código dela execute na página visitada por outra pessoa.
>
> O comentário é uma maneira de introduzir XSS. Outras falhas também podem permitir esse ataque, mesmo em páginas sem comentários. [MDN, XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)

#### Como pode usar o login sem ler o cookie?

`HttpOnly` impede que o JavaScript da página leia o valor daquele cookie. Porém, o navegador continua enviando o cookie nos pedidos à loja que atendem às regras de envio.

Por exemplo: Ana está conectada, e o código malicioso tenta enviar um pedido para alterar o endereço de entrega. O navegador pode anexar o cookie de login sem revelar seu valor ao código. Se o servidor aceitar a alteração com as informações enviadas e não exigir outra confirmação, a mudança pode acontecer usando o login de Ana.

**Ler o valor do cookie e fazer um pedido acompanhado dele são coisas diferentes.** `HttpOnly` protege a leitura do valor; a aplicação também precisa impedir XSS e conferir as condições para aceitar cada ação. [MDN, gerenciamento de sessões](https://developer.mozilla.org/en-US/docs/Web/Security/Authentication/Session_management)

### CSRF: pedido induzido por outro site

[[glossario/csrf|CSRF]] ocorre quando um atacante faz o navegador de alguém conectado tentar uma ação que essa pessoa não escolheu, em outro site onde seu login está válido.

#### É um ataque às outras abas?

**O ataque aproveita o envio automático de cookies nos pedidos ao destino.** Abas do mesmo perfil do navegador normalmente compartilham os cookies da loja. O atacante pode provocar um pedido para a loja sem ler a outra aba nem descobrir o valor do cookie. A aba da loja pode até estar fechada, desde que o cookie e o login continuem válidos.

Veja um exemplo com os dois sites:

1. Ana entra em `https://loja.example`. O navegador guarda `sessao=abc`, e o servidor associa esse identificador ao login dela.
2. Ana abre `https://premio.example`, um site controlado pelo atacante, no mesmo perfil do navegador.
3. Essa página tenta enviar um formulário por `POST` para `https://loja.example/conta/endereco`. O formulário pede a troca do endereço de entrega pelo endereço escolhido pelo atacante.
4. Se as regras do cookie e as políticas do navegador permitirem, o navegador envia `Cookie: sessao=abc` **à loja**, junto com o pedido. O cookie não é entregue ao site do prêmio.
5. Se a loja aceitar o pedido apenas por reconhecer o login, sem uma proteção contra CSRF, poderá alterar o endereço sem que Ana tenha escolhido essa ação.

O servidor recebe um pedido com um login válido, mas **ter um login válido não prova que Ana quis aquela alteração**. Esse é o problema que a aplicação precisa resolver. O exemplo depende de a rota aceitar aquele formulário e de o cookie poder acompanhar o pedido; não acontece em toda aplicação.

Com `SameSite=Lax` explícito ou `SameSite=Strict`, o cookie não acompanha esse `POST` vindo de outro site. Com `SameSite=None; Secure`, essa regra permite o envio, embora outras políticas possam bloqueá-lo. O atacante também não precisa conseguir ler a resposta: executar a alteração já seria suficiente para causar o problema. [MDN, CSRF](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)

#### Como a loja pode recusar a alteração indevida?

Há duas verificações diferentes: o navegador decide se pode enviar o cookie, e a loja decide se aceita a alteração recebida.

**`SameSite` restringe o envio do cookie conforme o contexto do pedido.** No exemplo do formulário por `POST` vindo do site do prêmio, `SameSite=Lax` explícito impede que o cookie de login acompanhe o pedido. Assim, a loja não reconhece o login de Ana por esse cookie.

Outra proteção é um **[[glossario/token|token]] contra CSRF**: um código imprevisível que a loja exige junto com a alteração. Neste exemplo, o servidor guarda esse código associado à sessão de Ana. Acompanhe o fluxo normal:

1. Ana abre o formulário de endereço na própria loja.
2. O servidor coloca no formulário um token, aqui representado por `r7k9`. Na prática, o valor precisa ser muito maior e imprevisível.
3. Ao confirmar, o formulário envia o novo endereço e o token. O navegador também envia o cookie de login, se as regras permitirem.
4. A loja usa o cookie para localizar a sessão e confere se o token recebido corresponde ao esperado. Se estiver ausente ou inválido, recusa a alteração.

| Informação recebida | Para que a loja usa |
| --- | --- |
| Cookie `sessao=abc` | Localizar o login de Ana. |
| Novo endereço | Saber qual alteração foi solicitada. |
| Token contra CSRF `r7k9` | Conferir o código exigido para aceitar a alteração. |

No ataque, o site do prêmio pode escolher um novo endereço e tentar enviar o pedido. **Mesmo que o navegador anexe o cookie, ele não acrescenta automaticamente o token que está no formulário da loja.** O site atacante normalmente não consegue ler esse formulário para descobrir o código, porque o navegador restringe a leitura de páginas de outra origem. Veremos essa regra na seção sobre política de mesma origem.

Assim, a loja recebe um pedido sem o token correto e rejeita a mudança. Esse código é enviado pelo formulário; Ana não precisa decorá-lo ou digitá-lo. Ele também não é o token de login da aula 5.4: aqui sua função é proteger a ação contra CSRF.

Use essa proteção em ações que alteram dados e usam cookies de login, como trocar endereço ou senha. Ela não substitui conferir as permissões do usuário nem proteger a página contra XSS. [MDN, CSRF](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)

## Site e origem: por que precisamos dos dois nomes?

O navegador precisa responder a duas perguntas diferentes: **“este pedido pode levar o cookie?”** e **“o JavaScript desta página pode ler esta resposta?”** Para aplicar essas regras, ele compara endereços de duas maneiras, chamadas **site** e **origem**.

Vamos usar sempre a mesma loja. Ela tem uma página em `app.loja.example` e uma API em `api.loja.example`. O pedaço `app` ou `api` distingue os subdomínios; ambos estão dentro de `loja.example`.

### Origem: esquema, host e porta

Primeiro, separe as partes de `https://app.loja.example:443/inicio`:

| Parte | Valor neste endereço | Como ler |
| --- | --- | --- |
| [[glossario/esquema\|Esquema]] | `https` | O endereço usa HTTPS. |
| [[glossario/host\|Host]] | `app.loja.example` | O nome completo do destino. |
| [[glossario/porta\|Porta]] | `443` | A porta do destino que receberá a conexão. |
| Caminho | `/inicio` | O recurso solicitado nesse destino. |

**[[glossario/origem-web|Origem]] é a combinação de esquema, host e porta. Dois endereços têm a mesma origem quando essas três partes são iguais.** O caminho pode mudar.

Quando a porta não aparece em uma URL HTTPS, vale a porta padrão, `443`. Assim, `https://app.loja.example/inicio` e `https://app.loja.example:443/inicio` têm a mesma origem.

Neste endereço, o host é um **nome de domínio completo**, `app.loja.example`. Ele é um subdomínio de `loja.example`. A expressão “nome do servidor” aparece como uma simplificação para esse nome de destino; ela não significa o nome de uma máquina física específica. Um mesmo nome pode encaminhar pedidos para várias máquinas. O host também pode ser um endereço IP, em vez de um nome de domínio.

Para comparar origens, use o host inteiro: `app.loja.example` e `api.loja.example` são diferentes. [MDN, origem](https://developer.mozilla.org/en-US/docs/Glossary/Origin)

Compare cada endereço com `https://app.loja.example/inicio`:

| Outro endereço | Mesma origem? | Motivo |
| --- | --- | --- |
| `https://app.loja.example/carrinho` | Sim | Só o caminho mudou. |
| `https://api.loja.example/produtos` | Não | O host mudou de `app.loja.example` para `api.loja.example`. |
| `http://app.loja.example/inicio` | Não | O esquema mudou. |
| `https://app.loja.example:8443/inicio` | Não | A porta mudou. |

### Site: o agrupamento usado por SameSite

Agora agrupe os endereços da loja de uma forma mais ampla. Para a classificação de cookies, estes endereços pertencem ao **mesmo site**:

| Endereço | Esquema | Domínio usado para agrupar |
| --- | --- | --- |
| `https://app.loja.example` | `https` | `loja.example` |
| `https://api.loja.example` | `https` | `loja.example` |
| `https://app.loja.example:8443` | `https` | `loja.example` |

**[[glossario/site-web|Site]], nessa regra, agrupa endereços pelo esquema e pelo domínio registrável.** Aqui, o domínio registrável é `loja.example`: os nomes `app` e `api` ficam dentro dele. As portas também não separam esse grupo.

“Registrável” se refere ao nome que pode ser registrado como domínio. Num endereço como `app.exemplo.com.br`, a parte registrável é `exemplo.com.br`; `app` é um subdomínio criado dentro dela. Só `com.br` é um sufixo compartilhado por muitos domínios. Portanto, não basta pegar sempre as duas últimas partes do nome: `exemplo.com.br` tem três partes.

Veja as duas comparações lado a lado. A referência continua sendo `https://app.loja.example/inicio`:

| Outro endereço | Mesma origem? | Mesmo site? |
| --- | --- | --- |
| `https://app.loja.example/carrinho` | Sim: só mudou o caminho. | Sim. |
| `https://api.loja.example/produtos` | Não: mudou o host completo. | Sim: continuam HTTPS e `loja.example`. |
| `https://app.loja.example:8443/inicio` | Não: mudou a porta. | Sim: o grupo desconsidera a porta. |
| `http://app.loja.example/inicio` | Não: mudou o esquema. | Não: site também distingue HTTP de HTTPS. |
| `https://outra.example/inicio` | Não: mudou o host. | Não: mudou o domínio registrável. |

**Por que precisamos das duas comparações?** Uma página em `https://app.loja.example` que consulta `https://api.loja.example` está falando com o mesmo site, mas com outra origem. `SameSite` pode permitir o cookie nesse contexto, desde que as demais regras também permitam. Para o JavaScript ler a resposta da API, entra CORS, porque a origem mudou. Ser da mesma empresa não determina nenhuma dessas classificações: o navegador compara as partes dos endereços. [MDN, Site](https://developer.mozilla.org/en-US/docs/Glossary/Site)

### Os valores de SameSite

**`SameSite` considera o contexto do pedido para decidir se o cookie pode acompanhá-lo.** O destino continua precisando corresponder ao alcance do cookie, explicado em `Domain`.

Imagine que Ana entrou em `https://loja.example` e recebeu:

```http
Set-Cookie: sessao=abc; Secure; HttpOnly; Path=/; SameSite=Lax
```

Agora Ana visita `https://noticias.example` e clica num link para `https://loja.example/carrinho`. O pedido **parte de outro site e vai para a loja**. O cookie da loja pode acompanhar essa chegada, dependendo de `SameSite`. Ele não é enviado ao site de notícias.

| Valor | Comportamento básico |
| --- | --- |
| `Strict` | Envia o cookie apenas em contexto do mesmo site. Um link vindo de outro site pode abrir a página sem esse cookie no primeiro pedido. |
| `Lax` | Também permite certas navegações principais vindas de outro site com método seguro, como abrir um link por `GET`. Não libera genericamente os pedidos JavaScript de outros sites. |
| `None` | Permite envio em contexto entre sites, sujeito às demais regras e políticas do navegador. Exige `Secure`. |

Escolha conforme o fluxo necessário. Um recurso que precisa de cookies entre sites pode exigir `None; Secure`, mas o navegador ainda pode bloquear cookies de terceiros. `SameSite` não substitui a verificação de permissões pelo servidor. [MDN, Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value)

Veja o que mudaria se o cookie de Ana tivesse cada um desses valores. A tabela considera pedidos diretos, com as demais condições de envio atendidas:

| Situação | `Strict` | `Lax` | `None; Secure` |
| --- | --- | --- | --- |
| Ana já está na loja e abre o carrinho por um link interno. | Permite. | Permite. | Permite. |
| Ana clica, no site de notícias, num link que abre o carrinho da loja por `GET` na página principal da aba. | Bloqueia nesse pedido de chegada. | Permite. | Permite. |
| Uma página de outro site envia um formulário por `POST` para a loja. | Bloqueia. | Bloqueia. | Permite pela regra de `SameSite`; outras políticas ainda podem bloquear. |

Na segunda linha, **a página da loja abre mesmo com `Strict`**; o que fica de fora é esse cookie no pedido de chegada. Se ele identifica o login, a loja pode mostrar a página como se Ana ainda não tivesse entrado.

Use `Lax` quando precisar reconhecer o login ao chegar por links externos comuns. Considere `Strict` quando o fluxo puder aceitar a ausência do cookie nessa chegada. Use `None; Secure` quando o recurso realmente depender do envio entre sites, como uma aplicação incorporada dentro da página de outro site. `None` significa que essa restrição de `SameSite` foi retirada; as demais regras continuam valendo. [MDN, cookies entre sites](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite)

> [!info] Como Domain e SameSite trabalham juntos?
> `Domain` pergunta: **“O nome do servidor de destino está no alcance deste cookie?”** `SameSite` pergunta: **“O contexto deste pedido permite levar o cookie até esse destino?”** As duas condições precisam permitir o envio.
>
> Por exemplo, `https://app.loja.example` e `https://api.loja.example` são do mesmo site. Mesmo assim, um cookie definido pelo app sem `Domain` não pode ir para a API, porque o nome de destino está fora do alcance dele. E `SameSite=None` não permite enviar um cookie da loja para `noticias.example`.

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

1. O código da página precisa solicitar o uso de credenciais em pedidos entre origens, pela configuração da ferramenta de requisições utilizada. No `fetch`, é `credentials: "include"`; no axios, `withCredentials: true`. **Por padrão, um pedido entre origens não leva cookie**, mesmo que o cookie permita o envio.
2. O cookie precisa permitir o envio ao destino, conforme domínio, caminho, `Secure`, `SameSite` e políticas do navegador.
3. Para compartilhar a resposta com credenciais, a API precisa responder com a origem explícita e com `Access-Control-Allow-Credentials: true`.

```http
Access-Control-Allow-Origin: https://app.loja.example
Access-Control-Allow-Credentials: true
Vary: Origin
```

`true` significa que o servidor permite compartilhar a resposta num pedido com credenciais. Nesse caso, `Access-Control-Allow-Origin: *` não serve: o asterisco significa qualquer origem, e a regra exige uma origem explícita. O servidor deve conferir uma lista de origens permitidas antes de devolver essa autorização.

Sem credenciais, `Access-Control-Allow-Origin: *` é válido e comum em APIs públicas. O que não se combina é `*` com cookies. Mesmo com `*`, o cabeçalho `Authorization` precisa ser listado em `Access-Control-Allow-Headers`: o `*` não o cobre.

**"Credenciais", no CORS, são só o que o navegador anexa sozinho**: cookies, autenticação HTTP e certificados de cliente. Um JWT que o seu JavaScript coloca no `Authorization` conta como um cabeçalho comum, então `*` funciona com ele. O erro de `*` com credenciais volta se você usar `credentials: "include"` ou se o JWT estiver num cookie.

Se o cookie foi definido por `api.loja.example` sem `Domain`, ele pode acompanhar um pedido **para a API**; não precisa ser compartilhado com `app.loja.example`. Esses endereços já pertencem ao mesmo site, embora CORS seja necessário por terem origens diferentes. Um preflight comum não leva o cookie de sessão. [MDN, CORS e credenciais](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS#requests_with_credentials)

## Cookie ou token no localStorage: o que muda?

Um cookie é anexado **pelo navegador**. Um token guardado no localStorage é lido **pelo seu JavaScript**, que o coloca no `Authorization` (aula 5.4). Essa diferença muda os riscos:

| | Cookie de sessão | Token no localStorage |
| --- | --- | --- |
| Quem anexa a credencial ao pedido | O navegador, automaticamente. | O seu JavaScript. |
| `SameSite` se aplica? | Sim. | Não: só vale para cookies. |
| CSRF é um risco? | Sim. O navegador anexa o cookie em pedidos vindos de outro site. | Não. Um site atacante não consegue fazer o navegador anexar o token. |
| XSS consegue ler o valor? | Não, com `HttpOnly`. | Sim: não existe um `HttpOnly` para localStorage. |
| CORS se aplica? | Sim. | Sim. O `Authorization` também dispara preflight. |

Um JWT guardado **em cookie** volta a ter o risco de CSRF: o formato do token e o lugar onde ele fica são decisões separadas.

### Por que XSS é mais poderoso que CSRF?

No CSRF, o atacante está **fora** da página e depende do cookie automático. `SameSite` e o token CSRF o barram. No XSS, o código roda **dentro** da página: ele tem o acesso do seu próprio JavaScript. Por isso pode ler o token CSRF no formulário, fazer pedidos de mesma origem e ler as respostas. **O XSS derruba as defesas contra CSRF.** Com o token no localStorage, ele também o rouba e o usa de fora, enquanto o token valer.

## Cola de decisão: o que usar e quando

Esta aula junta várias peças que se parecem. Para não confundir, **não decore os nomes: decore a pergunta que cada peça responde.** Toda vez que algo não funcionar, descubra primeiro qual pergunta está falhando.

### A regra principal

> [!tip] Decore isto
> **Pedido com cookie: precisa passar em três regras. Pedido sem cookie: só o CORS importa, e só se for entre origens.**

Cada peça tem uma única responsabilidade:

| Peça | Pergunta que responde | Vale para |
| --- | --- | --- |
| `SameSite` | O cookie vai, dado o **contexto** do pedido (mesmo site ou outro)? | Só cookies |
| `Domain` e `Path` | O cookie vai para **este destino**? | Só cookies |
| CORS | O JavaScript pode **ler a resposta** de outra origem? | Todo pedido entre origens |

| Tipo de pedido | `SameSite` | `Domain` e `Path` | CORS |
| --- | --- | --- | --- |
| Cookie, mesma origem | Passa (mesmo site) | Sim | Não precisa |
| Cookie, origem diferente | Sim | Sim | Sim, com credenciais (`credentials: "include"`) |
| Token no `Authorization`, origem diferente | Ignora | Ignora | Sim (e o preflight) |
| Qualquer pedido, mesma origem, sem cookie | Ignora | Ignora | Não precisa |

**Em dúvida, pergunte primeiro: "tem cookie no pedido?"** Se não tem, esqueça `SameSite`, `Domain` e `Path`.

### As quatro perguntas

| Pergunta | Quem responde | Peça que controla |
| --- | --- | --- |
| 1. O cookie **vai** para esse destino? | Navegador | `Domain`, `Path`, `Secure`, `SameSite` |
| 2. O JavaScript pode **ler** a resposta? | Navegador | CORS (`Access-Control-Allow-Origin`) |
| 3. O JavaScript pode **ler o valor** do cookie? | Navegador | `HttpOnly` |
| 4. O servidor **aceita** essa ação? | Servidor | Sessão, permissões, token contra CSRF |

Um pedido pode passar numa pergunta e falhar em outra. Por isso são peças separadas.

### "Se eu quero X, uso Y"

| Se eu quero... | Uso... | Porque... |
| --- | --- | --- |
| Que JavaScript da página não consiga roubar o cookie de login | `HttpOnly` | Responde à pergunta 3. |
| Que o cookie nunca viaje em HTTP puro | `Secure` | Só envia por HTTPS. |
| Que o cookie dure um tempo definido | `Max-Age` (ou `Expires`) | Sem eles, é cookie de sessão do navegador. |
| Que o cookie vá só para a parte `/conta` do servidor | `Path=/conta` | Mas não é barreira de segurança. |
| Que o cookie **não** acompanhe formulários e pedidos vindos de outros sites | `SameSite=Lax` | Reduz CSRF. É o padrão para login. |
| Que o cookie nem acompanhe quem chega por link externo | `SameSite=Strict` | Mais restrito; o login "some" na chegada. |
| Que o cookie funcione dentro de outro site (página incorporada, front em domínio diferente da API) | `SameSite=None; Secure` | É a única forma de liberar o envio entre sites. |
| Que **vários subdomínios** (`app.` e `api.`) recebam o mesmo cookie | `Domain=loja.example` | Sem `Domain`, só o host que definiu recebe. |
| Que o cookie vá só para um host | **Não use** `Domain` | É o mais seguro e o padrão. |
| Que a página em `app.` **leia** respostas da API em `api.` | CORS: `Access-Control-Allow-Origin: https://app.loja.example` | Origens diferentes, mesmo sendo do mesmo site. |
| Que essa leitura **inclua cookie** | CORS com `Access-Control-Allow-Credentials: true`, origem explícita (`*` não vale com cookies), mais `credentials: "include"` no código | Pergunta 1 e 2 juntas. |
| Que a API aceite `POST` com JSON de outra origem | Responder o preflight (`Allow-Methods` e `Allow-Headers`) | O navegador consulta antes de enviar. |
| Evitar que um site de fora force uma ação com o login do usuário | `SameSite` e token contra CSRF | CORS **não** resolve isso. |
| Evitar que comentários virem código | Inserir como texto ou sanitizar o HTML | `HttpOnly` não impede XSS, só a leitura do cookie. |

### Qual erro, qual peça?

| Sintoma | Provável causa | Onde mexer |
| --- | --- | --- |
| Erro de CORS no console, mas a Network mostra `200` | A API não mandou `Access-Control-Allow-Origin` para essa origem | Servidor: CORS |
| Erro de CORS dizendo que `*` não vale com credenciais | Usou `*` junto de cookies | Servidor: origem explícita + `Allow-Credentials` |
| Falha no `OPTIONS` antes do `POST` | Preflight sem `Allow-Methods` ou `Allow-Headers` | Servidor: responder o preflight |
| A resposta chega, mas o cookie não foi no pedido | `SameSite`, `Domain`, `Path`, `Secure`, ou faltou `credentials: "include"` | Cookie e código da página |
| O cookie aparece em **Application**, mas o servidor não reconhece o login | A sessão expirou ou foi invalidada no servidor | Servidor: sessão |
| Link externo abre a loja "deslogada" | `SameSite=Strict` | Trocar por `Lax` |
| O JavaScript não consegue ler `document.cookie` | `HttpOnly` funcionando como deveria | Nada a corrigir |

### Receitas prontas

**Login simples: a página e o servidor estão no mesmo host.**

```http
Set-Cookie: sessao=...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

Sem `Domain`. Sem CORS, pois a origem é a mesma.

**Front em `app.loja.example`, API em `api.loja.example`.** Mesmo site, origens diferentes.

- A API define o cookie **sem** `Domain`, com `SameSite=Lax`. Ele volta para a API.
- A API libera CORS com origem explícita, `Allow-Credentials: true` e `Vary: Origin`.
- O código da página pede `credentials: "include"`.
- `SameSite=None` não é necessário, porque é o mesmo site.

**Front em `outro.example`, API em `api.loja.example`.** Sites diferentes.

- O cookie precisa de `SameSite=None; Secure`.
- Navegadores podem bloquear cookies de terceiros mesmo assim; considere uma alternativa, como o token da aula 5.4.
- CORS igual ao da receita anterior.

### Em uma frase cada

- **`Domain`**: *quais nomes de servidor* recebem o cookie.
- **`SameSite`**: *de qual contexto* o pedido pode vir para levar o cookie.
- **`HttpOnly`**: o *JavaScript* não lê o cookie.
- **`Secure`**: só vai por *HTTPS*.
- **CORS**: o JavaScript pode *ler a resposta* de outra origem.
- **Token CSRF**: o servidor confirma que *o usuário quis* a ação.

### Cabeçalhos de CORS: quem manda cada um

A regra para não se perder: **o navegador pergunta pelo pedido, e a API autoriza pela resposta.** Os cabeçalhos do pedido começam com `Origin` ou `Access-Control-Request-...` (o navegador os escreve sozinho). Os da resposta começam com `Access-Control-Allow-...` (a API os escreve).

| Quem envia | Cabeçalho | O que significa |
| --- | --- | --- |
| Navegador (pedido) | `Origin` | De qual origem veio a página que faz o pedido. |
| Navegador (preflight) | `Access-Control-Request-Method` | "Posso enviar este método (`POST`, `PUT`...)?" |
| Navegador (preflight) | `Access-Control-Request-Headers` | "Posso usar estes cabeçalhos (`content-type`, `authorization`...)?" |
| API (resposta) | `Access-Control-Allow-Origin` | Qual origem pode ler a resposta (uma origem ou `*`). |
| API (resposta ao preflight) | `Access-Control-Allow-Methods` | Quais métodos são permitidos. |
| API (resposta ao preflight) | `Access-Control-Allow-Headers` | Quais cabeçalhos do pedido são permitidos. |
| API (resposta) | `Access-Control-Allow-Credentials: true` | Pode compartilhar a resposta de um pedido com cookies. Exige origem explícita. |
| API (resposta) | `Vary: Origin` | A resposta muda conforme a origem; caches devem considerar isso. |
| API (resposta ao preflight) | `Access-Control-Max-Age` | Por quantos segundos o navegador pode guardar essa autorização, sem repetir o `OPTIONS`. |

`credentials: "include"` **não é um cabeçalho**: é uma opção do `fetch` no código da página, que faz o navegador anexar os cookies.

Veja o par de perguntas e respostas de um preflight:

```
Navegador → API:  Access-Control-Request-Method: POST
                  Access-Control-Request-Headers: content-type
API → Navegador:  Access-Control-Allow-Methods: POST
                  Access-Control-Allow-Headers: Content-Type
```

Cada `Request` do navegador tem uma `Allow` correspondente na API. Se faltar a `Allow`, o navegador não envia o pedido principal.

> [!warning] A confusão mais comum
> **`SameSite` e CORS não se substituem.** `SameSite` decide se o cookie **viaja**; CORS decide se o JavaScript **lê** a resposta. Num front em `app.` chamando `api.`, o cookie pode viajar (mesmo site) e, ainda assim, a leitura falhar (origem diferente).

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

---
title: "5.4 Authorization: Bearer e Basic"
tags:
  - protocolos-da-web
  - http
  - autenticacao
---

Na [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|aula 5.3]], vimos cabeçalhos que permitem guardar respostas e conferir cópias. Agora vamos ler o [[glossario/cabecalho|cabeçalho]] que o cliente envia para apresentar uma prova de acesso a um recurso protegido.

> [!abstract] Definição
> **[[glossario/authorization|Authorization]] é um cabeçalho de requisição usado para apresentar uma [[glossario/credencial|credencial]] ao servidor. Em [[glossario/basic|Basic]], ela contém usuário e senha codificados em [[glossario/base64|Base64]]; em [[glossario/bearer|Bearer]], ela contém um [[glossario/token|token de acesso]].**

## Por que apresentar a credencial em cada pedido?

Como vimos na [[programacao/protocolos-da-web/modulo-2/03-http-nao-tem-memoria-stateless|aula 2.3]], HTTP é [[glossario/stateless|stateless]]: o protocolo não associa automaticamente um pedido ao login de um pedido anterior. A aplicação pode guardar informações, mas precisa de uma forma de relacioná-las ao cliente que está fazendo o novo pedido.

Imagine uma API em que Ana já entrou na conta e agora consulta `/pedidos`. Nesse acesso protegido, ela apresenta uma credencial; ao consultar `/perfil`, apresenta novamente. Manter a conexão aberta não substitui essa verificação. Nesta aula usamos `Authorization`; na próxima veremos outra forma comum, com cookies e sessão.

### Autenticação e autorização

[[glossario/autenticacao|Autenticação]] é **verificar a identidade apresentada**. [[glossario/autorizacao|Autorização]] é **verificar a permissão para a ação pedida**. Num sistema de contas, uma senha válida pode identificar Ana; a aplicação ainda precisa decidir se Ana pode ler um relatório administrativo.

O nome do cabeçalho é `Authorization`, mas ele participa da autenticação HTTP. Enviá-lo não garante que a aplicação aceitará o pedido. [MDN, Authorization](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Authorization)

## Como ler o cabeçalho

```http
Authorization: Bearer token-exemplo
```

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `Authorization` | Nome do cabeçalho | Indica que o cliente está apresentando uma credencial. |
| `:` | Separador | Separa o nome do cabeçalho de seu valor. |
| `Bearer` | Esquema de autenticação | Informa como o servidor deve interpretar a credencial. |
| Espaço depois de `Bearer` | Separador | Separa o esquema do token. |
| `token-exemplo` | Token de acesso | Representa a credencial que será verificada. |

O valor completo é `Bearer token-exemplo`. O esquema é só `Bearer`: **o nome da parte não é o conteúdo inteiro**. Em `Authorization: Basic YWRtaW46c2VuaGExMjM=`, o esquema passa a ser `Basic`.

### Esquema: uma palavra em dois contextos

Aqui, [[glossario/esquema|esquema]] significa o método combinado para apresentar e interpretar credenciais. É diferente do esquema de uma URL: em `https://api.example/pedidos`, o esquema da URL é `https`; no cabeçalho acima, o esquema de autenticação é `Bearer`. Identifique primeiro se está lendo um endereço ou um cabeçalho.

## Quando falta uma credencial: 401 e WWW-Authenticate

Um cliente pede um relatório protegido sem se identificar:

```http
GET /admin/relatorio HTTP/1.1
Host: painel.example

```

O servidor responde:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Painel administrativo"
Content-Length: 0

```

`401 Unauthorized` indica falta de uma credencial válida para aquele recurso. [[glossario/www-authenticate|WWW-Authenticate]] é o cabeçalho de **resposta** que informa como o cliente pode se autenticar. Aqui o servidor solicita `Basic`; o corpo está vazio, por isso `Content-Length: 0`.

Apesar de a aula original dizer que o servidor “pode incluir” esse campo, **uma resposta `401` deve conter `WWW-Authenticate` com pelo menos um desafio de autenticação**, isto é, uma indicação de como apresentar credenciais para aquele recurso. [RFC 9110, 401](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.2)

### O que significa realm?

[[glossario/realm|Realm]] é o nome de uma área de proteção. Em `realm="Painel administrativo"`, o servidor dá um nome ao conjunto de recursos ao qual aquela autenticação se aplica. As aspas delimitam o texto do nome. Ele não é a senha nem uma URL.

Use esse parâmetro ao configurar o desafio de Basic: ele é obrigatório nesse desafio. Um navegador pode usar o nome para informar ao usuário qual área está pedindo credenciais. [MDN, WWW-Authenticate](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/WWW-Authenticate)

## Basic: usuário e senha no cabeçalho

Para o usuário fictício `admin` e a senha fictícia `senha123`, o cliente junta os dois com dois-pontos e codifica o resultado em [[glossario/base64|Base64]].

| Etapa | Valor |
| --- | --- |
| Usuário | `admin` |
| Senha | `senha123` |
| Texto reunido, sem quebra de linha | `admin:senha123` |
| Texto convertido para Base64 | `YWRtaW46c2VuaGExMjM=` |
| Valor completo do cabeçalho | `Basic YWRtaW46c2VuaGExMjM=` |

O cliente pode reenviar o pedido assim:

```http
GET /admin/relatorio HTTP/1.1
Host: painel.example
Authorization: Basic YWRtaW46c2VuaGExMjM=

```

O servidor decodifica o valor, recupera `admin:senha123` e verifica as credenciais. Para outros pedidos protegidos por Basic, o cliente envia novamente usuário e senha nesse formato. Quando já sabe o esquema exigido, pode apresentar a credencial no primeiro pedido, sem esperar um `401`. [RFC 7617, Basic](https://www.rfc-editor.org/rfc/rfc7617.html#section-2)

### Base64: codificar e decodificar

**Codificar** é representar dados segundo uma regra. **Decodificar** é recuperar os dados seguindo a regra inversa. Base64 representa dados usando um alfabeto de 64 caracteres; pode acrescentar `=` no final para completar a representação. Neste exemplo, a conversão tem estes dois lados:

| Operação | Entrada | Saída |
| --- | --- | --- |
| Codificar em Base64 | `admin:senha123` | `YWRtaW46c2VuaGExMjM=` |
| Decodificar de Base64 | `YWRtaW46c2VuaGExMjM=` | `admin:senha123` |

Nenhuma chave secreta é necessária para fazer a volta. [[glossario/criptografia|Criptografia]], por sua vez, protege o conteúdo com chaves. Use Base64 quando um formato exigir uma representação textual dos dados, como o Basic; ela não esconde uma senha de quem consegue ler o cabeçalho. [MDN, Base64](https://developer.mozilla.org/en-US/docs/Glossary/Base64)

### Quando usar Basic?

Basic pode aparecer em ferramentas internas e integrações simples que já exigem esse esquema. Mesmo nesses casos, use [[glossario/https|HTTPS]]: a proteção do transporte impede que alguém apenas observando o tráfego leia as credenciais. O cliente e o servidor continuam tendo acesso a elas. HTTPS não transforma Base64 em criptografia; protege a comunicação que leva o cabeçalho. [MDN, autenticação HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication)

## Bearer: apresentar um token de acesso

Um [[glossario/token|token de acesso]] é um valor emitido para ser apresentado a uma API. Num fluxo simples de login, o cliente envia usuário e senha a um [[glossario/endpoint|endpoint]], um endereço da API associado a uma operação. Neste exemplo, essa operação é `POST /login`.

### 1. O cliente faz login

```http
POST /login HTTP/1.1
Host: api.example
Content-Type: application/json
Content-Length: 51

{"email":"ana@example.com","senha":"minhaSenha123"}
```

O corpo está em [[glossario/json|JSON]] e tem 51 bytes, sem quebra de linha final. Os nomes `email` e `senha` são escolhas desta API. Todos os exemplos desta aula com credenciais usam HTTPS, exceto o problema proposto no exercício 2.

### 2. O servidor entrega um token

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
Content-Length: 32

{"token":"token-didatico-ana-7"}
```

O corpo tem 32 bytes, sem quebra de linha final. `token` também é um nome escolhido para este exemplo. `Cache-Control: no-store`, visto na aula 5.3, orienta os caches a não guardar a resposta com a credencial.

`token-didatico-ana-7` é um valor fictício para enxergar o percurso completo. Em produção, o valor precisa ser gerado e validado de forma segura; este texto previsível não serve como segredo. Os blocos HTTP mostram os campos relevantes e omitem campos adicionais, como `Date` nas respostas.

### 3. O cliente apresenta o token

```http
GET /pedidos HTTP/1.1
Host: api.example
Authorization: Bearer token-didatico-ana-7

```

O servidor verifica o token e as permissões antes de entregar os pedidos. Num próximo acesso a `/perfil`, o cliente apresenta o token novamente. **O login inicial pode ser único durante um período; a apresentação da credencial acompanha cada chamada protegida que usa esse esquema.**

> [!example] O crachá da portaria
> Pense na portaria da aula sobre autenticação: você mostra um documento para receber um crachá e apresenta o crachá para entrar nos locais permitidos. O token ocupa esse segundo papel. A analogia termina aí: um token Bearer pode ser copiado, e quem obtiver uma cópia válida poderá apresentá-la sem ter feito o login original.

### Validade, renovação e formato

O servidor pode limitar a validade do token. Um token expirado pode levar a esta resposta:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 0

```

`invalid_token` significa “token inválido”; expiração é uma das causas possíveis. O cliente precisa obter uma credencial válida. Dependendo da aplicação, isso exige novo login ou renovação. Um **token de renovação**, explicado na entrada de token, pode permitir pedir outro token de acesso; ele é uma credencial diferente, que também precisa ser protegida. [RFC 6749, renovação](https://www.rfc-editor.org/rfc/rfc6749.html#section-1.5)

Bearer define como apresentar o token; não exige que ele seja um [[glossario/jwt|JWT]], um formato de token que transporta informações. O valor também pode ser aleatório e consultado pelo servidor. O fluxo `/login` acima é uma escolha didática da aplicação: Bearer não determina o endereço nem as etapas de obtenção do token. [RFC 6750, apresentação e erros](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1)

## Renovação: obter outro token sem digitar a senha novamente

O **token de acesso** serve para consultar recursos, como `/pedidos`. O **token de renovação**, também chamado *refresh token*, serve para solicitar outro token de acesso ao serviço que emite tokens. São credenciais diferentes, explicadas também na entrada de [[glossario/token|token]].

Use renovação quando a aplicação oferecer esse mecanismo e quiser manter o acesso após o vencimento do token de acesso, sem pedir a senha a cada vez. Emitir outro token não torna o antigo válido novamente. Nem toda aplicação emite tokens de renovação. [Auth0, tokens de renovação](https://auth0.com/docs/secure/tokens/refresh-tokens)

### 1. O login entrega duas credenciais

Vamos ampliar o exemplo anterior: após validar o login, esta API fictícia poderia responder com `200` e o seguinte **corpo JSON**. Aqui mostramos apenas o corpo:

```json
{
  "token": "acesso-ana-1",
  "expires_in": 900,
  "refresh_token": "renovacao-ana-1"
}
```

| Campo | Valor | O que significa |
| --- | --- | --- |
| `token` | `acesso-ana-1` | Token de acesso, usado em `Authorization: Bearer acesso-ana-1`. |
| `expires_in` | `900` | Duração do token de acesso em segundos a partir da emissão: 15 minutos. |
| `refresh_token` | `renovacao-ana-1` | Credencial para solicitar outro token de acesso. |

Os campos são escolhas desta API didática. Outros serviços podem usar outros campos e entregar a credencial de renovação de outra forma. Os valores previsíveis acima servem apenas para acompanhar a troca; não servem como segredos reais.

### 2. O token de acesso vence

Às 10h, o servidor emite `acesso-ana-1` com duração de 15 minutos. Às 10h05, ele ainda pode ser aceito. Às 10h16, já está expirado: a API recusa a consulta com `401` e o desafio Bearer mostrado anteriormente.

O cliente pode renovar antes do vencimento, se conhece o prazo, ou após identificar uma recusa por expiração. Um `401` sozinho não prova que o prazo venceu: a credencial pode estar inválida por outro motivo.

### 3. O cliente pede a renovação

Nesta API, o cliente envia `POST /renovar`, por HTTPS, com este corpo JSON:

```json
{
  "refresh_token": "renovacao-ana-1"
}
```

Essa credencial vai ao serviço que emite os tokens. Nas consultas a `/pedidos`, o cliente continua apresentando o **token de acesso** no Bearer. O endereço `/renovar` e o uso de JSON são escolhas deste exemplo; cada serviço define seu contrato.

O servidor verifica se a credencial de renovação é válida e se está associada ao cliente autorizado a usá-la. Ter um token de acesso vencido não basta para obter outro. [RFC 6749, renovação](https://www.rfc-editor.org/rfc/rfc6749.html#section-6)

### 4. O servidor entrega novos valores

Aceita a renovação, o servidor pode responder com `200` e este corpo:

```json
{
  "token": "acesso-ana-2",
  "expires_in": 900,
  "refresh_token": "renovacao-ana-2"
}
```

O cliente passa a usar `acesso-ana-2` e repete a consulta recusada com `Authorization: Bearer acesso-ana-2`.

### O que significa rotação?

**Rotação é substituir o token de renovação usado por um novo e invalidar o anterior.** Neste exemplo, o servidor faz duas coisas na mesma resposta:

| O que é trocado | Valor anterior | Valor novo | Para que serve o novo |
| --- | --- | --- | --- |
| Token de acesso | `acesso-ana-1` | `acesso-ana-2` | Consultar `/pedidos`. |
| Token de renovação | `renovacao-ana-1` | `renovacao-ana-2` | Pedir outro token de acesso na próxima renovação. |

O aplicativo guarda `renovacao-ana-2` no lugar de `renovacao-ana-1`. Na próxima renovação, apresenta o valor novo. **Você continua usando o aplicativo sem fazer outro login; essa troca acontece entre o aplicativo e o servidor.**

Voltando à portaria: seria como entregar o comprovante usado para obter o crachá e receber outro comprovante para a próxima vez. O antigo deixa de ser aceito. A comparação ajuda a entender a substituição; tokens digitais podem ser copiados, ao contrário de entregar um único papel.

Usa-se a [[glossario/rotacao-de-token|rotação de token]] para ajudar a detectar o uso de cópias roubadas: se o aplicativo já usou `renovacao-ana-1` e alguém o apresenta novamente, o servidor identifica a reutilização de um valor invalidado. Ele pode bloquear as próximas renovações e exigir uma nova autorização. Rotação é uma medida de proteção adotada pelo serviço; obter outro token de acesso não exige, por si só, trocar também o token de renovação. [RFC 9700, rotação](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2)

### 5. A renovação também pode falhar

O token de renovação pode expirar ou ser **revogado**, isto é, invalidado pelo serviço antes do fim do prazo. Se ele deixou de ser aceito e não há outra forma válida de continuar, o cliente encaminha o usuário para um novo login. Reenviar indefinidamente a mesma credencial recusada não resolve a causa.

> [!example] Trocar o crachá na portaria
> O token de acesso é como um crachá com prazo curto. A credencial de renovação é como um comprovante aceito pela portaria para emitir outro crachá sem conferir novamente o documento original. Se o comprovante também deixa de ser aceito, é preciso refazer a identificação inicial. A analogia termina aí: tokens são dados que podem ser copiados, e o servidor precisa verificá-los e protegê-los.

> [!info] Por que usar dois tokens?
> **O refresh token permite que você continue usando o aplicativo sem fazer login toda vez que o token de acesso vence.** Por exemplo: você faz login às 10h; às 10h15, o acesso vence; o aplicativo usa o refresh token para obter outro acesso, sem pedir sua senha novamente.
>
> O prazo curto do token de acesso tem uma finalidade de segurança: se alguém roubar **apenas esse token**, poderá usá-lo somente até ele vencer ou ser invalidado. No exemplo, uma cópia roubada às 10h14 vence às 10h15. O aplicativo legítimo consegue continuar porque tem também o refresh token.
>
> Por isso o refresh token precisa ser protegido: se alguém conseguir roubá-lo e usá-lo, poderá pedir novos tokens de acesso. Se ele também vencer ou for invalidado, pode ser necessário fazer login novamente. Cada serviço define os prazos e as condições para aceitar a renovação.

### Se roubarem um token, não conseguem roubar o outro?

**Podem conseguir, sim. Se os dois estiverem no mesmo armazenamento e o invasor conseguir ler tudo ali, ele pode copiar os dois. Ter dois tokens, por si só, não impede esse roubo.** O nome “token” também não determina onde nem como cada valor é guardado.

A vantagem depende de **por onde cada token passa e de como cada um é protegido**. Neste exemplo:

| Requisição | Token apresentado | Quem o recebe |
| --- | --- | --- |
| Consultar `/pedidos` | `acesso-ana-1` | A API que entrega os pedidos. |
| Pedir outro acesso em `/renovar` | `renovacao-ana-1` | O serviço que emite tokens. |

No OAuth, o refresh token é apresentado ao serviço emissor; ele não acompanha as consultas aos recursos da API. Assim, se uma falha na API de pedidos expuser o token recebido naquela consulta, esse vazamento pode revelar **só o token de acesso**. O refresh token não foi enviado para ela. São papéis diferentes, mesmo quando a implementação os reúne no mesmo sistema. [RFC 6749, token de renovação](https://www.rfc-editor.org/rfc/rfc6749.html#section-1.5)

Compare três situações:

| O que o invasor consegue copiar e usar | O que acontece |
| --- | --- |
| Só o token de acesso | Consegue exercer as permissões daquele token até ele vencer ou ser invalidado. Sem outra credencial aceita, não consegue renová-lo. |
| O token de acesso e o refresh token | Pode continuar obtendo acessos enquanto o serviço aceitar a renovação. O prazo curto do acesso, sozinho, não encerra esse ataque. |
| O armazenamento onde o aplicativo guardou os dois, com permissão para ler ambos | A separação em dois valores não impede que ambos sejam roubados. É preciso proteger esse armazenamento e o uso da renovação. |

Uma aplicação também pode manter o refresh token no seu servidor e enviar apenas o necessário ao navegador. Outra pode guardar ambos no dispositivo do usuário. **Não dá para concluir que ficam guardados da mesma forma só porque ambos são tokens:** é preciso conhecer a implementação.

> [!info] Assinar o token impede usar uma cópia roubada?
> **A assinatura permite verificar alterações no token; ela não impede que alguém apresente uma cópia intacta.** Pense num JWT assinado que identifica Ana: mudar o nome para Bruno faz a verificação falhar; copiar o JWT de Ana inteiro preserva a assinatura válida. Se o serviço o aceita como Bearer, essa cópia pode ser usada dentro das regras de validade e permissão.
>
> Nem todo token é JWT ou tem assinatura. Ele também pode ser um valor aleatório que o servidor consulta. Formato, assinatura e armazenamento são decisões diferentes. Ver [[glossario/jwt|JWT]] e [[glossario/assinatura-digital|assinatura digital]]. [RFC 7519, formato JWT](https://www.rfc-editor.org/rfc/rfc7519.html#section-3)

### E a rotação resolve o roubo dos dois?

Ela pode ajudar a **detectar a reutilização**, mas não garante que o primeiro uso da cópia roubada será impedido. Exemplo: o invasor usa `renovacao-ana-1` antes do aplicativo e recebe novos tokens. Depois, o aplicativo apresenta o mesmo `renovacao-ana-1`, já invalidado. O servidor detecta essa reutilização e pode bloquear as renovações relacionadas; não sabe, só por essa repetição, qual dos dois era o invasor. O acesso emitido antes dessa detecção pode continuar válido até vencer ou ser invalidado por outro mecanismo. [RFC 9700, proteção e rotação](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2)

Portanto, o refresh token permite continuar sem repetir o login. A validade curta reduz o tempo de uso de um **token de acesso vazado isoladamente**. Para proteger contra o roubo do refresh token, o serviço precisa combinar armazenamento protegido e controles sobre a renovação; simplesmente criar um segundo token não basta.

### Não seria mais simples revogar o token de acesso?

**Sim: usar um token de acesso que o servidor consegue revogar é uma alternativa válida. Nem toda aplicação precisa de refresh token.** A escolha depende de como o serviço verifica o acesso e de como quer manter o usuário conectado.

Revogar e expirar resolvem situações diferentes:

| Medida | Como o acesso termina | Exemplo |
| --- | --- | --- |
| Expiração | O prazo definido para aquele token chega ao fim. | Emitido às 10h, ele vence às 10h15 mesmo que ninguém descubra um roubo. |
| Revogação | O serviço invalida aquele token, por uma ação do usuário ou por uma regra do sistema. | Às 10h04, o usuário pede para encerrar aquele acesso; o serviço o bloqueia antes do vencimento. |

Para a revogação funcionar, a API que recebe o token precisa saber que ele foi bloqueado. Por exemplo: a cada consulta a `/pedidos`, ela consulta um registro que informa se aquele token continua ativo. Quando o serviço o marca como revogado, as próximas verificações o recusam. Em um sistema com vários servidores, essa informação precisa chegar a todos os que aceitam o token; a recusa depende de quando eles recebem ou consultam a atualização. [RFC 7009, implementação](https://www.rfc-editor.org/rfc/rfc7009.html#section-3) · [RFC 7662, consulta do estado do token](https://www.rfc-editor.org/rfc/rfc7662.html#section-2)

Outra possibilidade é a API verificar a assinatura e o vencimento de um JWT sem consultar esse registro a cada pedido. Nesse caso, **marcar o token como revogado em outro lugar não muda o JWT já entregue**: é preciso acrescentar uma verificação de bloqueio ou esperar o vencimento. Tokens curtos limitam essa espera; o refresh token permite ao aplicativo legítimo obter o próximo acesso sem pedir outro login.

Se o serviço mantiver um único token por mais tempo e verificar se ele foi revogado a cada uso, também pode manter o usuário conectado. Porém, **um roubo que ninguém detectou nem levou a algum bloqueio não é encerrado só porque existe a opção de revogar**. Por isso, um serviço pode combinar prazo de validade e revogação, com ou sem refresh token.

> [!info] Revogar o refresh token também revoga os acessos já emitidos?
> Isso depende da implementação. Bloquear novas renovações não garante, sozinho, que um token de acesso já entregue será recusado imediatamente. O serviço precisa invalidar também os acessos e fazer as APIs reconhecerem essa invalidação, ou aguardar que eles vençam. [RFC 7009, revogação](https://www.rfc-editor.org/rfc/rfc7009.html#section-2.1)

## Comparando os dois esquemas

| Aspecto | Basic | Bearer |
| --- | --- | --- |
| O que o cliente apresenta | Usuário e senha em Base64. | Um token de acesso. |
| O que se repete nas chamadas protegidas | A apresentação de usuário e senha codificados. | A apresentação do token. |
| Proteção do transporte | Usa HTTPS para proteger a credencial. | Usa HTTPS para proteger a credencial. |
| Validade | O esquema não inclui um prazo; a conta pode ser bloqueada ou a senha alterada. | É comum o servidor definir prazo e regras para invalidar o token. |
| Quando aparece | Integrações e ferramentas que adotam autenticação com usuário e senha. | APIs que adotam tokens para controlar o acesso. |

> [!info] Token válido significa acesso a tudo?
> O servidor ainda verifica a permissão. Um token pode permitir consultar pedidos e não permitir abrir o relatório administrativo. Como vimos na [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|aula 4.4]], `401` indica falta de credencial válida; `403 Forbidden` pode indicar que a credencial foi aceita, mas a ação foi recusada. Bearer significa “portador”: apresentar um token válido dá os direitos associados a ele, dentro das restrições aplicáveis. [RFC 6750, erros](https://www.rfc-editor.org/rfc/rfc6750.html#section-3.1)

## Lendo um exemplo com curl.exe

No PowerShell do Windows, este comando mostra como apresentar as credenciais Basic à API fictícia:

```powershell
curl.exe -i --basic --user "admin:senha123" https://painel.example/admin/relatorio
```

| Pedaço | O que faz |
| --- | --- |
| `curl.exe` | Executa o programa curl, evitando a confusão com o apelido `curl` do Windows PowerShell. |
| `-i` | Mostra os cabeçalhos da resposta antes do corpo. |
| `--basic` | Seleciona autenticação Basic. |
| `--user "admin:senha123"` | Informa usuário e senha; o curl monta a codificação para Basic. |
| `https://painel.example/admin/relatorio` | Define o endereço do pedido, usando HTTPS. |

Para Bearer, o cliente fornece o cabeçalho com o token recebido:

```powershell
curl.exe -i -H "Authorization: Bearer token-didatico-ana-7" https://api.example/pedidos
```

`-H` adiciona ao pedido o cabeçalho escrito entre aspas. Esses endereços `.example` são ilustrativos: os comandos mostram a sintaxe, mas não acessam uma API funcional. Use valores fictícios ao compartilhar comandos e capturas de tela; senha e token reais dão acesso à conta. [Manual do curl](https://curl.se/docs/manpage.html#--basic)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. O que cada lado envia?
> O servidor responde `401` com `WWW-Authenticate: Basic realm="Equipe"`. Qual esquema ele solicita? Qual cabeçalho o cliente usa para apresentar as credenciais? O texto `Equipe` é uma senha?
>
> > [!success]- Resposta
> > Solicita `Basic`. O cliente envia `Authorization` com `Basic` e a codificação Base64 de usuário e senha. `Equipe` é o nome da área de proteção, definido por `realm`; não é uma senha.

> [!question] 2. A senha ficou protegida?
> Uma ferramenta envia `Authorization: Basic YWRtaW46c2VuaGExMjM=` por HTTP sem TLS. O desenvolvedor afirma que a senha está protegida porque o texto parece embaralhado. Como avaliar essa afirmação?
>
> > [!success]- Resposta
> > Base64 é reversível sem chave: esse valor recupera `admin:senha123`. Quem conseguir observar o cabeçalho poderá recuperar a senha. A comunicação precisa de HTTPS para proteger as credenciais no transporte.

> [!question] 3. O login anterior basta?
> Ana fez login e recebeu um token válido. Depois envia `GET /pedidos` sem `Authorization` a uma API que exige Bearer nessa rota e não aceita outra credencial. Ela manteve a conexão aberta. O servidor pode aceitar o pedido só por causa do login anterior?
>
> > [!success]- Resposta
> > Nesse cenário, falta apresentar o token em `Authorization: Bearer ...`. A conexão aberta não substitui a credencial. O servidor deve solicitar autenticação com `401` e `WWW-Authenticate`.

> [!question] 4. Reconhecido, mas sem permissão
> Uma API aceita o token de Ana para ler pedidos. Ela apresenta o mesmo token válido em `/admin/relatorio`, mas a conta não tem permissão administrativa. Bearer garante acesso? Qual status comunica essa recusa?
>
> > [!success]- Resposta
> > Bearer permite apresentar a credencial; a aplicação ainda confere as permissões. Nesse cenário, `403 Forbidden` comunica a recusa da ação mesmo com a credencial aceita.

> [!question] 5. Qual token usar depois da renovação?
> Uma API entregou `acesso-ana-1` e `renovacao-ana-1`. O primeiro expirou. A operação `POST /renovar` aceitou o segundo e devolveu `acesso-ana-2` e `renovacao-ana-2`, invalidando o token de renovação anterior. Qual valor vai no Bearer da próxima consulta a `/pedidos`? Qual fica para uma futura renovação? E se a credencial de renovação também tivesse expirado?
>
> > [!success]- Resposta
> > A consulta usa `Authorization: Bearer acesso-ana-2`. O cliente substitui a credencial de renovação antiga por `renovacao-ana-2`. Se a renovação também foi recusada por expiração e não há outra forma válida de continuar, o usuário precisa fazer login novamente.

## De onde vêm as palavras

*Basic* significa “básico”; *bearer*, “portador”; *realm*, “reino” ou “domínio”. Base64 recebeu esse nome pelo alfabeto de 64 caracteres usado na representação. As origens e fontes estão nas entradas correspondentes do glossário.

> [!tip] Para guardar
> Leia o esquema e a credencial separadamente. **Basic reapresenta usuário e senha codificados; Bearer reapresenta um token.** Use HTTPS nos dois casos. O servidor verifica a credencial e a permissão em cada acesso protegido; `401` pede autenticação válida e traz `WWW-Authenticate`.

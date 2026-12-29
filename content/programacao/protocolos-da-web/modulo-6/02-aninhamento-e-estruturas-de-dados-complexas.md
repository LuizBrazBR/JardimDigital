---
title: "6.2 Aninhamento e estruturas de dados complexas"
tags:
  - protocolos-da-web
  - json
---

Na [[programacao/protocolos-da-web/modulo-6/01-a-sintaxe-do-json-tipos-objetos-e-arrays|aula 6.1]], vimos os seis tipos de valor do [[glossario/json|JSON]] e, de passagem, que um deles pode ficar dentro de outro. Esta aula cuida só disso: como montar dados com várias camadas, como chegar a um valor lá no fundo e quando parar de pôr coisa dentro de coisa.

> [!abstract] Definição
> **[[glossario/aninhamento|Aninhamento]] é colocar um objeto ou um array dentro de outro objeto ou array.** É assim que o JSON mostra que um dado está ligado a outro: o endereço de uma pessoa, os itens de um pedido, os comentários de uma publicação.

## Dado plano e dado aninhado

Um dado **plano** tem uma camada só: cada chave leva direto a um texto, número, booleano ou null.

```json
{ "nome": "Lia", "cidade": "Olinda", "estado": "PE" }
```

No dado **aninhado**, pelo menos uma chave leva a outro objeto ou a um array:

```json
{ "nome": "Lia", "endereco": { "cidade": "Olinda", "estado": "PE" } }
```

As informações são as mesmas. No segundo, porém, está escrito que cidade e estado formam um conjunto chamado `endereco`.

> [!example] Pastas do computador
> Uma pasta pode ter arquivos e também outras pastas. Para achar um arquivo, você segue um caminho: `Documentos`, depois `Contas`, depois `luz.pdf`. No JSON aninhado também se segue um caminho: `cliente`, depois `endereco`, depois `cidade`.
>
> A analogia deixa de valer em dois pontos: no computador você pode mover um arquivo sem mexer no resto, e o JSON é um texto só, que viaja inteiro. E um array guarda os valores por posição, coisa que uma pasta não faz.

## Um para um e um para muitos

Antes de escolher entre objeto e array, faça uma pergunta: **para uma coisa de cá, quantas existem de lá?** A resposta tem nome:

| Nome | O que quer dizer | Exemplo | Como fica no JSON |
| --- | --- | --- | --- |
| **Um para um** | Uma coisa de cá se liga a uma de lá. | Um pedido tem um endereço de entrega. | Objeto dentro de objeto |
| **Um para muitos** | Uma coisa de cá se liga a várias de lá. | Um pedido tem vários itens. | Array de objetos |

Essa contagem se chama [[glossario/cardinalidade|cardinalidade]]. A palavra aparece bastante quando se fala de [[glossario/banco-de-dados|banco de dados]]; no dia a dia, as pessoas dizem só "é um para muitos".

**Quem decide a contagem é a aplicação, não o JSON.** Se a loja guarda um endereço por cliente, `endereco` é um objeto. Se ela permite cadastrar casa e trabalho, vira `enderecos`, um array. "Muitos" também não obriga a ter vários: um pedido com um item só continua com um array, de um elemento. Assim, quem recebe sempre lê do mesmo jeito.

### Objeto dentro de objeto

```json
{
  "id": 57,
  "nome": "Lia Nunes",
  "endereco": {
    "rua": "Rua do Sol",
    "numero": 40,
    "cidade": "Olinda",
    "estado": "PE"
  }
}
```

A chave `"endereco"` é uma chave como as outras. A diferença é o valor dela: em vez de um texto, um objeto inteiro, da `{` até a `}`.

**Quando usar:** quando alguns campos só fazem sentido juntos. O nome do conjunto também evita confusão. Um `"numero"` solto poderia ser o número do cliente ou o da casa; dentro de `"endereco"`, só pode ser o da casa.

### Array de objetos

```json
{
  "pedidoId": 318,
  "itens": [
    { "produto": "Caderno", "quantidade": 3, "precoUnitario": 12.5 },
    { "produto": "Estojo", "quantidade": 1, "precoUnitario": 28 }
  ],
  "total": 65.5
}
```

É o mesmo array de objetos da [[programacao/logica-de-programacao/modulo-6/05-array-de-objetos-uma-lista-de-registros|aula 6.5 do curso de lógica]], agora como valor de uma chave. Leia de fora para dentro:

| Pedaço | O que é |
| --- | --- |
| O `{` da primeira linha | O pedido começa. |
| `"itens": [` | A chave `itens` guarda uma lista, que começa aqui. |
| `{ "produto": "Caderno", ... }` | O primeiro item: um objeto completo. |
| A vírgula depois desse `}` | Separa um item do próximo. |
| `]` | A lista acabou, mas o pedido continua. |
| `"total": 65.5` | Um campo do pedido, não de um item. |

**Quando usar:** quando pode haver mais de uma coisa do mesmo tipo e cada uma tem várias informações. Se cada elemento for um valor só, um array simples basta: `"cores": ["azul", "verde"]`.

O nome da chave ajuda: singular para objeto (`endereco`), plural para array (`itens`). É um costume, não uma regra do JSON.

## Como chegar a um valor lá dentro

Juntando os dois padrões, o pedido fica assim. Aqui ele já está numa variável do JavaScript, para podermos ler os valores. A aula 6.3 mostra como o texto JSON recebido vira um objeto desses.

```js
const pedido = {
  "pedidoId": 318,
  "cliente": {
    "nome": "Lia Nunes",
    "endereco": { "cidade": "Olinda", "estado": "PE" }
  },
  "itens": [
    { "produto": "Caderno", "quantidade": 3, "precoUnitario": 12.5 },
    { "produto": "Estojo", "quantidade": 1, "precoUnitario": 28 }
  ],
  "total": 65.5
};

console.log(pedido.cliente.endereco.cidade); // Olinda
console.log(pedido.itens[0].produto);        // Caderno
```

São duas ferramentas: **ponto e nome** para entrar num objeto, **colchetes e [[glossario/indice|índice]]** para entrar num array. O caminho se lê da esquerda para a direita, um passo por vez:

| Escrito | Vale |
| --- | --- |
| `pedido` | o pedido inteiro |
| `pedido.itens` | o array com os dois itens |
| `pedido.itens[0]` | o primeiro item, um objeto |
| `pedido.itens[0].produto` | `"Caderno"` |

Para passar por todos os itens, use o `for...of`. Este laço confere o total:

```js
let soma = 0;

for (const item of pedido.itens) {
  soma = soma + item.quantidade * item.precoUnitario;
}

console.log(soma); // 65.5
```

| Volta | `item.produto` | `quantidade * precoUnitario` | `soma` depois |
| --- | --- | --- | --- |
| 1 | `"Caderno"` | `3 * 12.5` = `37.5` | `37.5` |
| 2 | `"Estojo"` | `1 * 28` = `28` | `65.5` |

### O erro que você vai ver: pular uma camada

```js
console.log(pedido.endereco.cidade);
// TypeError: Cannot read properties of undefined (reading 'cidade')
```

O endereço está dentro de `cliente`, e o caminho pulou essa camada. O JavaScript andou assim:

1. `pedido.endereco`: o pedido não tem essa chave, então o resultado é `undefined`. Até aqui, nenhum erro.
2. `undefined.cidade`: não dá para pegar uma propriedade de `undefined`. Aqui o programa para.

A mensagem diz "não consigo ler propriedades de `undefined` (lendo `cidade`)". **O nome entre parênteses é o passo seguinte ao que falhou.** O problema está no pedaço logo antes dele: `endereco`.

Outro engano parecido é esquecer o índice. `pedido.itens.produto` dá `undefined`, porque quem tem `produto` é cada item, não a lista.

## Até onde vale a pena aninhar

Cada objeto ou array aberto dentro de outro soma um **nível**. Nesta aula, o objeto de fora conta como nível 1:

```text
{                              nível 1: o pedido
  "cliente": {                 nível 2: o cliente
    "endereco": {              nível 3: o endereço
      "cidade": "Olinda"
    }
  }
}
```

As anotações à direita são só para esta página; o JSON não aceita comentários.

A regra prática da aula: **se passou de três ou quatro níveis, desconfie.** Não é uma proibição, e o texto continua sendo JSON válido. O motivo é a leitura: em `pedido.cliente.endereco.cidade.regiao.pais.nome`, quem usa o dado precisa decorar todas as camadas, e qualquer uma que falte causa o erro que acabamos de ver.

### A saída: guardar o id em vez do objeto inteiro

Um pedido pode trazer o cliente de duas maneiras.

**Embutir** é pôr os dados do cliente ali dentro:

```json
{
  "pedidoId": 318,
  "cliente": { "id": 57, "nome": "Lia Nunes", "telefone": "81 5555-0100" }
}
```

**Referenciar por id** é pôr só o [[glossario/identificador|identificador]] dele:

```json
{
  "pedidoId": 318,
  "clienteId": 57
}
```

No segundo caso, quem precisar do nome faz outra requisição, para outro [[glossario/endpoint|endpoint]]:

| Requisição | O que a resposta traz |
| --- | --- |
| `GET /pedidos/318` | O pedido, com `"clienteId": 57`. |
| `GET /clientes/57` | Os dados da cliente 57. |

É a diferença entre anexar um documento inteiro ao e-mail e escrever "veja o contrato nº 57". A comparação para aí: o anexo é uma cópia congelada, enquanto uma API que embute o cliente pode buscar os dados atuais a cada resposta.

| | Embutir | Referenciar por id |
| --- | --- | --- |
| Vantagem | Tudo chega numa resposta só. | Resposta menor e mais rasa. |
| Custo | Resposta maior, com dados que talvez ninguém use. | Mais uma requisição para ver os detalhes. |
| Quando usar | O dado quase sempre é usado junto e pertence àquela coisa: os itens de um pedido. | O dado existe por conta própria, é grande ou só às vezes interessa: o cadastro completo do cliente. |

Também existe o meio-termo: mandar o id e o pouco que a tela precisa, como `"cliente": { "id": 57, "nome": "Lia Nunes" }`.

### E o limite da máquina?

A especificação do JSON não define uma profundidade máxima, mas permite que cada programa imponha a sua. [RFC 8259, seção 9](https://www.rfc-editor.org/rfc/rfc8259.html#section-9)

O motivo está no trabalho do **parser**, a parte do programa que [[glossario/parse|lê o texto e reconhece a estrutura]]. A cada `{` ou `[` que abre, ele precisa lembrar que aquilo ainda está aberto. Quando encontra o fechamento, volta para a camada de fora. É uma [[glossario/pilha|pilha]], como a de pratos da [[programacao/logica-de-programacao/modulo-6/02-mexendo-no-array-adicionar-remover-e-o-tamanho|aula 6.2 do curso de lógica]]: o último que abriu é o primeiro que fecha.

Uma pilha ocupa memória. Alguém mal-intencionado pode mandar um texto com milhares de `[` só para fazer essa pilha crescer até derrubar um parser sem proteção. Por isso muitos servidores recusam corpos grandes ou fundos demais. Com dados normais, você não chega perto disso.

> [!info]- Testando de verdade: 10 mil arrays, um dentro do outro
> Fiz o teste com um texto de 10 mil `[` seguidos de 10 mil `]`:
>
> | Programa | O que aconteceu |
> | --- | --- |
> | Python 3.13 (`json.loads`) | Recusou, com o erro `RecursionError: maximum recursion depth exceeded`. |
> | Node.js 22 (`JSON.parse`) | Leu sem erro. |
>
> A mensagem do Python diz que passou do limite de profundidade. O mesmo texto é JSON válido nos dois casos; o que muda é o limite de cada programa.

## Array dentro de array: a posição sem nome

Este JSON é válido:

```json
[[1, "Recife"], [2, "Salvador"]]
```

O array de fora tem dois elementos, e cada um é outro array. Mas o que é o `1`? O id da cidade? A posição num ranking? **O texto não diz.** Quem lê precisa saber de cor que o índice `0` é uma coisa e o índice `1` é outra.

Com objetos, cada valor ganha um nome:

```json
[
  { "id": 1, "nome": "Recife" },
  { "id": 2, "nome": "Salvador" }
]
```

| | Array de arrays | Array de objetos |
| --- | --- | --- |
| Pegar "Salvador" | `cidades[1][1]` | `cidades[1].nome` |
| Se alguém puser o estado antes do nome | `cidades[1][1]` passa a dar o estado, sem erro nenhum | `cidades[1].nome` continua certo |
| Tamanho, sem espaços | 29 bytes | 53 bytes |

O array de objetos fica maior porque repete as chaves. Em geral compensa: 24 bytes a mais são pouco perto de um erro silencioso.

> [!info] Quando array de arrays é uma boa escolha
> Quando todos os valores são do mesmo tipo e a posição **é** a informação, como num tabuleiro: linha 0, coluna 2. É a [[glossario/matriz|matriz]]. Um tabuleiro de jogo da velha fica claro assim: `[["X", "O", ""], ["", "X", ""], ["O", "", "X"]]`.

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Qual é o caminho?
> Escreva, em JavaScript, o caminho para chegar (a) ao e-mail da professora, (b) ao nome da segunda aluna da lista e (c) à segunda nota de Caio.
>
> ```js
> const turma = {
>   "turma": "B",
>   "professora": {
>     "nome": "Rute",
>     "contato": { "email": "rute@exemplo.com" }
>   },
>   "alunos": [
>     { "nome": "Caio", "notas": [7, 9] },
>     { "nome": "Iara", "notas": [10, 8] }
>   ]
> };
> ```
>
> > [!success]- Resposta
> > - (a) `turma.professora.contato.email`, que vale `"rute@exemplo.com"`.
> > - (b) `turma.alunos[1].nome`, que vale `"Iara"`. O segundo elemento tem índice 1.
> > - (c) `turma.alunos[0].notas[1]`, que vale `9`. São dois arrays no caminho, então há dois índices: um escolhe o aluno, o outro escolhe a nota.

> [!question] 2. Onde o caminho quebrou?
> O programa abaixo para com `TypeError: Cannot read properties of undefined (reading 'placa')`. Qual pedaço deu `undefined`, e como corrigir?
>
> ```js
> const entrega = {
>   "codigo": "E-12",
>   "motorista": {
>     "nome": "Davi",
>     "veiculo": { "modelo": "Van", "placa": "ABC1D23" }
>   }
> };
>
> console.log(entrega.veiculo.placa);
> ```
>
> > [!success]- Resposta
> > O pedaço antes de `placa`: `entrega.veiculo`. A entrega não tem a chave `veiculo`; quem tem é o motorista. O caminho certo passa por essa camada: `entrega.motorista.veiculo.placa`.

> [!question] 3. Dê nome às posições
> Uma API devolve a lista abaixo. Quem escreveu avisou que a ordem é: nome do filme, ano, se já foi visto. Reescreva para que ninguém precise desse aviso.
>
> ```json
> [["Central do Brasil", 1998, true], ["Bacurau", 2019, false]]
> ```
>
> > [!success]- Resposta
> > Uma possibilidade:
> >
> > ```json
> > [
> >   { "titulo": "Central do Brasil", "ano": 1998, "visto": true },
> >   { "titulo": "Bacurau", "ano": 2019, "visto": false }
> > ]
> > ```
> >
> > O array de fora continua, porque são vários filmes. Só os arrays de dentro viram objetos.

> [!question] 4. Monte o JSON de uma publicação
> Uma publicação tem id `90` e texto `Cheguei!`. Ela tem uma autora, com id `7` e nome `Bia`, e dois comentários: `Boa viagem`, de Caio, e `Aproveite`, de Iara. Para cada parte, decida primeiro se é um para um ou um para muitos.
>
> > [!success]- Resposta
> > Autora: um para um, então objeto. Comentários: um para muitos, então array de objetos.
> >
> > ```json
> > {
> >   "id": 90,
> >   "texto": "Cheguei!",
> >   "autora": { "id": 7, "nome": "Bia" },
> >   "comentarios": [
> >     { "autor": "Caio", "texto": "Boa viagem" },
> >     { "autor": "Iara", "texto": "Aproveite" }
> >   ]
> > }
> > ```
> >
> > Os nomes das chaves podem ser outros. O que importa é a forma.

> [!question] 5. Embutir ou referenciar?
> A tela de uma biblioteca lista 50 empréstimos e mostra só o título do livro e a data. Hoje, cada empréstimo traz o livro inteiro: título, resumo, editora com endereço, e a lista de todos os capítulos. O que você mudaria?
>
> > [!success]- Resposta
> > Mandaria só o que a tela usa, mais o id para quem quiser os detalhes:
> >
> > ```json
> > {
> >   "data": "2026-12-01",
> >   "livro": { "id": 13, "titulo": "Vidas Secas" }
> > }
> > ```
> >
> > Quem abrir o livro busca o resto em `GET /livros/13`. Mandar só `"livroId": 13` deixaria a resposta ainda menor, mas a tela teria de buscar cada título com outra requisição.

## De onde vêm as palavras

As origens estão nas entradas de [[glossario/aninhamento|aninhamento]], que vem de *ninho*, [[glossario/cardinalidade|cardinalidade]], que passa pela dobradiça de uma porta, e [[glossario/pilha|pilha]].

> [!tip] Para guardar
> - Um para um: objeto dentro de objeto. Um para muitos: array de objetos.
> - Ponto e nome entram num objeto; colchetes e índice entram num array.
> - `Cannot read properties of undefined (reading 'x')`: o problema está no pedaço logo antes de `x`.
> - Passou de três ou quatro níveis, pense em mandar só o id e deixar os detalhes para outra requisição.
> - Array de arrays só quando a posição já diz tudo. No resto, dê nome aos valores.

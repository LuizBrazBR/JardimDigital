---
title: "6.1 A sintaxe do JSON: tipos, objetos e arrays"
tags:
  - protocolos-da-web
  - json
---

Na [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|aula 5.5]], vimos cookies, sessão e as permissões de acesso entre origens. Agora vamos olhar para os dados que uma aplicação envia no [[glossario/corpo|corpo]] de uma mensagem HTTP. Um formato frequente para esse texto é o [[glossario/json|JSON]].

> [!abstract] Definição
> **JSON é um formato de texto para representar dados usando seis tipos de valor: texto, número, booleano, null, objeto e array.** Sua [[glossario/sintaxe|sintaxe]] define como escrever esses valores e combiná-los.

## Texto que programas de linguagens diferentes entendem

JSON abrevia *JavaScript Object Notation*: “notação de objetos do JavaScript”. **Notação**, aqui, significa uma maneira de representar algo por escrito. O formato nasceu a partir da escrita de dados em [[glossario/javascript|JavaScript]], mas pode ser lido e produzido por programas de outras linguagens, como Python.

Na [[programacao/protocolos-da-web/modulo-5/02-content-type-e-accept-a-negociacao-de-conteudo|aula 5.2]], o [[glossario/content-type|Content-Type]] informava o formato do corpo. Quando ele indica `application/json`, o remetente está dizendo que o corpo contém JSON. O cabeçalho descreve o formato; o corpo contém os dados.

Por exemplo, estes poderiam ser os dados de uma resposta sobre uma cliente:

```json
{
  "nome": "Lia",
  "idade": 31
}
```

Esse texto descreve dois dados. Ele não manda executar uma tarefa. Use JSON quando precisar enviar ou guardar dados de uma forma que os programas envolvidos consigam interpretar. [MDN, trabalhando com JSON](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON)

> [!example] O conteúdo da encomenda
> Retomando a comparação da mensagem HTTP com uma encomenda: o cabeçalho informa como interpretar o conteúdo; o JSON é uma maneira de escrever os dados que vão dentro dela. Dois destinatários podem falar idiomas diferentes e ainda entender o mesmo formulário combinado.
>
> A analogia termina aí: os programas precisam obedecer a regras exatas de escrita; não conseguem adivinhar a intenção de quem preencheu o texto.

## Os seis tipos de valor

Um [[glossario/tipo-de-dado|tipo de dado]] é uma categoria de valor. Ela diferencia, por exemplo, o número `31` do texto `"31"`.

| Nome na especificação | O que representa | Exemplo em JSON | Quando usar |
| --- | --- | --- | --- |
| `string` | [[glossario/string\|Texto]], delimitado por aspas duplas. | `"Olinda"` | Nomes, cidades e outros textos. |
| `number` | Número, sem aspas. | `31` ou `1.72` | Quantidades e medidas. |
| `boolean` | [[glossario/booleano\|Booleano]]: verdadeiro ou falso. | `true` ou `false` | Uma informação com duas possibilidades, como estar ativa. |
| `null` | [[glossario/null\|Ausência de valor]], representada explicitamente. | `null` | Uma informação sem valor, conforme o combinado da aplicação. |
| `object` | [[glossario/objeto\|Objeto]]: pares de nome e valor entre `{` e `}`. | `{"cidade": "Olinda"}` | Informações identificadas por nomes. |
| `array` | [[glossario/array\|Array]]: valores em uma ordem, entre `[` e `]`. | `["leitora", "revisora"]` | Uma lista de valores. |

### Texto, número e booleano

As aspas fazem diferença:

| Valor | Tipo | Como interpretar |
| --- | --- | --- |
| `31` | Número | Uma quantidade numérica. |
| `"31"` | Texto | Dois caracteres: `3` e `1`. |
| `false` | Booleano | Falso. |
| `"false"` | Texto | A palavra inglesa escrita como texto. |

Use número para uma idade que será comparada com outras idades. Um código como `"007"` pode ser texto: os zeros fazem parte da identificação, e não de uma quantidade.

JSON usa **ponto para a parte decimal**, como `1.72`. Em `[1, 72]`, a vírgula separa dois valores: o número `1` e o número `72`. Há um único tipo `number` no formato, tanto para inteiros como para decimais.

### Null: o campo existe, mas está sem valor

Compare estes dois objetos:

```json
{"dataCancelamento": null}
```

```json
{"dataCancelamento": ""}
```

No primeiro, o valor é `null`. No segundo, o valor é uma string vazia: há aspas, mas nenhum caractere entre elas. Use `null` quando o acordo da aplicação prever que aquele dado pode estar sem valor.

| Exemplo | O que foi escrito |
| --- | --- |
| `{"dataCancelamento": null}` | O campo está presente com valor nulo. |
| `{"dataCancelamento": ""}` | O campo está presente com texto vazio. |
| `{"dataCancelamento": "null"}` | O campo está presente com um texto de quatro letras. |
| `{}` | O objeto está vazio; o campo não foi enviado. |

Num cadastro, a aplicação pode combinar que `null` significa “a cliente ainda não cancelou”. **Esse significado vem da aplicação**: o formato JSON só representa o valor nulo, sem explicar o motivo da ausência.

## Objeto: encontrar um valor pelo nome

Um objeto reúne pares de [[glossario/chave|chave]] e valor. A chave é o nome da informação; o valor é o conteúdo associado a esse nome. Cada par também pode ser chamado de [[glossario/propriedade|propriedade]] ou [[glossario/campo|campo]].

```json
{
  "nome": "Lia",
  "idade": 31
}
```

| Pedaço | Nome | O que faz |
| --- | --- | --- |
| `{` | Abertura do objeto | Inicia o conjunto de pares. |
| `"nome"` | Chave | Identifica a informação. |
| `:` | Dois-pontos | Separa a chave do valor. |
| `"Lia"` | Valor | É o texto associado à chave `"nome"`. |
| `,` | Vírgula | Separa esse par do próximo. |
| `"idade": 31` | Outro par de chave e valor | Associa o nome `"idade"` ao número `31`. |
| `}` | Fechamento do objeto | Encerra o objeto. |

**Chave tem dois usos em português:** `"nome"` é a chave da informação; `{` e `}` são os sinais chamados chaves. O texto `"Lia"` é o valor, não a chave da informação.

Use um objeto para representar informações nomeadas, como os dados de uma pessoa. Quem recebe os dados deve buscar pelo nome: trocar a ordem de `"nome"` e `"idade"` não muda essas associações.

## Array: encontrar um valor pela posição

Um array reúne valores numa sequência. Cada valor é um **elemento**. Use um array para representar uma lista, como os cargos de uma pessoa:

```json
["leitora", "revisora"]
```

`[` abre a lista; `]` fecha a lista; a vírgula separa os dois elementos. Aqui não há nomes antes dos valores. A ordem é significativa: trocar os elementos muda qual aparece primeiro.

Em JavaScript, as posições são identificadas por um [[glossario/indice|índice]] que começa em zero: `"leitora"` está no índice `0`; `"revisora"`, no índice `1`.

JSON permite misturar tipos no mesmo array, como `["Lia", 31, true, null]`. Para representar os dados de uma pessoa, um objeto costuma deixar mais claro o que cada valor significa. Os valores `{}` e `[]` também são válidos: representam um objeto vazio e um array vazio.

## Aninhamento: valores dentro de outros valores

[[glossario/aninhamento|Aninhamento]] é colocar uma estrutura dentro de outra. Em JSON, o valor de um campo pode ser outro objeto ou um array:

```json
{
  "nome": "Lia",
  "idade": 31,
  "altura": 1.72,
  "ativa": true,
  "planoPago": false,
  "dataCancelamento": null,
  "cargos": ["leitora", "revisora"],
  "endereco": {
    "cidade": "Olinda",
    "estado": "PE"
  }
}
```

O objeto de fora descreve a pessoa. O valor de `"cargos"` é um array com dois textos. O valor de `"endereco"` é um objeto com dois campos. A chave `"cidade"` pertence ao objeto do endereço.

Use aninhamento para agrupar informações relacionadas, como cidade e estado dentro de endereço. É como colocar um formulário menor dentro da encomenda da pessoa. A analogia termina aí: os limites em JSON são definidos pelos sinais de abertura e fechamento, não por recipientes físicos. A [[programacao/protocolos-da-web/modulo-6/02-aninhamento-e-estruturas-de-dados-complexas|aula 6.2]] vai aprofundar essas combinações.

## Regras de escrita: onde o JSON é mais rígido

### Aspas e comentários

Um objeto escrito num programa JavaScript pode aceitar formas que o JSON não aceita. Compare estes textos, apresentados como candidatos a JSON:

| Texto inválido como JSON | Texto corrigido | Motivo |
| --- | --- | --- |
| `{nome: "Bia"}` | `{"nome": "Bia"}` | A chave precisa de aspas duplas. |
| `{"nome": 'Bia'}` | `{"nome": "Bia"}` | O texto precisa de aspas duplas. |
| `{"ativa": True}` | `{"ativa": true}` | Booleanos são escritos em minúsculas. |
| `{"fim": NULL}` | `{"fim": null}` | `null` também é escrito em minúsculas. |

JSON não aceita comentários: anotações como `// explicação` e `/* explicação */` não podem fazer parte do documento. Se precisar explicar um campo, escreva a explicação na documentação que acompanha os dados.

### Trailing comma: a vírgula depois do último item

[[glossario/trailing-comma|Trailing comma]] é o nome inglês para uma vírgula colocada depois do último item. Ela é aceita em diversas construções do JavaScript; **JSON exige que a vírgula fique entre dois itens**.

| Texto inválido como JSON | Texto corrigido |
| --- | --- |
| `{"idade": 31,}` | `{"idade": 31}` |
| `[10, 20,]` | `[10, 20]` |

Quando aparecer um erro com esse nome, procure uma vírgula imediatamente antes de `}` ou `]`. No objeto, ela separa pares; no array, separa elementos. [MDN, trailing commas](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Trailing_commas)

### Números: zero inicial e parte decimal

| Texto inválido como JSON | Texto corrigido | Motivo |
| --- | --- | --- |
| `012` | `12` | A parte inteira com vários dígitos não pode começar por zero. |
| `.5` | `0.5` | Precisa haver parte inteira antes do ponto. |
| `5.` | `5.0` | Precisa haver dígito depois do ponto. |

O próprio `0` é válido, assim como `0.5` e números negativos como `-12`. Se precisar preservar zeros de um código, use uma string, como `"012"`.

Espaços e quebras de linha entre as partes permitem organizar o documento. Por isso, `{"idade":31}` e `{ "idade": 31 }` representam os mesmos dados. Dentro de uma string, os espaços fazem parte do texto: `"Lia"` e `" Lia "` são diferentes.

## Parsing: como o programa reconhece essa estrutura

[[glossario/parse|Fazer o parse]], ou *parsing*, é ler o texto e identificar sua estrutura. O **parser**, também chamado analisador sintático, é a parte do programa que faz isso. Para JSON, ele reconhece objetos, arrays e os demais valores.

Ao receber `{"idade":31}`, um parser consegue reconhecer o objeto, a chave e o número. Ao receber `{"idade":31,}`, um parser estrito de JSON rejeita o texto por causa da vírgula final. Use o parser da linguagem para ler dados recebidos; o simples fato de um texto parecer JSON não garante que ele seja válido.

As regras dão uma base comum aos programas que trocam dados. Na aula 6.3 veremos como transformar valores do programa em texto JSON e ler esse texto de volta.

> [!info]- Todo JSON precisa começar com objeto ou array?
> A especificação atual permite qualquer um dos seis tipos como valor completo de um documento. Assim, `"pronto"`, `42`, `true` e `null` também podem ser documentos JSON válidos. Uma API pode exigir especificamente um objeto ou array pelo acordo dela.
>
> A mesma especificação recomenda nomes únicos dentro de cada objeto. Evite `{"nome":"Lia","nome":"Bia"}`: programas diferentes podem lidar de formas diferentes com nomes repetidos. A sintaxe comum facilita a troca, mas também é preciso combinar como representar os dados. [RFC 8259, seções 2 e 4](https://www.rfc-editor.org/rfc/rfc8259.html#section-2)

## Treine

Tente responder antes de abrir a resposta, logo abaixo de cada pergunta.

> [!question] 1. Que tipos chegaram?
> Identifique o tipo de cada valor deste objeto. O campo `"pago"` contém um booleano?
>
> ```json
> {
>   "quantidade": 3,
>   "codigo": "003",
>   "pago": "false",
>   "entregue": false,
>   "observacao": null
> }
> ```
>
> > [!success]- Resposta
> > `"quantidade"` contém número; `"codigo"`, texto; `"pago"`, texto; `"entregue"`, booleano; `"observacao"`, null. Em `"pago"`, as aspas fazem de `"false"` uma string. Para representar falso como booleano, seria `"pago": false`.

> [!question] 2. Corrija o documento
> O texto abaixo deve ser JSON com um nome, um preço numérico e uma lista de cores. Corrija a escrita sem mudar essas informações.
>
> ```text
> {
>   nome: 'Caderno',
>   "preco": .5,
>   "cores": ["azul", "verde",],
> }
> ```
>
> > [!success]- Resposta
> > A chave e o texto precisam de aspas duplas; o decimal precisa do zero; as duas vírgulas finais devem sair.
> >
> > ```json
> > {
> >   "nome": "Caderno",
> >   "preco": 0.5,
> >   "cores": ["azul", "verde"]
> > }
> > ```

> [!question] 3. Represente uma entrega
> Escreva um objeto JSON para uma entrega: código textual `008`, confirmação falsa, lista de itens com `livro` e `caneta`, e endereço com cidade `Natal`. Inclua o campo `"dataEntrega"` com valor nulo, conforme o acordo dessa aplicação para uma entrega ainda sem data.
>
> > [!success]- Resposta
> > Uma possibilidade:
> >
> > ```json
> > {
> >   "codigo": "008",
> >   "confirmada": false,
> >   "itens": ["livro", "caneta"],
> >   "endereco": {
> >     "cidade": "Natal"
> >   },
> >   "dataEntrega": null
> > }
> > ```
> > O código é texto para preservar os zeros. Os itens estão num array; o endereço está num objeto. `null` mantém explícito que o campo foi enviado sem uma data.

## De onde vêm as palavras

As origens estão nas entradas de [[glossario/json|JSON]], [[glossario/null|null]], [[glossario/trailing-comma|trailing comma]], [[glossario/aninhamento|aninhamento]] e [[glossario/parse|parse]]. Os nomes ingleses dos tipos significam texto (`string`), número (`number`), booleano (`boolean`), nulo (`null`), objeto (`object`) e lista ordenada (`array`).

> [!tip] Para guardar
> JSON representa dados com seis tipos. Objetos associam nomes a valores; arrays guardam valores em ordem. Use aspas duplas nas chaves e nos textos, minúsculas em `true`, `false` e `null`, ponto nos decimais e vírgulas somente entre itens. Comentários ficam fora do documento.

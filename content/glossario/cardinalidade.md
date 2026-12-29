---
title: Cardinalidade
---

> [!abstract] Definição
> **Quantas coisas de um lado se ligam a quantas do outro.** Os casos mais citados são um para um, um para muitos e muitos para muitos.

| Nome | Exemplo |
| --- | --- |
| Um para um | Um pedido tem um endereço de entrega. |
| Um para muitos | Um pedido tem vários itens, e cada item é de um pedido só. |
| Muitos para muitos | Um aluno faz vários cursos, e cada curso tem vários alunos. |

O termo é comum em [[glossario/banco-de-dados|bancos de dados]], onde descreve a ligação entre os registros de duas tabelas. Em [[glossario/json|JSON]], um para um costuma virar um [[glossario/objeto|objeto]] dentro de outro, e um para muitos, um [[glossario/array|array]] de objetos. Quem define a contagem são as regras da aplicação. Ver a aula [[programacao/protocolos-da-web/modulo-6/02-aninhamento-e-estruturas-de-dados-complexas|6.2 Aninhamento e estruturas de dados complexas]].

## De onde vem a palavra

De *cardinal*, do latim *cardinālis*, formado de *cardō*, "dobradiça de porta". A porta gira em torno da dobradiça, e *cardinālis* passou a significar aquilo de que o resto depende: "principal". Daí os pontos **cardeais**. Os números **cardinais** são os que dizem quantos há: um, dois, três. É desse sentido de quantidade que vem o uso em bancos de dados.

Fontes: Wiktionary: [cardinality](https://en.wiktionary.org/wiki/cardinality), [cardinal](https://en.wiktionary.org/wiki/cardinal), [cardinalis](https://en.wiktionary.org/wiki/cardinalis) · Wikipedia: [Cardinality (data modeling)](https://en.wikipedia.org/wiki/Cardinality_(data_modeling))

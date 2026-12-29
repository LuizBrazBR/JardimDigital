---
title: Aninhamento
---

> [!abstract] Definição
> **Aninhamento é colocar uma estrutura dentro de outra.** Em JSON, um objeto ou array pode conter outros objetos ou arrays como valores.

Em `{"endereco": {"cidade": "Natal"}}`, o objeto com a cidade está dentro do objeto de fora, como valor de `"endereco"`. Use essa organização para agrupar dados relacionados. Também se fala em aninhamento de laços quando um laço fica dentro de outro. Cada estrutura aberta dentro de outra soma um nível; com mais de três ou quatro, os dados costumam ficar difíceis de ler. Ver as aulas [[programacao/protocolos-da-web/modulo-6/01-a-sintaxe-do-json-tipos-objetos-e-arrays|6.1 A sintaxe do JSON: tipos, objetos e arrays]] e [[programacao/protocolos-da-web/modulo-6/02-aninhamento-e-estruturas-de-dados-complexas|6.2 Aninhamento e estruturas de dados complexas]].

## De onde vem a palavra

De *aninhar*, formado por *a-* + *ninho* + *-ar*, com o sentido de “meter em ninho”. Na programação, a imagem é a de algo abrigado dentro de outra estrutura. O termo inglês correspondente é *nesting*.

Fontes: [Wikcionário: aninhar](https://pt.wiktionary.org/wiki/aninhar) · [RFC 8259, objetos e arrays](https://www.rfc-editor.org/rfc/rfc8259.html#section-4)

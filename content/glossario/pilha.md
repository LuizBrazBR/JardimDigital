---
title: Pilha (stack)
---

> [!abstract] Definição
> **Uma lista em que o último a entrar é o primeiro a sair.** Só se põe e só se tira do topo, como numa pilha de pratos.

```js
let pilha = [];

pilha.push("prato 1");
pilha.push("prato 2");

console.log(pilha.pop()); // prato 2: o último que entrou
```

Um programa que lê [[glossario/json|JSON]] pode usar uma pilha para lembrar quais `{` e `[` ainda estão abertos: o último que abriu é o primeiro que fecha. O próprio JavaScript usa uma, a *call stack*, "pilha de chamadas", para saber para onde voltar quando uma [[glossario/funcao|função]] termina. Se ela passa do espaço reservado, acontece o erro chamado *stack overflow*, "estouro de pilha".

Ver as aulas [[programacao/logica-de-programacao/modulo-6/02-mexendo-no-array-adicionar-remover-e-o-tamanho|6.2 de lógica, sobre push e pop]], e [[programacao/protocolos-da-web/modulo-6/02-aninhamento-e-estruturas-de-dados-complexas|6.2 Aninhamento e estruturas de dados complexas]].

## De onde vem a palavra

*Pilha* vem do latim *pīla*, "pilar, coluna". Coisas empilhadas formam uma coluna. A pilha elétrica tem o mesmo nome por influência do francês *pile*.

O inglês *stack* vem do nórdico antigo *stakkr*, "monte de feno, pilha".

Fontes: Wiktionary: [pilha](https://en.wiktionary.org/wiki/pilha), [pila](https://en.wiktionary.org/wiki/pila), [stack](https://en.wiktionary.org/wiki/stack) · MDN: [Call stack](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack)

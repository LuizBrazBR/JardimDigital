---
title: Validação
---

> [!abstract] Definição
> **Verificação de que um dado atende aos requisitos definidos pela aplicação.**

Um servidor pode ler `{"quantidade":0}` como JSON e retornar `422` porque o pedido exige pelo menos uma unidade. Ver a aula [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4.4 4xx: o erro é do cliente]].

## De onde vem a palavra

*Validação* é o ato de validar. *Validar* vem do latim *validare*, no sentido de dar validade. Na programação, validar dados é conferir se podem ser aceitos segundo as regras do sistema.

Fontes: [Priberam, validar](https://dicionario.priberam.org/validar) · [RFC 9110, 422](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.21)

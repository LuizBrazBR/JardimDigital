---
title: Token
---

> [!abstract] Definição
> **Valor que um cliente apresenta para provar uma identidade ou permissão**, como no cabeçalho `Authorization: Bearer ...`.

Um token pode ser um identificador aleatório que o servidor procura num armazenamento ou conter informações assinadas, como um [[glossario/jwt|JWT]]. O cliente guarda e reenvia o token; a aplicação decide como validá-lo. Um token não é necessariamente criptografado nem precisa ser guardado num banco. Ver a aula [[programacao/protocolos-da-web/modulo-2/03-http-nao-tem-memoria-stateless|2.3 HTTP não tem memória: o que significa ser stateless]].

Um **token de acesso** é o token que o cliente apresenta à API para usar um recurso protegido. No OAuth 2.0, um **refresh token** (token de renovação) é um segundo token que o cliente pode usar para pedir um novo token de acesso ao serviço que os emite. Ver o exemplo de validade na [[programacao/protocolos-da-web/modulo-4/05-5xx-e-a-escolha-do-status-certo|aula 4.5]]. [RFC 6749 — Tokens de acesso e de renovação](https://www.rfc-editor.org/rfc/rfc6749.html#section-1.4)

## De onde vem a palavra

Do inglês antigo *tācn*, "sinal, símbolo", parente do alemão *Zeichen*, "sinal". Em inglês, *token* ficou para "sinal", "ficha" e "prova de algo", como a ficha de metrô. Em redes, é o valor que serve de prova de que você tem permissão.

Fontes: Wiktionary: [token](https://en.wiktionary.org/wiki/token)

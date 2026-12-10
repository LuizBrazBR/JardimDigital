---
title: Token
---

> [!abstract] Definição
> **Valor que um cliente apresenta para provar uma identidade ou permissão**, como no cabeçalho `Authorization: Bearer ...`.

Um token pode ser um identificador aleatório que o servidor procura num armazenamento ou conter informações assinadas, como um [[glossario/jwt|JWT]]. O cliente guarda e reenvia o token; a aplicação decide como validá-lo. Um token não é necessariamente criptografado nem precisa ser guardado num banco. Ver a aula [[programacao/protocolos-da-web/modulo-2/03-http-nao-tem-memoria-stateless|2.3 HTTP não tem memória: o que significa ser stateless]].

Um **token de acesso** é o token que o cliente apresenta à API para usar um recurso protegido. No OAuth 2.0, um **refresh token** (token de renovação) é um segundo token que o cliente pode usar para pedir um novo token de acesso ao serviço que os emite. Ver o exemplo de validade na [[programacao/protocolos-da-web/modulo-4/05-5xx-e-a-escolha-do-status-certo|aula 4.5]]. [RFC 6749 — Tokens de acesso e de renovação](https://www.rfc-editor.org/rfc/rfc6749.html#section-1.4)

O cliente apresenta o token de acesso em consultas à API. Quando precisa de outro, pode apresentar o token de renovação ao serviço emissor. **Isso permite continuar usando a aplicação sem fazer login toda vez que o token de acesso vence:** o aplicativo pede outro automaticamente. O token de renovação também pode expirar ou ser revogado, isto é, invalidado pelo serviço. Nesse caso, pode ser necessário fazer login novamente.

Na [[glossario/rotacao-de-token|rotação]], o serviço emite um novo token de renovação e invalida o anterior; o cliente substitui o valor antigo pelo novo. Por exemplo: usa `renovacao-1` uma vez e guarda `renovacao-2` para a próxima renovação. Essa troca também acontece sem pedir outro login. *Refresh*, em inglês, significa renovar ou atualizar. Ver o processo completo na [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|aula 5.4]]. [RFC 6749, renovação](https://www.rfc-editor.org/rfc/rfc6749.html#section-6) · [RFC 9700, rotação](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2)

Ter dois tokens não garante que apenas um será roubado. Se ambos ficam num armazenamento que o invasor consegue ler, ambos podem vazar. A separação ajuda quando limita a exposição: o token de acesso acompanha as consultas à API; o refresh token vai somente ao serviço emissor para renovar. Se alguém consegue copiar e usar também o refresh token, o prazo curto do acesso, sozinho, não impede novos acessos. [RFC 6749, papéis dos tokens](https://www.rfc-editor.org/rfc/rfc6749.html#section-1.5)

Uma assinatura permite detectar alterações no conteúdo de um token, mas uma cópia intacta continua com a assinatura válida. O serviço ainda precisa verificar validade, permissões e demais restrições. Ver [[glossario/jwt|JWT]].

## De onde vem a palavra

Do inglês antigo *tācn*, "sinal, símbolo", parente do alemão *Zeichen*, "sinal". Em inglês, *token* ficou para "sinal", "ficha" e "prova de algo", como a ficha de metrô. Em redes, é o valor que serve de prova de que você tem permissão.

Fontes: Wiktionary: [token](https://en.wiktionary.org/wiki/token)

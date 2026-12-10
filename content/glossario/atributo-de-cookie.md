---
title: Atributo de cookie
---

> [!abstract] Definição
> **Instrução em Set-Cookie que determina condições de acesso, validade ou envio de um cookie.** Aparece depois do par nome e valor, separada por ponto e vírgula.

Em `Set-Cookie: sessao=abc; HttpOnly; Secure; Path=/`, `sessao=abc` é o par nome e valor; os demais trechos são atributos. `HttpOnly` limita o acesso por JavaScript, `Secure` exige transporte seguro e `Path` determina o caminho. `Domain` determina o domínio, `Max-Age` uma duração, `Expires` uma data de vencimento e `SameSite` regras de envio conforme o site. Ver a aula [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|5.5 Cookies, sessão e uma introdução a CORS]].

## De onde vem a palavra

O inglês *attribute* vem do latim *attributum*, algo atribuído a alguém ou alguma coisa. No protocolo, designa uma condição atribuída ao cookie. Os nomes descrevem suas funções em inglês: *HTTP only*, “somente HTTP”; *secure*, “seguro”; *same site*, “mesmo site”; *maximum age*, “idade máxima”; *expires*, “expira”; *path*, “caminho”; *domain*, “domínio”. São nomes de instruções padronizadas.

Fontes: [Wiktionary, attribute](https://en.wiktionary.org/wiki/attribute#English) · [MDN, atributos de Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#attributes)

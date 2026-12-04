---
title: UTF-8
---

> [!abstract] Definição
> **Forma de representar texto Unicode usando sequências de um a quatro bytes.** O `c` e o `h` de `chá` usam um byte cada, e o `á` usa dois.

UTF-8 permite que os dois lados de uma troca concordem sobre como transformar texto em bytes e como recuperar o texto. É a codificação exigida para JSON trocado entre sistemas fora de um ambiente fechado. Ver a aula [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|5.1 Headers: o que são e para que servem]].

## De onde vem a palavra

UTF é a sigla de *Unicode Transformation Format*, “formato de transformação do Unicode”. O 8 indica que as unidades da codificação têm oito bits, o tamanho de um byte.

Fontes: [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html#section-8.1) · [Consórcio Unicode, FAQ sobre UTF](https://www.unicode.org/faq/utf_bom.html)

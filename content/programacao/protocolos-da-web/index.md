---
title: Protocolos da Web
cssclasses:
  - sem-listagem
---

Resumos das aulas do curso de Protocolos da Web, a trilha que veio depois da [[programacao/logica-de-programacao/index|Lógica de Programação]] no caminho para o back-end. O curso é sobre como os programas conversam pela internet: o HTTP, os seus pedidos e respostas, os formatos de dados e o desenho de uma API. Os resumos estão divididos em módulos, como no curso.

## [[programacao/protocolos-da-web/modulo-1/index|Módulo 1 – Como a web funciona: cliente e servidor]]

1. [[programacao/protocolos-da-web/modulo-1/01-cliente-e-servidor-o-modelo-por-tras-da-web|Cliente e servidor: o modelo por trás da web]]
2. [[programacao/protocolos-da-web/modulo-1/02-o-que-acontece-quando-voce-digita-uma-url-e-aperta-enter|O que acontece quando você digita uma URL e aperta Enter]]
3. [[programacao/protocolos-da-web/modulo-1/03-o-papel-do-navegador-e-do-servidor|O papel do navegador e do servidor]]
4. [[programacao/protocolos-da-web/modulo-1/04-enderecos-na-internet-ip-dns-e-porta|Endereços na internet: IP, DNS e porta]]
5. [[programacao/protocolos-da-web/modulo-1/05-o-que-e-um-back-end-e-o-que-ele-faz|O que é um back-end e o que ele faz]]

## [[programacao/protocolos-da-web/modulo-2/index|Módulo 2 – HTTP por dentro]]

1. [[programacao/protocolos-da-web/modulo-2/01-a-anatomia-de-uma-requisicao-http|A anatomia de uma requisição HTTP]]
2. [[programacao/protocolos-da-web/modulo-2/02-a-anatomia-de-uma-resposta-http|A anatomia de uma resposta HTTP]]
3. [[programacao/protocolos-da-web/modulo-2/03-http-nao-tem-memoria-stateless|HTTP não tem memória: o que significa ser stateless]]
4. [[programacao/protocolos-da-web/modulo-2/04-as-versoes-do-http-1-1-2-e-3|As versões do HTTP: 1.1, 2 e 3]]
5. [[programacao/protocolos-da-web/modulo-2/05-http-vs-https-por-que-o-tls-importa|HTTP vs HTTPS: por que o TLS importa]]

## [[programacao/protocolos-da-web/modulo-3/index|Módulo 3 – Métodos HTTP]]

1. [[programacao/protocolos-da-web/modulo-3/01-get-o-metodo-para-ler-dados|GET: o método para ler dados]]
2. [[programacao/protocolos-da-web/modulo-3/02-post-o-metodo-para-criar-recursos|POST: o método para criar recursos]]
3. [[programacao/protocolos-da-web/modulo-3/03-put-e-patch-atualizacao-total-e-parcial|PUT e PATCH: atualização total e parcial]]
4. [[programacao/protocolos-da-web/modulo-3/04-delete-head-e-options-remover-e-consultar|DELETE, HEAD e OPTIONS: remover e consultar]]
5. [[programacao/protocolos-da-web/modulo-3/05-metodos-seguros-idempotentes-e-erros-comuns-de-semantica|Métodos seguros, idempotentes e erros comuns de semântica]]

## [[programacao/protocolos-da-web/modulo-4/index|Módulo 4 – Status codes]]

1. [[programacao/protocolos-da-web/modulo-4/01-as-classes-de-status-code-1xx-a-5xx|As classes de status code: 1xx a 5xx]]
2. [[programacao/protocolos-da-web/modulo-4/02-2xx-a-requisicao-deu-certo|2xx: a requisição deu certo]]
3. [[programacao/protocolos-da-web/modulo-4/03-3xx-redirecionamentos|3xx: redirecionamentos]]
4. [[programacao/protocolos-da-web/modulo-4/04-4xx-o-erro-e-do-cliente|4xx: o erro é do cliente]]
5. [[programacao/protocolos-da-web/modulo-4/05-5xx-e-a-escolha-do-status-certo|5xx e a escolha do status certo]]

## [[programacao/protocolos-da-web/modulo-5/index|Módulo 5 – Headers, cookies e negociação de conteúdo]]

1. [[programacao/protocolos-da-web/modulo-5/01-headers-o-que-sao-e-para-que-servem|Headers: o que são e para que servem]]
2. [[programacao/protocolos-da-web/modulo-5/02-content-type-e-accept-a-negociacao-de-conteudo|Content-Type e Accept: a negociação de conteúdo]]
3. [[programacao/protocolos-da-web/modulo-5/03-cache-cache-control-etag-e-o-304|Cache: Cache-Control, ETag e o 304]]
4. [[programacao/protocolos-da-web/modulo-5/04-authorization-bearer-e-basic|Authorization: Bearer e Basic]]
5. [[programacao/protocolos-da-web/modulo-5/05-cookies-sessao-e-uma-introducao-a-cors|Cookies, sessão e uma introdução a CORS]]

## [[programacao/protocolos-da-web/modulo-6/index|Módulo 6 – JSON e formatos de dados]]

1. [[programacao/protocolos-da-web/modulo-6/01-a-sintaxe-do-json-tipos-objetos-e-arrays|A sintaxe do JSON: tipos, objetos e arrays]]
2. [[programacao/protocolos-da-web/modulo-6/02-aninhamento-e-estruturas-de-dados-complexas|Aninhamento e estruturas de dados complexas]]
3. Serialização e desserialização: do objeto ao texto e de volta
4. Por que o JSON virou o padrão das APIs
5. Alternativas ao JSON e o papel do Content-Type

## Módulo 7 – REST e design de APIs

1. REST: recursos e os princípios por trás de uma boa API
2. Modelando URLs: recursos, hierarquia e o fim dos verbos
3. CRUD na prática: ação, método, URL e status certos
4. Versionamento, paginação e filtros
5. Erros consistentes e o que faz uma API bem desenhada

# SEO Técnico da Loja — Specification

## Problem Statement

A loja pública da Madeireira Progresso é uma SPA: o `index.html` entregue ao navegador (e ao robô do Google) não contém `<h1>`, não traz o título nem a descrição do produto, e todas as rotas caem no mesmo HTML genérico. Não existe `canonical`, `robots.txt` nem `sitemap.xml`, e as categorias são apenas um filtro em JavaScript na home (`/?categoria=x#catalogo`). Resultado: o Google vê uma única página sem estrutura e não descobre nem distingue os produtos. Sem corrigir isso, nenhum trabalho de conteúdo se converte em tráfego orgânico.

## Goals

- [ ] Cada produto publicado tem uma URL estável com título, descrição, canonical e dados estruturados entregues no HTML inicial (sem depender de JavaScript).
- [ ] O Google recebe `robots.txt` e `sitemap.xml` válidos, listando apenas páginas indexáveis.
- [ ] Cada categoria com produtos ativos tem URL própria (`/categoria/<slug>`) com nome, descrição e listagem no HTML inicial.
- [ ] A home declara canonical e Open Graph, e nenhuma página duplicada é indexável.

## Out of Scope

| Feature | Reason |
| --- | --- |
| Dados locais (LocalBusiness, Google Business Profile) | Decisão do cliente em 03/11/2026: focar só SEO on-page nesta rodada. Endereço e telefone continuam provisórios. |
| Redação do conteúdo dos produtos | Responsabilidade da empresa. O sistema oferece o campo e a estrutura, não o texto técnico. |
| Indexação enquanto o produto não for orçável | Decisão do cliente: `noindex` até o produto ficar disponível. |
| Link building, mídia paga, Google Merchant Center | Fora do escopo técnico do site. |
| Blog / artigos | Não solicitado. |
| Migração da SPA para um framework SSR | Fora de escopo: o SSR é feito com injeção no HTML existente, mantendo a arquitetura. |
| Alterar `madeireiraprogresso.com.br` | Pertença de terceiros; não se toca. |

---

## Assumptions & Open Questions

| Assumption / decision | Chosen default | Rationale | Confirmed? |
| --- | --- | --- | --- |
| Origem canônica | `https://madeireiraprogresso.com` | Único domínio da Vercel com loja publicada. | y |
| Produto indexável | Somente quando `available === true` (ativo, categoria ativa, com unidade, estoque ≠ 0 e status ≠ unavailable) | Produto sem preço/unidade não permite ação ao visitante; indexar prejudica o domínio. | y |
| Produto sem descrição | Ainda indexável se vendável, mas com `description` limitada a um texto derivado do nome + categoria, sem repetição entre produtos | Evita página vazia sem bloquear a venda. | n (assumido) |
| Categoria indexável | Somente com ≥ 1 produto ativo | Categoria vazia é página rasa. | n (assumido) |
| Slug do produto | Reaproveita o slug que o cliente já gera (`nome` sem acento); o `id` continua obrigatório para resolução | Links antigos continuam válidos; slug não determina unicidade. | n (assumido) |
| Fonte do título SEO | Reaproveita `name` + `reference` do produto; não cria campo novo de título | O painel já tem os campos; criar campo novo exigiria migration e retrabalho. | n (assumido) |
| Open Graph com imagem | Usa a imagem principal do produto (`uploads/...`), absolutizada para `https://madeireiraprogresso.com` | Sem URL absoluta o WhatsApp não exibe a prévia. | n (assumido) |
| Sitemap dinâmico | Gerado no servidor a partir do banco, com `lastmod` da data de atualização do produto | Sempre reflete o estado real, sem build separado. | n (assumido) |
| Não indexar busca `?q=` | Resultado de busca e filtros com query string recebem `noindex, follow` | Evita páginas duplicadas e infinitas. | n (assumido) |
| Painel admin | Continua `noindex, nofollow` | Já está assim; sem mudança. | y |
| Receber conteúdo | A empresa preenche descrição, especificações e dimensões pelo painel; o importador CSV já aceita `description` | Caminho existente, sem desenvolvimento novo. | y |

**Open questions:** none — all resolved or logged above.

---

## User Stories

### P1: HTML indexável por produto ⭐ MVP

**User Story**: As the dono da loja, I want cada produto a ter uma página que o Google leia sem executar JavaScript, so that os produtos apareçam nas buscas.

**Why P1**: Sem isso, o Google indexa apenas um HTML vazio. É a base de todo o resto.

**Acceptance Criteria**:

1. WHEN o Googlebot (ou qualquer cliente) pede `/produto/<id>/<slug>` de um produto visível THEN the server SHALL responder 200 com `<title>`, `<meta name="description">`, `<link rel="canonical">` e um `<h1>` com o nome do produto presentes no HTML inicial. <!-- event-driven: SEO-01 -->
2. WHILE o produto é vendável (`available === true`) THEN the server SHALL emitir `<meta name="robots" content="index,follow">` e incluir a página no sitemap. <!-- state-driven: SEO-02 -->
3. IF o produto não é vendável THEN the server SHALL emitir `<meta name="robots" content="noindex,follow">` e excluir a página do sitemap. <!-- unwanted-behavior: SEO-03 -->
4. IF o `id` do produto não existe ou não está visível THEN the server SHALL responder 404 com página de erro que traz `noindex`. <!-- unwanted-behavior: SEO-04 -->
5. WHEN um produto vendável é servido THEN the server SHALL emitir JSON-LD `Product` com `name`, `sku`, `image`, `url` e `offers` apenas quando houver preço, sem inventar valor quando `price` é nulo. <!-- event-driven: SEO-05 -->
6. WHEN um produto é servido THEN the server SHALL emitir JSON-LD `BreadcrumbList` com Início › Categoria › Produto, usando URLs absolutas. <!-- event-driven: SEO-06 -->
7. The server SHALL aceitar qualquer slug no segmento final de `/produto/<id>/<slug>` e responder 200, preservando links antigos. <!-- ubiquitous: SEO-07 -->

**Independent Test**: `curl https://madeireiraprogresso.com/produto/11/aduela-porta-mandioqueiro-13cm-desmontada` sem executar JS e conferir title, canonical, h1 e robots no HTML bruto.

---

### P1: URLs de categoria

**User Story**: As the dono da loja, I want uma página por categoria de material, so that o Google entenda a estrutura do catálogo e eu ranqueie por termo de categoria.

**Why P1**: Categorias são os termos de busca com maior volume ("aduelas", "alisares"). Hoje não existem como página.

**Acceptance Criteria**:

1. WHEN o cliente pede `/categoria/<slug>` de uma categoria ativa com ao menos um produto ativo THEN the server SHALL responder 200 com `<h1>` do nome da categoria e a lista dos produtos ativos no HTML inicial. <!-- event-driven: SEO-08 -->
2. IF a categoria não existe, está inativa ou não tem produto ativo THEN the server SHALL responder 404 com `noindex`. <!-- unwanted-behavior: SEO-09 -->
3. WHEN uma categoria é servida THEN the server SHALL emitir `<link rel="canonical">` apontando para `/categoria/<slug>` e JSON-LD `BreadcrumbList` Início › Categoria. <!-- event-driven: SEO-10 -->
4. WHEN a listagem da home renderiza categorias THEN the storefront SHALL linkar para `/categoria/<slug>` em vez de `/?categoria=<id>#catalogo`. <!-- event-driven: SEO-11 -->
5. WHEN o cliente acessa `/?categoria=<id>#catalogo` THEN the server SHALL responder 301 para `/categoria/<slug>` quando a categoria existir. <!-- event-driven: SEO-12 -->

---

### P1: robots.txt e sitemap.xml

**User Story**: As the dono da loja, I want declarar o que o Google pode ler e listar minhas páginas, so that a indexação seja completa e sem duplicidade.

**Why P1**: Sem sitemap o Google descobre pouco; sem robots ele rastreia o que não deve.

**Acceptance Criteria**:

1. WHEN o cliente pede `/robots.txt` THEN the server SHALL responder 200 com `Content-Type: text/plain`, permitindo `/` e bloqueando `/admin/` e `/api/`. <!-- event-driven: SEO-13 -->
2. WHEN o cliente pede `/robots.txt` THEN the response SHALL conter a linha `Sitemap: https://madeireiraprogresso.com/sitemap.xml`. <!-- event-driven: SEO-14 -->
3. WHEN o cliente pede `/sitemap.xml` THEN the server SHALL responder 200 com XML válido contendo home, cada categoria indexável e cada produto vendável, com URL absoluta. <!-- event-driven: SEO-16 -->
4. WHILE um produto não é vendável THEN the sitemap SHALL omitir sua URL. <!-- state-driven: SEO-17 -->
5. IF o cliente pedir `/robots.txt` no host do admin THEN the server SHALL responder `Disallow: /`. <!-- unwanted-behavior: SEO-15 -->

---

### P1: Canonical, Open Graph e noindex de filtros

**User Story**: As the dono da loja, I want que cada URL declare sua versão oficial e apareça bem ao ser compartilhada, so that não haja conteúdo duplicado e o link renda clique.

**Why P1**: Duplicidade dilui ranking; prévia no WhatsApp aumenta clique.

**Acceptance Criteria**:

1. WHEN a home é servida THEN the HTML inicial SHALL conter `<link rel="canonical" href="https://madeireiraprogresso.com/">`. <!-- event-driven: SEO-18 -->
2. WHEN qualquer página pública é servida THEN the HTML inicial SHALL conter `og:title`, `og:description`, `og:image` com URL absoluta, `og:type`, `og:url` e `og:locale` = `pt_BR`. <!-- event-driven: SEO-19 -->
3. IF a URL contém parâmetro de busca ou filtro THEN the server SHALL emitir `<meta name="robots" content="noindex,follow">`. <!-- unwanted-behavior: SEO-20 -->
4. WHEN um produto tem imagem THEN `og:image` SHALL ser a URL absoluta dessa imagem; IF não tiver THEN `og:image` SHALL ser a imagem institucional configurada. <!-- complex: SEO-21 -->
5. WHEN a listagem de produtos é renderizada no HTML inicial THEN SHALL existir exatamente um `<h1>` na página. <!-- ubiquitous: SEO-22 -->

---

### P2: Orientação de conteúdo no painel

**User Story**: As the operador do painel, I want ver quais produtos estão sem conteúdo e sem unidade, so that eu saiba o que preencher para o SEO funcionar.

**Why P2**: Técnica pronta não rankeia sem conteúdo. O painel precisa sinalizar a pendência.

**Acceptance Criteria**:

1. WHEN o operador abre a lista de produtos no painel THEN a interface SHALL indicar, por produto, se falta descrição, especificação ou unidade. <!-- event-driven: SEO-23 -->
2. WHEN o operador abre a lista de produtos THEN a interface SHALL mostrar quantos produtos estão indexáveis no SEO. <!-- event-driven: SEO-24 -->

---

## Edge Cases

- IF o nome do produto contém caracteres reservados de HTML ou aspas THEN o server SHALL escapar todo valor inserido no HTML. <!-- always-on -->
- IF o banco estiver temporariamente ilegível na geração do sitemap THEN o server SHALL responder 503 em vez de um sitemap vazio. <!-- failure -->
- WHEN o catálogo não tem nenhum produto ativo THEN o sitemap SHALL conter home e ser XML válido. <!-- boundary -->
- IF dois produtos gerarem o mesmo slug THEN o server SHALL resolver pelo `id` e não colidir. <!-- boundary -->

---

## Requirement Traceability

| Requirement ID | Story | Phase | Status |
| --- | --- | --- | --- |
| SEO-01 | P1: Produto | Design | Pending |
| SEO-02 | P1: Produto | Design | Pending |
| SEO-03 | P1: Produto | Design | Pending |
| SEO-04 | P1: Produto | Design | Pending |
| SEO-05 | P1: Produto | Design | Pending |
| SEO-06 | P1: Produto | Design | Pending |
| SEO-07 | P1: Produto | Design | Pending |
| SEO-08 | P1: Categoria | Design | Pending |
| SEO-09 | P1: Categoria | Design | Pending |
| SEO-10 | P1: Categoria | Design | Pending |
| SEO-11 | P1: Categoria | Design | Pending |
| SEO-12 | P1: Categoria | Design | Pending |
| SEO-13 | P1: robots/sitemap | Design | Pending |
| SEO-14 | P1: robots/sitemap | Design | Pending |
| SEO-15 | P1: robots/sitemap | Design | Pending |
| SEO-16 | P1: robots/sitemap | Design | Pending |
| SEO-17 | P1: robots/sitemap | Design | Pending |
| SEO-18 | P1: Meta | Design | Pending |
| SEO-19 | P1: Meta | Design | Pending |
| SEO-20 | P1: Meta | Design | Pending |
| SEO-21 | P1: Meta | Design | Pending |
| SEO-22 | P1: Meta | Design | Pending |
| SEO-23 | P2: Painel | - | Pending |
| SEO-24 | P2: Painel | - | Pending |

**Coverage:** 24 total, 0 mapped to tasks, 24 unmapped ⚠️ (tasks.md not created yet)

---

## Success Criteria

- [ ] HTML bruto de uma página de produto contém `<h1>`, title, canonical e JSON-LD sem executar JavaScript.
- [ ] `sitemap.xml` é aceito pelo Search Console sem erro (`npm test` cobre o XML).
- [ ] Nenhuma URL de filtro ou busca é indexável.
- [ ] Nenhum produto não vendável aparece no sitemap.
- [ ] Serve de base para a empresa preencher conteúdo pelo painel e então solicitar indexação.

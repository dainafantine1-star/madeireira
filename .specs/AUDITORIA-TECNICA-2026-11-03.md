# Auditoria técnica — 03/11/2026

Escopo: suíte de testes, separação de responsabilidades, autoridade de preço, idempotência e concorrência. Feita no commit `93332c1`, com o código publicado em produção.

## 1. Testes unitários

`npm test` → **46 testes, 45 passam, 0 falham, 1 pulado**. O pulado é a importação do catálogo, que exige um runtime Python em `.cache/catalog-python/runtime/python.exe` (`test/catalog-import.test.js:17`) — não é falha, é ambiente.

Cobertura real por área: autenticação/CSRF/expiração/revogação, catálogo e estoque, importação CSV, imagens, orçamento com protocolo, transições comerciais, snapshots, restauração de backup, analytics, banners, conteúdo público hostil, concorrência na nuvem.

`test/cloud-runtime.test.js:103` já cobre o cenário mais difícil: duas requisições simultâneas que geram conflito de ETag e precisam refazer a transação — valida que nenhum pedido se perde e que nenhum protocolo falso é emitido.

**Lacuna:** não há teste automatizado de idempotência com a *mesma* `requestKey` em rajada, nem de mass-assignment de preço. Ambos passaram na verificação manual desta auditoria (abaixo) e deveriam virar teste permanente.

## 2. Separação de responsabilidades

A fronteira principal está correta: **o frontend nunca importa código de servidor** (`js/` e `admin/` não referenciam `server/`), e o servidor não serve os módulos internos (só `css|js|images|assets` e as rotas explícitas, `server/index.js:111`).

Os módulos são pequenos e coesos, um assunto por arquivo: `validation` (sem dependências), `db`, `audit`, `orders`, `products`, `customers`, `commerce`, `management`, `media`, `backup`, `blob-storage`. Nenhum arquivo do servidor passa de ~140 linhas.

**Dois problemas de acoplamento:**

1. **Ciclo de importação `orders ↔ products`** — `server/products.js:3` importa `quantity` de `orders.js`, e `orders.js` é o dono da regra de quantidade. A regra pertence a `validation.js` (que hoje não depende de nada), o que elimina o ciclo.
2. **Servidor importa módulo de browser** — `server/orders.js:6` faz `import '../js/measurement.js'`, um arquivo escrito para rodar no navegador. Funciona hoje porque é IIFE atribuído a global, mas o servidor passa a depender do formato do frontend. O correto é o módulo de medida morar em `server/` (ou em `shared/`) e o navegador consumir a mesma fonte.

`server/index.js` (137 linhas) acumula roteamento, rate limit, CSP, servir arquivos e tratamento de erro. Aceitável hoje; se crescer, extrair o roteador.

## 3. Autoridade de preço — backend decide

**Confirmado: o preço nunca vem do cliente.** Verificado por leitura e por prova adversarial.

- `createQuote` reconstrói cada item com uma lista fechada de campos (`server/orders.js:22`): `id`, `qty`, `lineKey`, `measurement`, `measures`, `specifications`. `price`, `price_cents`, `total`, `subtotal` enviados pelo cliente são **descartados**.
- O preço é lido do banco na consulta dentro da transação (`orders.js:40`) e o total é calculado no servidor (`orders.js:49`).
- O produto precisa estar ativo, não excluído, com unidade definida, status diferente de indisponível e estoque positivo — senão 409.

Provas executadas contra servidor isolado em memória:

| Cenário | Resultado |
| --- | --- |
| Cliente envia `price: 0.01`, `total: 0.01` para produto de R$ 10, qty 2 | gravado **2000 centavos** (R$ 20,00) — valor do cliente ignorado |
| Preço do produto alterado no banco para R$ 25 antes do envio | gravado **2500** — prevalece o banco, não os R$ 10 vistos pelo cliente |
| Metragem forjada (`qty: 999` com medidas de 1 m) | recusado, **400** "A metragem mudou. Refaça o cálculo antes de enviar." |
| Produto sem unidade / indisponível | recusado, **409** |
| Quantidade `-1`, `0`, `1e9`, `"1"`, `null` | todos recusados, **400** |

O padrão é o correto: o front calcula para exibir, o servidor recalcula para gravar.

## 4. Idempotência

Duas camadas, ambas funcionando:

- **Orçamento:** `requestKey` (16–100 caracteres) + `fingerprint` SHA-256 do conteúdo normalizado. Mesma chave e mesmo conteúdo devolve o protocolo existente; mesma chave com conteúdo diferente retorna **409** (`orders.js:36-37`).
- **Eventos de métrica:** `eventKey` com tabela de recibos e janela de deduplicação (`analytics.js:26-33`).

Provas executadas:

| Cenário | Resultado |
| --- | --- |
| Mesma chave, mesmo conteúdo, 2 envios | 1 pedido, **mesmo protocolo** |
| Mesma chave, conteúdo diferente | 409 "A chave já foi usada em outra solicitação.", sem segundo pedido |
| 8 envios simultâneos da mesma chave | **1 pedido**, 1 protocolo |

**Observação:** as operações administrativas (editar produto, mudar estágio) **não** são idempotentes por chave — usam controle otimista por `version`. Reenviar a mesma edição depois de concluída resulta em 409, não em repetição silenciosa. É uma escolha válida, mas o cliente precisa tratar o 409 recarregando.

## 5. Condição de corrida

| Camada | Mecanismo | Situação |
| --- | --- | --- |
| SQLite local | `BEGIN IMMEDIATE` + WAL + `busy_timeout=5000` (`db.js:9,16`) | correto — escritas serializam |
| Nuvem (Vercel) | leitura do Blob + `If-Match` com ETag forte + até 5 tentativas (`cloud-runtime.js:92`) | correto, e testado em `cloud-runtime.test.js:103` |
| Orçamento simultâneo | conflito → reexecuta a transação inteira | nenhum pedido perdido, nenhum protocolo falso |
| Edição de produto | `version` otimista (`products.js:37`) | 2 edições simultâneas: 1 aceita, 1 recusada |
| Falha de persistência | resposta 503, nada é liberado antes de gravar | correto |

**Duas ressalvas reais:**

1. **O orçamento não reserva nem baixa estoque.** Duas pessoas podem enviar orçamento para a última unidade e ambas passam — a validação de estoque é feita, mas não há decremento. Está documentado em `COMERCIAL.md` como decisão de negócio ("a equipe ajusta as quantidades no cadastro"), mas é uma corrida aberta se o volume crescer.
2. **Rate limit na nuvem é por IP e compartilhado no banco**, o que é correto; no servidor standalone é em memória do processo, então múltiplas instâncias não compartilhariam o limite. Hoje roda uma instância.

## Prioridade sugerida

1. Quebrar o ciclo `orders ↔ products` movendo `quantity` para `validation.js` — baixo risco, elimina acoplamento.
2. Mover `js/measurement.js` para fora do `js/` do navegador (ou criar `shared/`) — impede que o servidor dependa do frontend.
3. Transformar as provas desta auditoria em testes permanentes: idempotência em rajada e mass-assignment de preço.
4. Decidir sobre reserva de estoque, se o volume de orçamentos simultâneos crescer.

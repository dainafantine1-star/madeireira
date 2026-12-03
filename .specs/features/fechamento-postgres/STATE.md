# Fechamento da migração Postgres — Estado

## Situação

A migração para Postgres está funcional e verificada. Falta a publicação, que depende de acesso à conta nova da Vercel.

| Área | Estado |
|---|---|
| Banco | Postgres no Supabase, schema `loja` |
| Suíte de testes | **82 passam, 0 falham** (PostgreSQL local) |
| Loja, painel, orçamento, imagem | verificados ponta a ponta |
| Catálogo | 1.014 produtos importados, **0 publicados** (rascunho) |
| Publicação | pendente: conta nova da Vercel |
| Commit | `9ac7f54` |

## Fases

| Fase | Tarefa | Status |
|---|---|---|
| 1 | T01 Fixture com schema isolado | ✅ |
| 1 | T02–T03 Converter testes para o adaptador assíncrono | ✅ |
| 1 | T04 Reescrever `cloud-runtime.test.js` | ✅ |
| 1 | T05 Suíte verde | ✅ 82/82 |
| 2 | T06 `owner:create` no Postgres | ✅ |
| 2 | T07 Importar catálogo e imagens | ✅ 1.014 produtos, 35 fotos |
| 2 | T08 Configuração da empresa | ⏳ depende de dados reais |
| 3 | T09 Ajustar `vercel.json` e build | ✅ |
| 3 | T10 Publicar na conta nova | ⏳ bloqueado externamente |
| 4 | T11 Documentar | ✅ `OPERACAO-BANCO.md`, `PUBLICAR-CONTA-NOVA.md` |
| 4 | T12 Validação final | ⏳ após publicar |

## Defeitos encontrados e corrigidos nesta fase

| Defeito | Impacto | Correção |
|---|---|---|
| `transaction(db, fn)` não tornava o `db` transacional | operação em lote deixava alterações parciais ao falhar | pilha transacional por banco |
| Aliases camelCase não citados | `isOwner` voltava falso; dono perdia acesso | 12 aliases entre aspas |
| Triggers de imutabilidade ausentes | auditoria e histórico podiam ser apagados | migração `005-immutable.sql` |
| `sum(booleano)` | 42883 em métricas e alertas | `sum(CASE ...)` |
| `numeric` como string | totais e estoques errados | parser de tipo no `db.js` |
| Backup com formato antigo | restauração recusava o próprio backup | aceita formatos 1 e 2 |
| `json_extract` / `json_each` | rotas de mídia em 500 | operadores `jsonb` |
| Upload sem Supabase | 500 em todos os envios | gravação em disco |
| Pool de 4 conexões em serverless | esgotaria as 60 do Supabase | 1 conexão por instância |
| `/produto/:id` sem parênteses no await | página do produto em 500 | `(await catalog(db)).products` |

## Pendências externas

1. Conta nova da Vercel disponível (confirmar se o plano pede cartão)
2. Revogar a chave secreta do Supabase exposta na conversa
3. Dados comerciais reais: WhatsApp, endereço, horários
4. Publicar os produtos revisados no painel

## Fora de escopo

- SEO técnico (`.specs/features/seo-tecnico/`)
- Reserva de estoque
- `.com.br` (pertence a terceiros)

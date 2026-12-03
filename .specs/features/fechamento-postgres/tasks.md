# Fechamento da migração Postgres — Tasks

**Prazo:** sexta-feira. O usuário citou "dia 13", mas 13/11/2026 é quinta; sexta é 14/11. Alvo: **quinta 13/11**, o mais conservador.
**Partida:** servidor migrado e validado contra o Supabase (commit `682c57e`); 324 pontos de teste ainda em SQLite; nada publicado na conta nova.

## Regras

- Nenhuma tarefa pode quebrar o que já funciona: a migração foi validada ponta a ponta.
- Gate do projeto: `npm test` verde. Hoje não roda, porque os testes usam SQLite em memória.
- Não tocar no schema `public` do Supabase: 12 tabelas do projeto legado vivem lá.
- Segredos nunca no repositório.

## Fase 1 — Suíte de testes no Postgres (bloqueante)

| ID | Tarefa | Arquivos | Teste | Depende de |
|---|---|---|---|---|
| T01 | Fixture cria schema temporário por teste e remove no `after` | `test/fixtures/database.js` | Um teste roda isolado e o schema é descartado | — |
| T02 | Converter `db.prepare(sql).get/all/run` para `db.get/all/run` (84 chamadas) | `test/*.js` | `node --check` em cada arquivo | T01 |
| T03 | Marcar `async` e inserir `await` nas chamadas ao servidor (324 pontos) | `test/*.js` | `node --check` | T02 |
| T04 | Reescrever `cloud-runtime.test.js`, que testa o snapshot SQLite que não existe mais | `test/cloud-runtime.test.js` | Cobre mídia e banco na mesma requisição | T03 |
| T05 | Rodar a suíte inteira e corrigir o que sobrar | `test/*.js` | `npm test` verde | T04 |

## Fase 2 — Dados e acesso

| ID | Tarefa | Arquivos | Teste | Depende de |
|---|---|---|---|---|
| T06 | `owner:create` funcionando contra o Postgres | `server/create-owner.js` | Cria o proprietário e permite login | T05 |
| T07 | Importar o catálogo de 979 produtos com imagens pelo ZIP | — | Catálogo público lista os produtos | T06 |
| T08 | Preencher configuração da empresa (WhatsApp, endereço, horários) | — | `/api/settings` devolve os dados reais | T06 |

## Fase 3 — Publicação

| ID | Tarefa | Arquivos | Teste | Depende de |
|---|---|---|---|---|
| T09 | Ajustar `vercel.json` e o build à nova arquitetura | `vercel.json`, `scripts/build-vercel.js` | `npm run build:vercel` gera `public/` completo | T05 |
| T10 | Publicar na conta nova com as variáveis corretas | — | Deploy `READY` e `/api/health` 200 | T09 |

## Fase 4 — Fechamento

| ID | Tarefa | Arquivos | Teste | Depende de |
|---|---|---|---|---|
| T11 | Documentar migrações (runner do app, não `supabase db push`) e o novo setup | `README.md` | Leitura confere com o código | T10 |
| T12 | Validação final: loja, admin, orçamento, imagem | — | Checklist executado | T11 |

## Riscos

| Risco | Mitigação |
|---|---|
| Testes deixam lixo no Supabase | Schema temporário por teste, sempre removido |
| Cota gratuita limita conexões | Pool de 4 por instância; testes em série |
| Conta Vercel nova exige cartão | Confirmar antes de prometer publicação |
| Planilha de 979 tem preço/unidade incompletos | Importar como não publicado |

## Fora de escopo

- SEO técnico (especificação separada em `.specs/features/seo-tecnico/`)
- Reserva de estoque
- Migrar o `.com.br`

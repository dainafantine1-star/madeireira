# Plano: campos configuráveis na mensagem do WhatsApp (carrinho → orçamento)

> **Status:** planejado — **ainda não implantado**. Para implantar, pedir:
> *"implante o plano da mensagem do whatsapp"*.
> Repo: `dainafantine1-star/madeireira` · trabalho local em `C:\Users\Luiz Rickston\Downloads\madeireira`.

## Contexto

O cliente monta uma lista no carrinho e clica em "comprar no WhatsApp". A mensagem era verbosa
(medidas, dimensões, comprimento, cortes, condição comercial por item). A primeira etapa já foi
aplicada: `js/core.js` passou a imprimir só **nome, SKU, referência, quantidade,
preço unitário e subtotal** (ordem pedida), mantendo cabeçalho, total e rodapé.

Agora ele quer **escolher no admin quais dados entram nessa mensagem**, sem quebrar a arquitetura
e mantendo o código com fácil manutenção.

Decisões fechadas com o usuário:
1. Selecionáveis: os 6 atuais **+** os verbosos antigos (religáveis).
2. A configuração vale **só** para a mensagem do carrinho — `server/orders.js` (`quoteResponse`,
   com Protocolo/Nome/Contato) fica intocado.
3. **Nome do produto é obrigatório** (marcado e travado no admin, forçado no servidor).

## Arquitetura atual (o que já funciona e será reaproveitado)

Fluxo de leitura — **nenhuma tubulação nova é necessária**:

```
server/settings-defaults.js (defaults)          ← fonte das chaves públicas
  → server/db.js:301-304  settings()  filtra por Object.keys(defaults) + lista explícita
  → GET /api/catalog      (server/db.js:331 settings: company)
  → js/app.js:167         company = StorefrontPolicy.company(data.settings)   (spread preserva chaves novas)
  → js/app.js:193         StoreCore.shoppingMessage(items, products, company)
```

Fluxo de escrita: `admin/commerce.js:75-78` (form `crmCompanyForm`) → `PUT /api/admin/settings`
(`server/commerce.js:20`) → `server/company.js:9 saveSettings()` → `public_json` → `audit`.

Padrões existentes que serão seguidos:
- Módulo compartilhado navegador+Node: `shared/measurement.js` (`globalThis.WoodMeasure = Object.freeze(...)`),
  carregado por `<script src>` em `index.html:40` e por `import '../shared/measurement.js'` em `server/orders.js:7`.
- Fallback de settings ausente: `{...defaults, ...stored}` (`server/company.js:6`, `server/db.js:303`).
- Checkbox no form: `checkField` (`admin/admin.js:120`); campos que não sobrevivem ao
  `Object.fromEntries(new FormData(form))` são reconstruídos à mão no submit
  (`confirmed`, `benefits` em `admin/commerce.js:78`).
- Validação de settings: `server/company.js:15-19`.

## Etapas

### 1. Registro canônico dos campos — novo `shared/quote-fields.js`

Única fonte de verdade da lista de campos (evita rótulo duplicado em 3 lugares):

```js
globalThis.QuoteFields = Object.freeze({
  fields: Object.freeze([
    {key:'name',          label:'Nome do produto',            required:true},
    {key:'sku',           label:'SKU'},
    {key:'reference',     label:'Referência'},
    {key:'quantity',      label:'Quantidade'},
    {key:'unitPrice',     label:'Preço unitário'},
    {key:'subtotal',      label:'Subtotal'},
    {key:'specs',         label:'Medidas e especificações do catálogo'},
    {key:'dimensions',    label:'Dimensões'},
    {key:'length',        label:'Comprimento'},
    {key:'measures',      label:'Medidas solicitadas'},
    {key:'specifications',label:'Especificações solicitadas'},
    {key:'terms',         label:'Condição comercial do item'}
  ]),
  defaults: Object.freeze(['name','sku','reference','quantity','unitPrice','subtotal']),
  normalize(value) { /* array válido → deduplica, força 'name', ordem canônica do `fields`;
                        caso contrário → devolve cópia de `defaults`. SEMPRE array novo. */ }
});
```

Ordem canônica = ordem do array `fields` (a ordem da mensagem nunca depende da ordem do input).

Carregamento:
- `index.html:40` — inserir `<script src="shared/quote-fields.js"></script>` **antes** de `js/core.js`.
- `admin/index.html:18` — inserir `<script src="/shared/quote-fields.js"></script>` antes de `/js/core.js`.
- `server/company.js` — `import '../shared/quote-fields.js';` (mesmo padrão de `server/orders.js:7`).

### 2. Persistência — `server/settings-defaults.js`

Adicionar `quoteMessageFields:[...]` ao objeto `defaults`
(linha 1-5, junto de `stockZeroBehavior`, `maxQuoteQuantity`).

Consequência automática e desejada: `server/db.js:302` monta a lista pública com
`[...Object.keys(defaults), ...]`, então a chave passa a sair no catálogo e em
`publicSettings` **sem tocar em mais nada**.

⚠️ `defaults` é um objeto compartilhado — nunca mutar `defaults.quoteMessageFields`;
sempre gravar o array devolvido por `normalize()`.

### 3. Validação — `server/company.js` `saveSettings` (após a linha 18)

```js
data.quoteMessageFields = QuoteFields.normalize(merged.quoteMessageFields);
```

`normalize` já cobre: entrada ausente, `null`, string, array com lixo, ordem embaralhada e
ausência do `name`. Não há `v.check` extra — cliente antigo que não envia a chave continua
funcionando (cai no default de 6 campos).

### 4. Montagem da mensagem — `js/core.js` (`shoppingMessage`, linhas 18-35)

Substituir o template fixo da linha 32 por um mapa de renderização:

```js
const fields = (typeof QuoteFields !== 'undefined' ? QuoteFields : null)?.normalize?.(company.quoteMessageFields)
             ?? ['name','sku','reference','quantity','unitPrice','subtotal'];
const render = {
  name:          () => `Item ${index+1}: ${p.name}`,
  sku:           () => `SKU: ${p.sku || 'Não informado'}`,
  reference:     () => `Referência: ${p.reference || 'Não informada'}`,
  quantity:      () => `Quantidade: ${number(item.qty)}${this.unitLabel(p.unit) ? ' ' + p.unit : ''}`,
  unitPrice:     () => `Preço unitário: ${money(cents)}`,
  subtotal:      () => `Subtotal: ${money(subtotal)}`,
  specs:         () => `Medidas/especificações: ${Object.entries(p.specs||{}).map(([k,v])=>`${k}: ${v}`).join('; ')}`,
  dimensions:    () => `Dimensões: ${this.dimensions(p)}`,
  length:        () => this.length(p),
  measures:      () => `Medidas solicitadas: ${item.measures || 'Conforme catálogo'}`,
  specifications:() => `Especificações solicitadas: ${item.specifications || 'Conforme catálogo'}`,
  terms:         () => `Condição comercial: ${p.commercialTerms || company.commercialTerms || 'A confirmar com a equipe.'}`
};
return fields.map(key => render[key]()).join('\n');
```

- **Reaproveita** `this.dimensions()`, `this.length()`, `this.unitLabel()` já existentes no objeto.
- **Validação continua intacta e anterior ao render**: produto indisponível, quantidade inválida,
  estoque agregado e conferência da medição (`js/core.js:25-28`) — religar um campo nunca relaxa regra.
- Cabeçalho (`whatsappMessage`, `LISTA DE PRODUTOS (n itens)`), total e rodapé
  (`js/core.js:34`) **não** mudam.
- Fallback com `typeof QuoteFields !== 'undefined'` garante que checkout não quebre se o
  `<script>` faltar.

### 5. UI no admin — `admin/commerce.js` (`company()`, linhas 73-78)

- Nova `form-section` **"Mensagem do WhatsApp (lista de orçamento)"** logo após o
  `textarea('whatsappMessage', ...)` da linha 75, com uma linha de ajuda:
  "Escolha os dados que aparecem em cada item da lista enviada pelo WhatsApp. O nome do produto é obrigatório."
- Render com `QuoteFields.fields` (rótulos vindos do módulo compartilhado, sem duplicar texto).
  `c.checkField` (`admin/admin.js:120`) não aceita `value`, então usar um helper local de 1 linha
  no estilo dos `textarea`/`select` já existentes em `admin/commerce.js:74` — **sem** `String.replace`
  em HTML gerado:

  ```js
  const selected = new Set(data.quoteMessageFields ?? QuoteFields.defaults);
  const quoteField = f => `<label class="check-label"><input type="checkbox" name="quoteMessageFields" value="${f.key}"${selected.has(f.key) ? ' checked' : ''}${f.required ? ' checked disabled' : ''}>${c.esc(f.label)}${f.required ? ' (obrigatório)' : ''}</label>`;
  const fieldChecks = QuoteFields.fields.map(quoteField).join('');
  ```

  O `name` obrigatório nasce `checked disabled` (não entra no `FormData`, por isso o passo 5
  o reinsere à mão e o servidor o força de qualquer forma).
- **No submit (`linha 78`)** — `Object.fromEntries(new FormData(form))` guarda só o último
  checkbox, então reconstruir à mão, como já é feito para `confirmed`/`benefits`:

  ```js
  payload.quoteMessageFields = ['name', ...form.getAll('quoteMessageFields').filter(v => v !== 'name')];
  ```

  O servidor normaliza de novo, então mesmo um payload malformado não passa errado.

### 6. Testes

`test/shopping-message.test.js` (já atualizado na etapa anterior) — acrescentar casos:
- default: só os 6 campos (já coberto) + ausência dos verbosos;
- `quoteMessageFields:['name','sku','quantity']` → só essas linhas, `name` presente;
- entrada inválida (`'lixo'`, `[1,2]`, `['sku']`) → cai no default e força `name`;
- religar `['name','specs','terms']` → `Medidas/especificações` e `Condição comercial` aparecem;
- ordem: `['subtotal','sku','name']` → mensagem sai na ordem canônica (name, sku, subtotal).

`e2e/quote-message.spec.js` — novo teste que, pelo `UPDATE company_settings` da linha 10,
grava `quoteMessageFields` incluindo `'specs'` e confirma o campo na URL do `wa.me`
(prova o caminho inteiro banco → loja → mensagem). Os testes atuais continuam válidos (default = 6 campos).

**Não mudam:** `test/quote-message.test.js`, `test/store.test.js` (mensagem do orçamento registrado, fora de escopo).

### 7. Documentação

- `DEBUG-WHATSAPP.md:5` ainda descreve os campos verbosos — atualizar para o formato atual
  e citar a chave `quoteMessageFields`.
- Conferir `README.md`/`docs/` por menção ao conteúdo da mensagem (o repo tem histórico de
  doc desatualizado; só corrigir o que existir).

## Arquivos

| Arquivo | Ação |
|---|---|
| `shared/quote-fields.js` | **novo** — registro + `normalize` |
| `index.html`, `admin/index.html` | adicionar 1 `<script>` cada |
| `server/settings-defaults.js` | adicionar `quoteMessageFields` |
| `server/company.js` | importar módulo + `normalize` no `saveSettings` |
| `js/core.js` | mapa de renderização em `shoppingMessage` |
| `admin/commerce.js` | seção de checkboxes + `payload.quoteMessageFields` |
| `test/shopping-message.test.js` | novos casos |
| `e2e/quote-message.spec.js` | 1 teste novo |
| `DEBUG-WHATSAPP.md` | atualizar |

## Verificação

1. `cd Downloads/madeireira && npm test` → `node --test`, esperado **0 falhas** (85+ testes).
2. Manual: `npm start` → loja → adicionar 2 produtos → carrinho → *comprar no WhatsApp* →
   conferir a URL `wa.me/?text=` com os 6 campos na ordem.
3. Manual admin: `Configurações da empresa` → religar "Medidas e especificações do catálogo" →
   *Salvar* → recarregar a loja → nova mensagem com o campo; desligar "Subtotal" → some.
4. Conferir que `PUT /api/admin/settings` sem a chave salva no default sem erro.
5. e2e (requer `DATABASE_URL` de Postgres — **não roda na máquina atual**, limitação pré-existente):
   `node scripts/run-browsers.js e2e/quote-message.spec.js`.

## Fora de escopo

- `server/orders.js` `quoteResponse` (orçamento registrado com Protocolo/Nome/Contato) — mantido verboso.
- Cabeçalho, linhas de total e rodapé da mensagem — fixos.
- Commits/push: só quando o usuário pedir.

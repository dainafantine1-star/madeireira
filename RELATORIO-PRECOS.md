# Relatório — preenchimento de preços

**Data:** 02/12/2026 · **Fonte:** `base oficial produtos madeireira progreso.docx` (Downloads)
**Alvo:** produtos sem preço no banco da loja · **Escopo:** apenas preço (nenhum produto estava sem unidade)

## Resumo

| | Qtd |
|---|---|
| Produtos no banco | 1.014 |
| Sem preço **antes** | 934 |
| **Preenchidos** | **934** |
| Sem preço **depois** | **0** |
| Falhas | **0** |
| Divergentes de código | 17 |

Somatório gravado: **R$ 215.375,56** · Nada fora de `price_cents` foi alterado.

---

## ✅ Sucesso — 934

- **917** pareados pelo **código** da coluna `Cód.` (bateu com `sku`/`reference`)
- **14** pareados pelo **nome** da coluna `Produto` (código divergente)
- **3** pareados por nome com revisão manual (ver divergentes)

**Na loja pública:** os **82** produtos publicados estão **todos com preço** — nenhum aparece mais como "Sob consulta" por falta de valor.

Dois publicados receberam preço agora:

| Código | Produto | Preço |
|---|---|---|
| 000012 | RIPAO 3X5 8,0MT | R$ 58,00 |
| 000489 | RIPAO 3X5 2,50MT (ANGELIM VERMELHO) | R$ 21,25 |

---

## ⚠️ Divergentes — 17 (código do banco ≠ código da base)

Todos resolvidos **pelo nome do produto**, como orientado.

| id | sku no banco | Código na base | Produto | Preço |
|---|---|---|---|---|
| 960 | PROD-0109 | 000669 | BARROTE 5X5 2,0MT (ANGELIM VERMELHO) | R$ 35,80 |
| 961 | PROD-0110 | 000064 | BARROTE 5X5 2,5MT | R$ 32,47 |
| 1052 | PROD-0201 | 000383 | CHURRASQUEIRA 2 ESPETOS PALHA MINI | R$ 599,90 |
| 1091 | PROD-0240 | 001039 | CORREDICA TELESCOPICA LIGHT 35X250MM ZINCO BRANCO | R$ 11,99 |
| 1094 | PROD-0243 | 000659 | PORTA ALMOFADA 2,10X0,60 (MADEIRA MISTA) | R$ 369,99 |
| 1109 | PROD-0258 | 000664 | PORTA CRISTAL MIX 0,70X2,10 ANGELIM PEDRA (S/ ADUELA) | R$ 859,90 |
| 1160 | PROD-0309 | 000867 | PUXADOR NILLA 22 MM PONTO QUADRADO PRETO | R$ 5,49 |
| 1162 | PROD-0311 | 001029 | PUXADOR NILLA 30 MM PONTO QUADRADO NIQUEL ESCOVADO | R$ 6,45 |
| 1163 | PROD-0312 | 000868 | PUXADOR NILLA 30 MM PONTO QUADRADO PRETO | R$ 6,52 |
| 1194 | PROD-0343 | 000009 | RIPAO 3X5 6,5MT | R$ 47,12 |
| 1301 | PROD-0450 | 000446 | DUTO PREDIAL 0,65X0,25 PALHA | R$ 125,00 |
| 1332 | PROD-0481 | 000696 | EUCALIPTO TRATADO 10/12CM X 3,50MT | R$ 83,90 |
| 1357 | PROD-0506 | 000486 | EUCALIPTO TRATADO 18/20CM X 5,00MT | R$ 389,90 |
| 1528 | PROD-0677 | 000809 | PECA 9X5 2,5MT (ANGELIM VERMELHO) | R$ 57,25 |
| 1719 | PROD-0868 | 000857 | PUXADOR DISIA 192 MM … INOX PRETO | R$ 5,23 |
| 1721 | PROD-0870 | 000858 | PUXADOR DISIA 256 MM … INOX PRETO | R$ 6,19 |
| 1823 | PROD-0972 | 000303 | DOBRADICA SAO ROMAO PORTEIRA N 01 | R$ 25,90 |

Os 3 que a regra automática não achou precisaram de conferência manual — o candidato óbvio estava errado:

- **PROD-0311** "…30 MM…" → fui para **001029 (30 MM)**, não para 000853 (22 MM)
- **PROD-0677** "PECA 9X5 2,5MT" → **000809** "PECA 9X5 **2,50**MT"
- **PROD-0240** "…ZINCO BRANCO" → **001039** "…ZINCO BRANCO**(SOPRANO)**"

---

## ❌ Falhas — 0

Nenhum produto ficou sem preço. Conferência final: **1.014 produtos, 0 sem valor.**

---

## 📌 Fora do escopo (não alterado) — pede sua decisão

**1. Dois produtos já tinham preço diferente da base** (não toquei, pois a ordem foi preencher só os que estavam vazios):

| sku | Produto | No banco | Na base |
|---|---|---|---|
| 000203 | ACABAMENTO CANTO INTERNO MAXPLAST | R$ 149,90 | **R$ 3,10** |
| PROD-0105 | ASSOALHO 14X2 TATAJUBA | R$ 2.799,00 | **R$ 230,00** |

**2. Unidades:** nenhum produto estava sem unidade, então **nenhuma foi gravada**. Porém **61** têm unidade diferente da coluna `UN` da base (ex.: base `MT`/`M2` × banco `un`). Quer que eu alinhe?

**3.** A alteração **não gerou registro** na auditoria do painel — ficou só este relatório.

---

*Validação do parser de preço: 77 dos 80 produtos que já tinham preço batiam exatamente com a base antes da gravação.*

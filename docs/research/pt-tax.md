# What the ledger must keep for Portuguese IRS (Anexo J & co.) on a foreign broker and crypto

Ticket: #10. Researched 2026-12-11. Scope: a Portuguese tax resident (not NHR/IFICI) holding
securities at a foreign broker with no Portuguese branch (Trading 212-style) and crypto on a
foreign exchange (Binance-style).

> **Source access caveat.** The official hosts `info.portaldasfinancas.gov.pt` (AT) and
> `diariodarepublica.pt` (DRE) could **not be fetched** from this research session (blocked by the
> session's network allowlist). The facts below come from search-engine extracts of those official
> pages (CIRS articles, AT binding rulings "PIV", the AT crypto leaflet, the official Anexo G1/J
> forms), cross-checked against professional commentary (OCC, law firms). Where only secondary
> sources were available it is said so. Re-verify against the consolidated CIRS once those hosts
> are allowed. Paragraph numbering in CIRS art. 10.º and 43.º has moved several times (see below),
> so the app should reference rules **by content, not by paragraph number**.

## TL;DR

- **Securities and crypto both use FIFO, applied separately per depositary** (per broker / per
  crypto service provider), not globally and not average cost. CIRS art. 43.º: securities "os
  alienados são os adquiridos há mais tempo"; crypto al. g) same rule; and where assets sit with more
  than one institution/provider, FIFO applies to each individually. **This is the core driver of the
  lot model: discrete lots keyed by (account, asset), consumed oldest-first, with partial-lot splits.**
- Every lot needs: **acquisition date, quantity, acquisition value in EUR (and original currency +
  rate), acquisition fees, and the account it is held in.** Every disposal needs: **date, proceeds in
  EUR (and original currency + rate), disposal fees**, and optionally the counterparty country.
  Foreign-currency amounts are converted at the rate of each event's own date (acquisition rate for
  cost, realisation rate for proceeds).
- **Holding period matters for both asset classes:** securities gains on assets held < 365 days are
  mandatorily aggregated (englobamento) when taxable income reaches the top bracket (art. 72.º,
  regime from 2023, Lei 12/2022); crypto (non-security) held **≥ 365 days is excluded from tax**
  (gains *and* losses) but must still be declared (Anexo G1 quadro 7). So per-lot acquisition dates
  must survive FIFO matching, inter-account transfers and swaps.
- **Crypto-to-crypto swaps** of lots held < 365 days are **not taxable**; the received crypto
  **inherits the acquisition value** of what was given. Whether it also inherits the acquisition
  *date* is not settled in the statute; press coverage of AT doctrine says the original acquisition
  date counts. If the given lot is ≥ 365 days, the swap is a realisation whose gain is excluded,
  and the received asset starts a fresh lot (new date, market value). The ledger must therefore keep
  **carry-over basis + original acquisition date + market value at swap date** for each swap.
- **Staking / Earn / lending rewards** are Category E capital income (art. 5.º n.º 2 al. u)). When
  paid **in crypto**, nothing is taxed on receipt; tax arises as a Category G gain when the reward
  tokens are disposed of (art. 5.º n.º 11). The ledger must record each reward as a **new lot**
  (receipt date, quantity, EUR market value at receipt). Habitual/organised validation or mining is
  Category B (business income), a different regime.
- **Dividends and interest from abroad** go to Anexo J quadro 8 (8A), declared **gross**, with
  **source country** and **foreign tax withheld**; Portugal gives a credit for foreign tax limited
  to the lower of tax paid abroad (capped at the treaty rate) and the Portuguese tax on that income
  (art. 81.º). Default rate 28% autonomous, or optional aggregation.
- Pre-2023 crypto: the holding period before 1 Jan 2023 counts towards the 365 days (Lei
  24-D/2022, art. 220.º).

## 1. Capital gains on securities (foreign broker)

**Taxable event and base.** CIRS art. 10.º n.º 1 al. b) taxes onerous disposals of securities as
Category G. Gain = realisation value − acquisition value − necessary and effectively borne expenses
inherent to acquisition and disposal (art. 51.º, which covers al. b), c) and k) of art. 10.º n.º 1).

**Matching rule: FIFO per depositary.**
- CIRS art. 43.º: for securities of the same nature conferring identical rights, the ones disposed
  of are deemed to be those acquired longest ago (FIFO). Current Portal text reportedly places this
  in n.º 8 al. d); before Lei 12/2022 it was n.º 6 al. d) (CAAD decisions still cite that).
- Where securities/crypto are deposited with more than one credit institution, financial company or
  crypto service provider, FIFO is applied **to each one individually** (art. 43.º n.º 7 per the AT
  crypto leaflet; some sources cite n.º 9 in the renumbered text).
- Consequence: two holdings of the same ISIN at two brokers are two independent FIFO queues.

**Rate and aggregation.**
- Positive balance of Category G gains/losses on securities (and crypto, al. k)) is taxed at the
  28% autonomous rate (art. 72.º n.º 1 al. c)), unless the taxpayer opts for englobamento.
- Since 1 Jan 2023 (introduced by Lei 12/2022, the 2022 State Budget), the balance resulting from
  assets **held < 365 days** is **mandatorily aggregated** if the taxpayer's taxable income
  (including that balance) reaches the top IRS bracket (art. 72.º n.º 14 in the cited text; secondary
  sources put the 2026 threshold at EUR 86,634). Whether crypto short-term gains fall under the same
  mandatory rule is not stated clearly by the sources found.
- Losses: when aggregated, net losses can be carried forward 5 years (art. 55.º). (Standard rule;
  not re-verified against current text.)

**Foreign currency.** CIRS art. 23.º: amounts in currencies without legal tender in Portugal are
converted at the official exchange rate (Banco de Portugal reference rates). Practitioner guidance:
acquisition value at the rate of the **acquisition date**, realisation value at the rate of the
**realisation date** (two different rates per round trip). Not confirmed verbatim from the
consolidated text; a forum thread shows doubt about using the broker's actual EUR debit vs the BdP
rate.

**Where it is declared.** Foreign broker without a Portuguese branch: Anexo J quadro 9.2A, code
G01 for shares (ETFs: guides disagree, G20 vs G90 vs G01). Columns per guides and the official
form: source-country code, code, realisation year/month/day and value, acquisition year/month/day
and value, expenses and charges, tax paid abroad, counterparty country (optional). Guides say the
"source country" is the **issuer's country** (e.g. 840 US, 372 IE, 276 DE), not the broker's;
this is practitioner guidance, not confirmed from the official instructions. If the broker had a
Portuguese branch, the sale would go to Anexo G instead.

## 2. Dividends and interest from abroad; withholding

- Category E (art. 5.º). Foreign dividends: Anexo J quadro 8A, income code E11 when there was no
  Portuguese withholding (E10 cited when a Portuguese intermediary withheld). Interest has its own
  E-codes (not verified here). Columns: income code, **source country**, **gross amount**, **tax
  paid abroad**, (tax withheld in Portugal).
- Declared even when nothing was withheld.
- Rate: 28% autonomous, or englobamento by option (on aggregation, dividends from qualifying
  EU/EEA-resident companies are 50% excluded, art. 40.º-A; standard rule, not re-verified).
- **Foreign tax credit** (art. 81.º "Eliminação da dupla tributação jurídica internacional"): credit
  = lower of (a) tax paid abroad and (b) the fraction of Portuguese IRS attributable to that income;
  where a double-tax convention applies, the credit cannot exceed the tax the convention allows the
  source state to levy (e.g. 15% US treaty rate). Excess withholding (e.g. 30% without W-8BEN) is
  not creditable; it must be reclaimed from the source state. The AT computes the credit from the
  "tax paid abroad" column; there is no separate credit quadro.
- FX: income converted at the rate of the date paid/made available (art. 23.º, per practitioner
  guidance).
- Broker cash interest and share-lending income are also Category E foreign-source income
  (classification by general rule; Trading 212 specifics not checked).

## 3. Crypto

**Taxable disposals.** CIRS art. 10.º n.º 1 al. k) (added by Lei 24-D/2022, State Budget 2023):
onerous disposal of crypto-assets that are not securities. "Crypto-asset" = any digital
representation of value or rights transferable/storable electronically via DLT or similar; unique,
non-fungible crypto-assets (NFTs) are excluded from this rule. Realisation value for crypto is
presumed to be market value at the disposal date (art. 52.º n.º 4 per Portal snippet). Disposal
expenses deductible (art. 51.º covers al. k)).

**365-day exclusion.** Gains obtained, and losses incurred, from al. k) operations on crypto-assets
held for **≥ 365 days** are excluded (art. 10.º; cited as n.º 18 in Lei 24-D/2022's transitional
article, n.º 19 in most 2024-25 texts, n.º 22 in the Portal text after Decreto-Lei 97/2026 —
a housing-tax decree effective 1 Jan 2026 that renumbered art. 10.º). Applies to any onerous
disposal: for fiat, other crypto, goods or services.
- Must still be declared: Anexo G1 quadro 7 (official form title: "alienação onerosa de criptoativos,
  que não constituam valores mobiliários, detidos por período superior ou igual a 365 dias");
  fields reportedly: managing entity (platform), realisation date/value, acquisition date/value,
  expenses, counterparty country.
- Transitional: holding period before Lei 24-D/2022 entered into force counts (art. 220.º of that
  law, quoted in PIV 29052).

**< 365 days.** Taxed at 28% (art. 72.º n.º 1 al. c)) or by englobamento option. Foreign platform:
Anexo J quadro 9.4 (9.4A; 9.4B cited for englobamento) with source and counterparty country.
(Some guides say Anexo G instead; most, including CGD, say Anexo J for a foreign platform.)

**FIFO.** "Tratando-se de criptoativos, os alienados são os adquiridos há mais tempo" (art. 43.º
al. g); AT leaflet cites n.º 6 al. g)), applied **per service provider** (art. 43.º n.º 7 per the AT
leaflet).

**Crypto-to-crypto swaps.** When the consideration of an al. k) disposal is crypto and the 365-day
exclusion does not apply, there is **no taxation** at that moment; the received crypto takes the
**acquisition value of the crypto given** (art. 10.º, ex-n.º 20). Taxed later on disposal for fiat
(or non-crypto). Open point: holding-period start of the received asset — the Jornal de Negócios
reported AT doctrine that "permutas de cripto pagam IRS pela data de aquisição inicial" (original
acquisition date counts); other guides say the clock restarts; one notes the law is silent.
Stablecoins are crypto-assets: PIV 28969 (as summarised by Cuatrecasas) — swapping a ≥ 365-day
asset into a stablecoin is an excluded gain, but the later sale of the stablecoin (held < 365 days)
is relevant for IRS. There is also an exit rule on loss of residence for crypto (gain = market value
at that date − acquisition value + acquisition expenses); exact paragraph text not retrieved.

**Staking / Earn / other rewards.**
- Any remuneration from operations with crypto-assets is Category E (art. 5.º n.º 2 al. u)).
- When paid **in crypto**, it is not taxed on receipt; it is taxed as a Category G gain when the
  crypto received is disposed of (art. 5.º n.º 11; applied in PIV 22065, PIV 29052).
- PIV 28122 (despacho 2026-03-16; ETH staking and deposits into reward-paying protocols): Category E
  for passive staking; Category B where it amounts to commercial activity.
- Category B: crypto issuance including mining and validation via consensus mechanisms when done as
  a business (art. 3.º / art. 4.º; sources disagree on the exact alínea).
- **Acquisition value of reward tokens is not settled in the sources found** (one practitioner: EUR
  value at receipt). Holding period presumably starts at receipt.

## Implications for the design (lot/cost-basis decision)

**Drives the data model (must be captured at entry time; cannot be reconstructed later):**
1. **Discrete lots, FIFO per (account, asset).** No average-cost pooling. An account/depositary is
   part of the lot key. Disposals consume oldest lots first within that account; partial
   consumption splits a lot. Matching is deterministic, so the app can compute it, but the inputs
   must be complete and ordered (timestamp, not just date, for same-day trades).
2. **Per lot:** account, asset id (ISIN for securities; ticker/contract for crypto), quantity,
   acquisition date (holding-period start), acquisition value in original currency, FX rate and EUR
   value at acquisition date, acquisition fees, and **origin**: purchase | swap-in (carry-over basis,
   link to the given lot, original date) | reward (Category E-in-kind, EUR FMV at receipt) |
   transfer-in | pre-2023 | corporate action.
3. **Per disposal:** date-time, quantity, proceeds in original currency + FX rate + EUR, disposal
   fees, **disposal kind** (fiat sale | crypto swap | spend for goods/services | fee payment),
   **market value in EUR at disposal** (needed for swaps and for ≥ 365-day crypto disposals, and as
   the statutory presumption), optional counterparty country.
4. **Inter-account transfers** must move lots preserving acquisition date and cost (FIFO is per
   provider, so a transfer changes which queue the lot is in, not its basis). Network fees on
   transfers need a policy (open question).
5. **Swaps** need both legs in one transaction, with a flag for whether the given lot was < or
   ≥ 365 days (computed), the carried-over basis, the original acquisition date (kept even if the
   AT reading turns out to restart the clock) and the market value at swap.
6. **FX rates:** store the rate actually used per event and the source (BdP reference rate on the
   event date by default; broker rate as fallback/audit). Keep original-currency amounts so EUR can
   be recomputed.
7. **Income events** (dividend, interest, lending, staking): date paid, payer/asset, **source country**,
   gross amount, **foreign tax withheld**, net, currency + FX rate. Crypto-paid rewards additionally
   create a lot.
8. **Asset metadata:** issuer country per security (for the 9.2A/8A country field and the art.
   40.º-A test), asset class (share, ETF/fund, bond, crypto, NFT/non-fungible), whether a crypto
   token is a security.

**Pure reporting concerns (derivable later from the above):** which annex/quadro (G vs G1 vs J;
8A, 9.2A, 9.4A), AT income codes (E10/E11/G01/G20...), AT numeric country codes, the 28% vs
englobamento choice and the top-bracket mandatory-aggregation test, the foreign-tax-credit cap
(needs treaty-rate table), 50% dividend exclusion, loss carry-forward, Category B treatment.

## Open questions / unknowns

- Holding-period start for crypto received in a < 365-day swap (original date vs swap date); and
  acquisition value of crypto received as staking/Earn rewards (EUR FMV at receipt vs other).
- Exact current paragraph numbers of CIRS art. 10.º and 43.º after Decreto-Lei 97/2026 (sources
  conflict: 365-day rule at n.º 22 vs old-17→new-21 mapping implying n.º 23).
- Whether art. 72.º's mandatory aggregation of < 365-day balances also captures crypto.
- Whether broker FX-conversion fees, crypto network/withdrawal fees and fees paid in a token (e.g.
  an exchange's own token) count as deductible expenses, and whether paying a fee in crypto is itself
  a disposal.
- Treatment of liquid staking / DeFi wrapping (PIV 28122 does not resolve tracing).
- "Source country" for foreign share sales: issuer vs broker country (guides say issuer).
- Exact AT income codes for broker cash interest and share-lending income; ETF code (G01/G20/G90).
- The portaria approving the Modelo 3 forms for 2026 income was reportedly not yet published as of
  Nov 2026; quadro numbering may change.
- Corporate actions (splits, spin-offs, mergers) and their effect on lot dates/basis were not
  researched.
- DAC8 (EU crypto reporting by providers, from 2026) may later give AT third-party data to reconcile
  against; not researched.

## Sources

Official (reached only via search-engine extracts; hosts blocked for direct fetch):
- CIRS art. 10.º (Portal das Finanças): https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs10.aspx
- CIRS art. 10.º prior version (2026-05): https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/ra/Pages/irs10ra_202605.aspx
- CIRS art. 43.º: https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs43.aspx
- CIRS art. 51.º: https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs51.aspx
- CIRS art. 52.º: https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs52.aspx
- CIRS art. 81.º: https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/Cirs_Rep/Pages/irs81.aspx
- CIRS art. 23.º (DRE consolidated): https://diariodarepublica.pt/dr/legislacao-consolidada/lei/2014-70048167-70051823
- CIRS full PDF: https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/Cod_download/Documents/CIRS.pdf
- AT leaflet "Criptoativos - Conceito fiscal e tributação" (2024): https://info.portaldasfinancas.gov.pt/pt/apoio_contribuinte/Folhetos_informativos/Documents/Criptoativos.pdf
- PIV 28122 (staking, 2026-03-16): https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/informacoes_vinculativas/rendimento/cirs/Documents/PIV_28122.pdf
- PIV 29052 (art. 5.º n.º 11; transitional art. 220.º): https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/informacoes_vinculativas/rendimento/cirs/Documents/PIV_29052.pdf
- PIV 28969 (stablecoin conversion): https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/informacoes_vinculativas/rendimento/cirs/Documents/PIV_28969.pdf
- PIV 23162, PIV 22065 (365-day rule; crypto-paid remuneration): https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/informacoes_vinculativas/rendimento/cirs/Documents/PIV_23162.pdf , https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/informacoes_vinculativas/rendimento/cirs/Documents/PIV_22065.pdf
- Ofício-circulado 20269/2024: https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/legislacao/instrucoes_administrativas/Documents/Oficio_circulado_20269_2024.pdf
- Official forms: Anexo J https://info.portaldasfinancas.gov.pt/pt/apoio_contribuinte/modelos_formularios/irs/Documents/Mod_3_anexo_J.pdf ; Anexo G1 https://info.portaldasfinancas.gov.pt/pt/apoio_contribuinte/modelos_formularios/irs/Documents/Mod_3_anexo_G1.pdf
- Lei 24-D/2022 (State Budget 2023): https://diariodarepublica.pt/dr/detalhe/lei/24-d-2022-205557192
- Decreto-Lei 97/2026, 20 May (housing; renumbers art. 10.º, effects from 2026-01-01): https://diariodarepublica.pt/dr/detalhe/decreto-lei/97-2026-1124493227

Secondary (professional / commentary, used for cross-checks and where noted):
- OCC, "IRS - Criptoativos": https://portal.occ.pt/pt-pt/noticias/irs-criptoativos-0
- OCC, Guia Prático Mais-Valias Mobiliárias (2025): https://www.occ.pt/sites/default/files/public/2025-05/Guia_Pratico_MAIS-VALIASMd3.pdf
- Cuatrecasas, "IRS e Criptoativos: a conversão técnica": https://www.cuatrecasas.com/pt/latam/tributacao/art/irs-criptoativos-conversao-tecnica
- Jornal de Negócios, "Permutas de cripto pagam IRS pela data de aquisição inicial": https://www.jornaldenegocios.pt/mercados/criptoativos/detalhe/permutas-de-cripto-pagam-irs-pela-data-de-aquisicao-inicial
- CGD Saldo Positivo, declaring crypto: https://www.cgd.pt/Site/Saldo-Positivo/leis-e-impostos/Pages/declarar-criptomoedas-irs-portugal.aspx
- MoneyLab on the AT leaflet (2024-03-25): https://moneylab.pt/2024/03/25/duvidas-na-tributacao-de-criptoativos-at-lanca-folheto-explicativo
- PSA Advogados on al. k): https://www.psa.pt/atualidade/a-tributacao-da-alienacao-de-criptoativos-que-nao-consubstancie-valores-mobiliarios
- Andersen on DL 97/2026: https://pt.andersen.com/2026/05/27/habitacao-alteracoes-fiscais-e-novos-regimes-de-incentivo-decreto-lei-n-o-97-2026/
- Academia das Finanças (Anexo J quadro by quadro; englobamento): https://academiafinancas.com/anexo-j-irs-como-preencher/
- UCP dissertation on crypto taxation: https://repositorio.ucp.pt/bitstreams/87e03549-1dc8-4678-9098-751a7fe5232b/download

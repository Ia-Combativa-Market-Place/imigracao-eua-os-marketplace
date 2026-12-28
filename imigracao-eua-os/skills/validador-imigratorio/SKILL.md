---
name: validador-imigratorio
description: "Anti-alucinação do imigracao-eua-os. Bloqueia saída com valor em dólar, cota, prazo de processamento ou cut-off do Visa Bulletin como número; citação sem dispositivo; fonte fora do topo (uscis/ecfr/uscode/travel.state/justice.gov/eoir/federalregister/govinfo/dhs/ice.gov; supremecourt.gov e uscourts.gov, como docket, só para o que o juiz decidiu e em que pé está o caso; planalto/CNJ/gov.br só para direito e documento brasileiro; embaixada dos EUA só para instrução do posto e informação consular). Blog e escritório não confirmam. Use antes de selar qualquer entrega, ou quando disserem confere as citações, pode protocolar, valida números."
---

# VALIDADOR-IMIGRATORIO — Anti-alucinação

> Camada 0 · frentes **👤 💼 ⚖️**. **Não redige:** audita item a item. A Suprema Corte julga excelência (R1–R4); **aqui** a trava dura de número, citação e fonte.

## Anexos obrigatórios (`context/`)
Todos sob demanda — **grep o dispositivo e leia a faixa**:
`anexo-trava-representacao.md` · `anexo-policy-alerts-2026.md` · `anexo-evidencia-rfe-noid.md` · `anexo-nao-imigrante.md` · `anexo-green-card.md` · `anexo-humanitario-inadmissibilidade.md` · `anexo-naturalizacao.md` · `anexo-ina-estatuto.md`.

## Objetivo
Para cada afirmação: **CONFIRMADO** · **CORRIGIR → [substituto]** · **CHECAR AO VIVO** (fonte móvel / gap do corpus). Um item bloqueante pendente → **não selar**.

## Fontes de topo (whitelist fechada)
| Domínio | Uso |
|---|---|
| `uscis.gov` | formulários, Policy Manual, Policy Alerts, fee schedule |
| `ecfr.gov` | 8 CFR / 22 CFR vigente |
| `uscode.house.gov` | INA / 8 U.S.C. |
| `travel.state.gov` | Visa Bulletin, consular |
| `justice.gov/eoir` | immigration court / BIA |
| `federalregister.gov` | regras finais, IFR |
| `govinfo.gov` | espelho GPO |
| `dhs.gov` · `ice.gov` | componentes DHS (ICE: SEVP/SEVIS e estado da regra F/J/I) |

**Hosts de uso restrito** — valem **só** para a matéria indicada:

| Domínio | Só para |
|---|---|
| `supremecourt.gov` · `uscourts.gov` (tribunais federais e PACER) | **docket judicial oficial**: provam só o que o juiz decidiu e em que pé está o caso. Não provam o texto da norma |
| `planalto.gov.br` | direito **brasileiro**: Constituição, leis, ECA, CPC |
| `atos.cnj.jus.br` · `cnj.jus.br` | apostila, viagem de menor, atos notariais |
| `gov.br` (RFB, PF, MRE) | saída fiscal, passaporte, serviço consular brasileiro |
| `br.usembassy.gov` | instrução do posto americano no Brasil e informação consular do DOS sobre o Brasil (ex.: não há tratado E) |
| `usembassy.gov` de outro país | aviso **geral** do DOS republicado pela embaixada (ex.: lista de países da pausa de vistos). Não prova instrução do posto no Brasil |

Os hosts brasileiros servem às skills da ponte Brasil e ao trecho de nacionalidade brasileira de `entrevista-e-juramento`. **Não** provam regra americana.

**Cópia de decisão em site de terceiro** (ex.: CourtListener) é **cópia não oficial**: serve para localizar o caso, nunca para confirmar. Se a decisão só estiver acessível ali, a citação traz caso, número, tribunal e data, o aviso **"cópia não oficial"** e a ordem de conferir no *docket*. Veredito: **CHECAR AO VIVO**, nunca CONFIRMADO só por ela.

⚠️ **eCFR e Federal Register não bastam quando há litígio:** podem exibir texto suspenso, adiado ou anulado. Conferir texto, datas, alerta da agência e *docket* (`varredura-de-vigencia`, camada 5 — ordem judicial sobre regra publicada).

⛔ **Blog, escritório de advocacia, agregador, rede social, Wikipedia, “segundo especialistas”** — **não são fonte**, nem para “confirmar”. Se a única âncora for essa → **CORRIGIR** ou **CHECAR AO VIVO** na whitelist.

## Bloqueios absolutos (a saída inteira cai)

### 1. Número operacional no corpo
Bloqueia se encontrar, escrito como verdade (não como nome de formulário nem como URL):
- **Valor em dólar** de taxa, investimento, multa ou “custo do processo”.
- **Cota** numérica anual (ex.: teto de categoria) como número fixo na peça.
- **Prazo de processamento** (“demora X meses”, “aprovação em Y semanas”) como fato.
- **Cut-off do Visa Bulletin** (datas de prioridade) como número/data cacheada.

**Correção obrigatória:** substituir pelo **URL oficial** e a ordem “consultar na data de hoje; devolver a data da consulta”.
- Taxas: página Fee Schedule / G-1055 no `uscis.gov`.
- Visa Bulletin: `https://travel.state.gov/content/travel/en/legal/visa-law0/visa-bulletin.html`
- Processing times: ferramenta oficial USCIS de processing times (URL da página vigente).

Exceções que **não** disparam o bloqueio:
- Número de **dispositivo** (ex.: 8 CFR 292.1(a)(6), INA 212(a)).
- Número de **formulário** (I-130, N-400, G-28I).
- Número de **Policy Alert** / docket / FR (PA-2026-05, 91 FR …).
- Data de **publicação ou vigência de ato normativo** com URL (ex.: data do PA, data efetiva de final rule) — desde que não seja “seu caso sai em X dias”.
- **Prazo legal ou processual** que corre contra a pessoa (30 dias de NOID, 10 dias de endereço, EOIR-33 em 5 dias ao tribunal e 5 dias úteis ao BIA), com dispositivo e URL. Não é prazo de processamento do governo.
- **Edição de formulário** com a data da conferência e a ordem de reler no dia.
- Prazo, idade e tempo de residência fixados em lei (ex.: 5 anos, 30 meses, 65/20; ECA; Res. CNJ 131/2011), com dispositivo.

### 2. Citação sem dispositivo
Toda afirmação normativa precisa de:
1. **Dispositivo** (seção do INA / 8 U.S.C. / 8 CFR / 22 CFR) **ou** identificação inequívoca do Policy Alert/PM com volume-parte-capítulo **ou**, em decisão judicial, **caso, número, tribunal e data**; **e**
2. **URL oficial** da whitelist (em decisão judicial: *docket* oficial ou alerta da agência; cópia de terceiro só com o rótulo acima).

“Segundo o USCIS”, “a lei americana manda”, “em geral o consulado exige” sem âncora → **CORRIGIR**.

### 3. Fonte fora do topo
Mesmo com URL, se o host não está na whitelist, ou é de uso restrito e foi usado para outra matéria → **reprova**. Única exceção: cópia não oficial de decisão, rotulada como acima. Não “passar” porque o blog cita o CFR — ir ao eCFR.

## Tabela de correções travadas (régua do produto)

| Nunca escreva | Escreva / faça |
|---|---|
| 1. Valor de taxa/cota/cut-off/prazo de fila no corpo | URL oficial + “ler no dia” + data da consulta |
| 2. “Se faltar documento, o USCIS pede RFE” | PA-2026-05: oficial pode **negar sem RFE/NOID**; ônus no requestor (8 CFR 103.2(b)); dossiê completo antes de protocolar · PDF: `https://www.uscis.gov/sites/default/files/document/policy-manual-updates/20260805-EvidentiaryStandards.pdf` |
| 3. Acréscimo postal internacional antigo (além do regulamento) | Só o acréscimo de correio em 8 CFR 103.8(b) — reler eCFR no dia; a política antiga de acréscimo internacional extra **acabou** no PA-2026-05 |
| 4. “Prazo de RFE = o máximo regulatório como se fosse padrão” | 8 CFR 103.2(b)(8)(iv): o regulamento fixa **teto**, não padrão — ler o notice |
| 5. “Advogado BR representa no USCIS / protocola / G-28” (dentro dos EUA) | Dentro: **não** (lista 292.1(a)(1)–(5)). Fora: 292.1(a)(6), discricionário, com permissão prévia e **só** em matéria recebida, julgada e decidida inteiramente em escritório do USCIS no exterior (`1 USCIS-PM D.2`; nenhum no Brasil, conferido em 28/12/2026) · `https://www.ecfr.gov/current/title-8/chapter-I/subchapter-B/part-292` |
| 6. Proibição de representação BR como **absoluta** | Existe a faixa (a)(6); não apagar. O erro inverso também reprova: vendê-la como receita própria do escritório só-OAB no Brasil |
| 7. *Accredited rep* como produto de escritório | Accreditation da **organização** recognized (8 CFR 1292); não há rep autônomo de imigração “avulso” no federal |
| 8. Modelo comercial BR→US como “licença federal” | Não existe categoria CFR; é arquitetura de compliance (direito BR + educação + dossiê + referral) |
| 9. *Notario* / notário BR = attorney | 8 CFR 1.2 define *attorney*; USCIS *Avoid Scams* |
| 10. “Garantimos o visto / green card / prazo” | Proibido; linguagem de risco + ônus do requestor |
| 11. Pagamento adicional do H-1B como parte da **H.R. 1**, ou como “em vigor” ou “morto” | Ele vem da **Proclamação de 19/09/2025** (prorrogada pela de 18/09/2026, 91 FR 60497: https://www.federalregister.gov/d/2026-19554), não da H.R. 1. A orientação que o implementava foi **anulada** em 08/06/2026 (*California v. Mullin*, 1:25-cv-13829, D. Mass.); o 1º Circuito negou a suspensão em 24/07/2026, e o DHS diz que voltará a cobrar se a ordem cair. Conferido em 28/12/2026; reler https://www.uscis.gov/newsroom/alerts/presidential-proclamation-on-restriction-on-entry-of-certain-nonimmigrant-workers. Cada litígio tem objeto próprio: não misturar |
| 12. TPS de país “designado” como vigente | Country page no dia; designado ≠ vigente |
| 13. DACA **inicial** como obtenível | Renovações processadas; iniciais aceitas mas **não** processadas (ordem judicial) — confirmar página USCIS no dia |
| 14. USRAP / refúgio como programa normal | USRAP suspenso (EO); confirmar página USCIS no dia |
| 15. Teste cívico default 2008 (100/10/6) | Default vigente para N-400 novos = regime **2025** — página *Naturalization Interview and Test* no uscis.gov |
| 16. EB-5 com narrativa antiga de patamares | Usar página *About EB-5* vigente (RIA); **nunca** hardcodar o valor — URL |
| 17. “O Policy Manual manda, logo é a lei” | PM não cria right acionável; cascata estatuto→CFR→PM→alerta |
| 18. Verbatim de estatuto “de memória” | Grep em `anexo-ina-estatuto.md` / uscode; sem hit → CHECAR AO VIVO |
| 19. “Com *advance parole* pode sair sem risco de barra” | Falso para saída a partir de 14/08/2026 com mais de 180 dias de UP: `8 USCIS-PM O.5` · PA-2026-21 · https://www.uscis.gov/sites/default/files/document/policy-manual-updates/20261218-UnlawfulPresence.pdf |
| 20. “O eCFR mostra, logo está em vigor” | Checar ordem judicial: F/J/I segue em D/S (`estudante-f-m`); recurso ao BIA segue em 30 dias, provisório; resposta que não recomende protocolar em 10 → **reprova** (`removal-eoir-bia-aao`) |
| 21. “Brasileiro não recebe visto de imigrante” | Pausa anulada em 21/08/2026, com recurso pendente (`imigrante-x-nao-imigrante`); reler no dia |
| 22. “Naturalizou-se americano, perdeu a brasileira” | CF, art. 12, §4º, II (EC 131/2023): o brasileiro nato só perde com pedido expresso · https://www.planalto.gov.br/ccivil_03/constituicao/emendas/emc/emc131.htm |
| 23. Autorização de viagem de menor usada para emigrar | Res. CNJ 131/2011, art. 11: não autoriza residência no exterior, salvo se consignado · https://atos.cnj.jus.br/atos/detalhar/116 |

## 🟡 / GAP — nunca afirmar seco
Itens do corpus em gap (não viram fato categórico):
- Faixas verbatim de estatuto/regulação não capturadas no anexo.
- Regra de prazo fixo de F/J/I: **anulada** em 16/11/2026; D/S continua. O eCFR ainda exibe o texto anulado — não citar 214.2(f)/(j)/(i) atual sem o aviso de `estudante-f-m`.
- Valores de fees não no G-1055 lido no dia.
- PERM/DOL, cancellation 42A/42B — sem captura dedicada.
- **Public charge** e **CSPA** deixaram de ser lacuna pura. Há regra a citar, com releitura no dia:
  - *Public charge*: o regulamento de 2022 (`8 CFR 212.20`–`212.23`) foi **revogado** pela regra final de 20/07/2026 (91 FR 45324, FR 2026-14539), vigente em 18/09/2026; aplica-se a lei e o PA-2026-09 — https://www.uscis.gov/sites/default/files/document/policy-manual-updates/20260818-PublicChargeFinalRule.pdf. Há ações pendentes: checar no dia.
  - CSPA: desde 15/08/2025 o USCIS conta a idade pela tabela ***Final Action Dates*** do Visa Bulletin, e é preciso buscar a residência em até 1 ano da disponibilidade do visto — PA-2025-15: https://www.uscis.gov/sites/default/files/document/policy-manual-updates/20250808-CSPAAgeCalculation.pdf. Cálculo do caso concreto: ⚖️.
- UPL estadual (CA/NY/FL/TX…): tabela por estado ausente → não generalizar.

**Régua do 🟡:** afirma o provado → marca o que falta → diz o que conferir na whitelist → roteia. Nunca vira categórico.

## Metodologia
1. Extrair **todo** número, citação, URL e promessa do rascunho.
2. Rodar os **bloqueios absolutos** (dólar/cota/prazo-processamento/cut-off; citação sem dispositivo; fonte fora do topo).
3. Rodar a **tabela de correções** + lista 🟡/GAP.
4. Grep no anexo quando houver captura; comparar redação.
5. Veredito por item + global.

## Entrega obrigatória final
Tabela:

| Item | Tipo (nº/citação/fonte/promessa) | Veredito | Nota |
|---|---|---|---|
| … | … | CONFIRMADO / CORRIGIR / CHECAR AO VIVO | … |

Global: **PODE SELAR** só com zero CORRIGIR e zero CHECAR pendente bloqueante. Senão → devolve à skill de origem.

## Guard
Nenhuma entrega de imigração sela com número operacional solto, citação órfã, fonte de blog ou texto do eCFR/FR sem checagem de ordem judicial quando houver litígio. Fonte em `context/` + whitelist vence memória do modelo. A Suprema Corte (R1–R4) roda em paralelo no fecho; este validador é a **trava de alucinação**.

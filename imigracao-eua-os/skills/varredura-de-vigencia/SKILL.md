---
name: varredura-de-vigencia
description: "GATE 1 anti-defasagem. Antes de qualquer resposta operacional que toque litígio de pagamentos e políticas (proclamações, holds, H.R. 1/Pub. L. 119-21), TPS, Visa Bulletin, taxas ou regra publicada que um juiz pode ter suspendido, lê a fonte oficial no dia e devolve a data da consulta. Cinco camadas se movem sozinhas por ato do executivo ou da corte — não por lei lenta. eCFR e Federal Register podem exibir texto suspenso, adiado ou anulado: checar texto, vigência, alerta da agência e docket. Use quando for afirmar que uma regra está em vigor, estado de pagamento vacatado, país em TPS, cut-off de fila, fee schedule, processing time, policy alert recente, ou qualquer fato que o treino do modelo possa ter congelado. Nunca responde de memória se a fonte do dia não foi lida."
---

# VARREDURA-DE-VIGÊNCIA ⭐ GATE 1 — anti-defasagem

> **Camada C1 · Fundação.** Frentes: 👤 imigrante · 💼 comercial · ⚖️ advogado.
> Roda **antes** de qualquer skill operacional afirmar estado de fato móvel.
> Análogo do `varredura-jurisprudencial-pre-tese` do bancário: aqui o risco não é tese vencida — é **lei/política que mudou por ato do executivo (ou liminar) na semana passada**, e o modelo responde desatualizado **com confiança**.

## Quando ativar (obrigatório)

Antes de afirmar qualquer item destas **cinco camadas móveis**. Se a resposta tocar uma delas e a fonte do dia **não** foi lida → **não afirmar**; declarar a lacuna.

| # | Camada | O que muda sozinho | Onde ler **no dia** |
|---|---|---|---|
| 1 | Litígio de pagamentos e políticas (proclamações, *holds*, H.R. 1 / Pub. L. 119-21) | vacatur, stay, apelação, intenção do DHS de cobrar | https://www.uscis.gov/newsroom/alerts |
| 2 | Terminações / designações de TPS | *designado* ≠ *vigente*; data de fim por país; revisão judicial muito estreita | country page do país em https://www.uscis.gov (buscar "TPS [país]") |
| 3 | Visa Bulletin | cut-offs e datas de *final action* / *filing* mudam por mês, por desenho | https://travel.state.gov (Visa Bulletin do mês corrente) |
| 4 | Taxas (fee schedule) | G-1055 e fees da Pub. L. 119-21 ajustam; páginas de form podem exibir trechos defasados | https://www.uscis.gov/g-1055 |
| 5 | Ordem judicial sobre regra publicada | juiz suspende, adia ou anula regra que o eCFR e o *Federal Register* continuam exibindo | alerta da agência (inclusive arquivado) + docket do caso |

Fontes de topo **e só elas** para esta varredura: `uscis.gov` · `travel.state.gov` · `ecfr.gov` · `federalregister.gov` · `dhs.gov` · `uscode.house.gov` · `justice.gov/eoir` · `govinfo.gov` · `ice.gov` · `supremecourt.gov` · `uscourts.gov` (tribunais federais e PACER). Os dois últimos entram como **docket judicial oficial**: provam o que o juiz decidiu e em que pé está o caso. `usembassy.gov` entra só para **informação consular** do DOS publicada pela embaixada. Blog, escritório e agregador **não** contam como fonte. Cópia de decisão em site de terceiro é **cópia não oficial**: serve para localizar o caso, nunca para confirmar.

## Por que existe (as travas que esta skill materializa)

- **TRAVA 3** do corpus: taxa, cota e cut-off **nunca** hardcoded no corpo de skill — só URL + leitura no dia.
- **TRAVA 4**: a camada 1 reúne casos distintos, com origens distintas (proclamação, memorando, H.R. 1). Liminar muda de estado. Afirmar "em vigor" **ou** "morto" sem reler o alerta do dia é erro.
- **TRAVA 7**: "designado" ≠ "vigente" em TPS/humanitário. A skill checa a *country page* no dia — nunca de memória.
- **TRAVA 8**: o site do USCIS **não é a lei**; a varredura captura o **estado de política/alerta** e a data, e a cascata de autoridade fica com `mapa-normativo-eua`.
- **Texto publicado ≠ texto em vigor**: o eCFR e o *Federal Register* mostram o que a agência publicou. Eles podem continuar exibindo regra que um juiz suspendeu, adiou ou anulou (camada 5).

## Protocolo (ordem fixa)

1. **Identificar** quais das 5 camadas a resposta toca (pode ser mais de uma). Se a resposta se apoia em **regra recente** (CFR alterado, *final rule*, IFR, memorando), a camada 5 **sempre** entra.
2. **Abrir a URL oficial** da tabela (WebFetch / ferramenta de leitura). Não usar cache de sessão antiga se o usuário pedir estado atual.
3. **Registrar na saída**:
   - URL consultada;
   - **data da consulta** (dia civil da leitura);
   - trecho ou título do alerta/página que sustenta a afirmação;
   - se a página não carregou ou ficou bloqueada → **declarar falha de leitura**.
4. **Só então** afirmar o estado. Se não leu → **não afirma de memória**. Diz: *"não pude confirmar na fonte oficial nesta data; o estado depende de [URL]; releia antes de protocolar/orçar."*
5. Se a camada for a **1** ou a **5**, **não misturar os litígios** (ver seções abaixo). Nomear o caso, o objeto e a origem da regra atacada.

## Camada 1 — Pagamentos e políticas em litígio (casos distintos, origens distintas)

⛔ Nem todo litígio recente é "da H.R. 1". Conferido em 28/12/2026 (reler no dia):

| Objeto | De onde vem a regra | Estado | Fonte |
|---|---|---|---|
| Pagamento em certos H-1B | **Proclamação** de 19/09/2025 (não é H.R. 1), prorrogada por proclamação de 18/09/2026 até 21/09/2027 (91 FR 60497) | *Guidance* anulada em 08/06/2026 (*California v. Mullin*, 1:25-cv-13829, D. Mass.); em 24/07/2026 o 1º Circuito negou suspender essa ordem; o DHS declara que ainda pretende cobrar se a ordem cair | https://www.uscis.gov/newsroom/alerts/presidential-proclamation-on-restriction-on-entry-of-certain-nonimmigrant-workers · https://www.federalregister.gov/d/2026-19554 |
| *Holds* de casos por nacionalidade: PM-602-0192, PM-602-0194 e PA-2025-26 | **Proclamações** 10949 e 10998 (não é H.R. 1) | Anulados para toda a agência em 05/06/2026, sentença em 11/06/2026 (*Dorcas v. USCIS*, 26-cv-00132, D.R.I.); outra ordem, de 24/08/2026, manda julgar no curso normal e certifica classe, sujeita a recurso (*Red Eagle Law v. Edlow*, 26-cv-04850, N.D. Cal.) | https://www.uscis.gov/newsroom/alerts/court-order-on-hold-policies · https://www.uscis.gov/newsroom/alerts/recent-court-order-on-hold-policies |
| Rerrevisão de benefícios **já aprovados** (*Comprehensive Re-Review*) de nacionais dos países listados | Mesmos memorandos | O 1º Circuito a **liberou** provisoriamente em 14/08/2026, só para quem entrou em 20/01/2021 ou depois (recurso do caso *Dorcas*, nº 26-1703) | https://www.ca1.uscourts.gov/sites/ca1/files/opnfiles/26-1703P-01A.pdf |
| *Hold* da loteria de vistos (PM-602-0193) | Memorando do USCIS | Anulado **temporariamente** em 28/08/2026 (*Medani v. Trump*, 26-cv-6332, N.D. Cal.) | https://www.uscis.gov/newsroom/alerts/court-order-on-diversity-immigrant-visa-program-hold-policy |
| Consequências de não pagar a *Annual Asylum Fee* (AAF) no USCIS | **H.R. 1** / Pub. L. 119-21 | Suspensas provisoriamente em 05/08/2026 (*Venezuelan Ass'n of Mass. v. USCIS*, 26-cv-13038, D. Mass., Dkt. 53). A ordem negou o resto do pedido. A **taxa continua devida** — skill `asilo` | https://www.uscis.gov/i-589 · ordem: https://www.govinfo.gov/content/pkg/USCOURTS-mad-1_26-cv-13038/pdf/USCOURTS-mad-1_26-cv-13038-1.pdf |

Ordens posteriores a essas datas: **não confirmado; checar** alerta e docket.

Regras de saída:

- Vacatur de um memorando **não** é "toda a H.R. 1 caiu". Stay parcial **não** é morte da lei.
- Liminar **muda de estado**. Toda skill que toque pagamento, *hold* ou requisito da H.R. 1 **relê** https://www.uscis.gov/newsroom/alerts **no dia** e devolve a data. O DHS pode declarar intenção de cobrar se a ordem for derrubada — isso **não** autoriza afirmar vigência plena sem o alerta atual.

## Camada 2 — TPS e humanitário móvel

- Páginas de TPS listam países; **terminação** e data de fim alteram o que o cliente pode renovar ou estender.
- Não conte com litígio para reabrir um país: `8 U.S.C. 1254a(b)(5)(A)` exclui revisão judicial das decisões sobre designação, terminação e extensão, e *Mullin v. Doe*, nº 25-1083 (Suprema Corte, 25/06/2026), aplicou isso às contestações não constitucionais (https://www.supremecourt.gov/opinions/25pdf/609us1r60_7mip.pdf). O USCIS cita a decisão nos avisos de terminação: https://www.uscis.gov/humanitarian/temporary-protected-status
- ⛔ Proibido: "Haiti/Síria/Iêmen ainda têm TPS" (ou o inverso) **de memória**.
- ✅ Obrigatório: abrir a *country page* do país e citar o status **com data de consulta**.
- Mesma disciplina para DACA (iniciais vs renovações), USRAP e outros programas cujo hub USCIS avisa suspensão/processamento limitado — sempre a página oficial do programa no dia.

## Camada 3 — Visa Bulletin

- Cut-offs **não** são capturados em skill. A skill manda o link do mês e, se a resposta for estratégica (ajustar vs consular, fila F/EB), **lê o bulletin do mês corrente**.
- Se `travel.state.gov` bloquear a leitura automatizada → declarar o bloqueio; **não inventar** *final action date*.

## Camada 4 — Taxas (G-1055)

- Fonte canônica do fee schedule: https://www.uscis.gov/g-1055
- ⛔ Proibido copiar valor em dólar de treino, de página antiga de form, ou de índice de busca.
- ⚠️ Armadilhas vivas do corpus: páginas de form e hubs antigos podem exibir valores pré-reforma. A skill **não** usa o valor da página do form se o G-1055 disser outra coisa — e **não** imprime o número na skill; manda ler o G-1055 no dia.
- Fees da Pub. L. 119-21 / AAF: se o notice individual ou o G-1055 não confirmarem, **não inventar**.

## Camada 5 — Ordem judicial sobre regra publicada

O eCFR e o *Federal Register* registram o que a agência **publicou**. Quando um juiz suspende (*stay*), adia (*postpone*) ou anula (*vacate*) a regra, o texto pode continuar lá, sem nota. Ler só o CFR leva a afirmar como vigente uma regra que não produz efeito.

**Ordem de checagem (fixa):**

1. **Texto** — o que diz o dispositivo no eCFR ou o ato no *Federal Register*.
2. **Datas de vigência** — *DATES* do ato: já começou? vale para protocolos a partir de quando?
3. **Alerta da agência** — topo da página do formulário ou programa, https://www.uscis.gov/newsroom/alerts, https://www.justice.gov/eoir e https://www.ice.gov/sevis/whats-new. O alerta pode ter ido para `uscis.gov/archive`: alerta **arquivado não significa** que a ordem caiu nem que continua; só diz que é preciso ir ao docket.
4. **Docket** — site do tribunal (`*.uscourts.gov`), PACER (https://pacer.uscourts.gov) ou https://www.supremecourt.gov. Ver a última ordem, o alcance (todos, classe, só as partes) e se há recurso.

**Casos que mostram o risco** (conferido em 28/12/2026; reler no dia):

| Regra que aparece publicada | O que o juiz fez | Leitura correta |
|---|---|---|
| Prazo fixo de admissão para F, J e I (91 FR 44976, de 17/07/2026), no lugar de *duration of status* (D/S) | **Anulada** em 16/11/2026: *Presidents' Alliance v. DHS*, 26-cv-13799 (D. Mass.) | Segue a admissão por D/S. O DHS avalia próximos passos. https://www.uscis.gov/i-539 · sentença: https://www.govinfo.gov/content/pkg/USCOURTS-mad-1_26-cv-13799/pdf/USCOURTS-mad-1_26-cv-13799-1.pdf |
| Prazo de 10 dias, em regra, para apelar ao BIA (30 em certas decisões de asilo), `8 CFR 1003.38(b)` (FR 2026-23320, de 17/11/2026) | Vigência **adiada** em 16/12/2026, até o mérito: *Amica Center v. EOIR*, 1:26-cv-00696 (D.D.C.), Dkt. 68: https://ecf.dcd.uscourts.gov/cgi-bin/show_public_doc?2026cv0696-68 | O prazo de 30 dias segue, **provisoriamente**; por prudência, protocolar em 10 — skill `removal-eoir-bia-aao`. Regra: https://www.govinfo.gov/content/pkg/FR-2026-11-17/pdf/2026-23320.pdf |
| Rejeição do I-589 por falta da AAF, `8 CFR 106.2(c)(15)` e `208.3(c)(6)` | Aplicação das consequências pelo USCIS **suspensa** em 05/08/2026, até o mérito (Dkt. 53, camada 1) | A taxa continua devida; a suspensão não vale para o tribunal de imigração — skill `asilo`. Alerta já arquivado: https://www.uscis.gov/archive/court-issues-administrative-stay-of-certain-uscis-policies |

**Regras de saída:**

- Descrever ordem provisória **como provisória**: caso, número, tribunal, data e alcance.
- Se não abriu o alerta **nem** o docket, ou se o alerta está arquivado ou não existe **e** o docket não foi aberto → resultado **PARCIAL**, com a frase: *"o texto publicado diz X; não confirmei se há ordem judicial que o suspenda."*
- Se a única cópia da decisão está em site de terceiro → dizer **cópia não oficial** e mandar conferir no docket.
- Na dúvida entre dois prazos, orientar pelo **mais curto**. Na dúvida sobre taxa, orientar a **pagar no prazo**.

## Formato de saída obrigatório

Toda resposta operacional que passou por este gate inclui um bloco legível:

```text
## Varredura de vigência
- Data da consulta: AAAA-MM-DD
- Camadas tocadas: [1 pagamentos/políticas em litígio | 2 TPS | 3 VB | 4 taxas | 5 ordem judicial sobre regra]
- Camada 5, se tocada: texto [ok] · vigência [data] · alerta [URL/arquivado/nenhum] · docket [caso, nº, última ordem | não aberto]
- Fontes lidas:
  - <URL> — <título ou achado em 1 linha>
- Resultado: CONFIRMADO | PARCIAL | FALHA DE LEITURA
- Se FALHA/PARCIAL: o que NÃO pode ser afirmado até releitura
```

## O que esta skill **não** faz

- Não substitui `trava-de-representacao` (GATE 2).
- Não cria direito: Policy Alert e página de notícias **não** são o estatuto (`mapa-normativo-eua`).
- Não promete prazo de processamento (mesmo lendo a página de *processing times* — se citar, só com URL + data, nunca como garantia).
- Não inventa resultado de litígio "provável".

## Encadeamento

- **Antes:** `imigracao-master` / triagem identifica o tema.
- **Junto:** se a frente for 💼 ou ⚖️, em seguida `trava-de-representacao`.
- **Depois:** skills de categoria (H, TPS, green card, asilo…) só afirmam o que este gate liberou.

## Guard (inviolável)

1. **Sem fonte do dia + data de consulta = sem afirmação operacional** sobre as 5 camadas.
2. **Zero número de taxa, cota ou cut-off** no corpo desta skill e nas saídas geradas a partir de memória — só URL + o que a página do dia mostrar (e a data).
3. **Não misturar** os litígios da camada 1 nem atribuir à H.R. 1 o que vem de proclamação (pagamento do H-1B, *holds*).
4. **Não** dizer "segundo o site do USCIS" como se fosse a lei — dizer "alerta/página USCIS de [data], sujeito a [estatuto/regra]".
5. Default no incerto: **declarar gap** e mandar reler a URL — nunca completar com o treino do modelo.
6. **eCFR e Federal Register não bastam** para dizer "está em vigor": texto → vigência → alerta → docket, nessa ordem.

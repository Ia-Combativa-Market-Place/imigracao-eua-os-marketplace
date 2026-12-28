---
name: n400-elegibilidade
description: "Elegibilidade ao Form N-400: via geral de 5 anos (INA 316 / 8 U.S.C. 1427 + 8 CFR 316.2) versus via de 3 anos do cônjuge de cidadão (INA 319(a) / 8 CFR 319.1). Continuous residence, physical presence, GMC, early filing de 90 dias, edição do formulário, investigação de vizinhança, inglês/civics e Oath. Use quando o LPR pergunta se já pode naturalizar, qual via cabe, ou se o casamento com cidadão encurta o prazo. Não inventa taxa nem processing time — só URL. Encadeia residencia-e-presenca, bom-carater-gmc e teste-civico-2025."
---

# N-400 ELEGIBILIDADE — 5 anos × 3 anos (cônjuge)

> **Camada C6 · Naturalização.** Frentes: 👤 imigrante · ⚖️ advogado.  
> Anexos: `context/anexo-naturalizacao.md` · `context/anexo-ina-estatuto.md`.  
> Gates: `varredura-de-vigencia` (taxa G-1055 no dia) · `trava-de-representacao` (quem pode assinar G-28 no N-400 adjudicado **dentro** dos EUA).

## O que é

O **N-400** (*Application for Naturalization*) pede a cidadania americana a quem já é **LPR** (*lawful permanent resident*). Duas vias principais deste skill:

| Via | Estatuto / reg. | Quem |
|---|---|---|
| **5 anos** (geral) | INA 316 · `8 U.S.C. 1427` · `8 CFR 316.2` | LPR em geral |
| **3 anos** (cônjuge de USC) | INA 319(a) · `8 CFR 319.1` | LPR casado e em *marital union* com cidadão americano |

Form e instruções: https://www.uscis.gov/n-400  
**Edição do N-400 (conferido em 28/12/2026; reler no dia):** a edição **01/30/26**, publicada em 17/12/2026, é a **única aceita a partir de 19 de janeiro de 2027**. Até lá a edição 01/20/25 ainda é aceita. Edição antiga enviada online ou postada em 19/01/2027 ou depois é **rejeitada**.  
A edição nova pede **todos os perfis de redes sociais dos últimos 5 anos**, inclusive contas inativas ou apagadas (Item 12). Instruções: https://www.uscis.gov/sites/default/files/document/forms/n-400instr.pdf  
Hub 5 anos: https://www.uscis.gov/citizenship/learn-about-citizenship/citizenship-and-naturalization/i-am-a-lawful-permanent-resident-of-5-years  
Hub 3 anos: https://www.uscis.gov/citizenship/learn-about-citizenship/citizenship-and-naturalization/i-am-married-to-a-us-citizen  
Estatuto: https://uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title8-section1427  
eCFR Part 316: https://www.ecfr.gov/current/title-8/chapter-I/subchapter-C/part-316  
eCFR Part 319: https://www.ecfr.gov/current/title-8/chapter-I/subchapter-C/part-319

**Ônus da prova:** o applicant ( `8 CFR 316.2(b)` ) — preponderância da evidência. Dossiê **completo antes** de protocolar (TRAVA 2 / PA-2026-05: o oficial pode **negar sem RFE/NOID**).

---

## Via de 5 anos — `8 CFR 316.2(a)` + `8 U.S.C. 1427(a)`

O alien deve estabelecer, em síntese operacional (lista oficial das páginas de cidadania + regulamento):

1. **Idade** ≥ 18 anos no filing.  
2. **LPR** — *lawfully admitted for permanent residence*.  
3. **Continuous residence** nos EUA por **pelo menos 5 anos** após o LPR, até o filing (e continua até a admissão à cidadania — `316.2(a)(6)`).  
4. **Physical presence** de **pelo menos 30 months** nos 5 anos imediatamente anteriores ao filing.  
5. **Jurisdição local:** residiu ≥ **3 months** no State ou *Service district* com jurisdição sobre o local de residência real (imediatamente antes do filing, ou, em *early filing*, antes do exame se a janela de 3 meses cair no período estatutário).  
6. **GMC** (*good moral character*) em todo o período relevante — tipicamente os 5 anos até o Oath (skill `bom-carater-gmc`).  
7. **Apego** aos princípios da Constituição e disposição favorável à ordem dos EUA.  
8. Não ser pessoa descrita em INA 314 (desertores / evasão de serviço militar — ver `316.2(a)(8)`).  
9. **Inglês** (falar/ler/escrever) e **civics** — salvo isenção (skill `teste-civico-2025` + entrevista).  
10. Prestação do **Oath of Allegiance** (skill `entrevista-e-juramento`).

⛔ Continuous residence **≠** physical presence. Detalhe e quebras por viagem: skill `residencia-e-presenca`.

---

## Via de 3 anos — cônjuge de cidadão (`8 CFR 319.1`)

Além de LPR e dos requisitos gerais de naturalização (exceto as faixas de 5 anos substituídas):

| Requisito | Conteúdo |
|---|---|
| Continuous residence | **≥ 3 anos** após LPR (`319.1(a)(2)`) |
| Physical presence | **≥ 18 months** no total (`319.1(a)(4)`) |
| *Marital union* | Vivendo em união marital com o cônjuge **cidadão** pelos **3 anos** que antecedem o **protocolo** (INA 319(a) · `12 USCIS-PM G.3`); o cônjuge **foi cidadão** durante todo esse período. Do protocolo ao Oath: casamento **legalmente válido** (ver nota abaixo) |
| GMC | Período estatutário de **3 anos** (até o Oath) |
| Jurisdição local | Mesma lógica de 3 months (`319.1(a)(5)`) |
| Continuity pós-filing | Residência contínua dos EUA do filing até a admissão (`319.1(a)(6)`) |

**Nota — regulamento × estatuto.** O `8 CFR 319.1(a)(3)` ainda fala em 3 anos antes do **exame**. O USCIS aplica a **lei**, que conta do **protocolo**: *"The corresponding regulation conflicts with the statute"* (`12 USCIS-PM G.3` — https://www.uscis.gov/policy-manual/volume-12-part-g-chapter-3). Em peça, citar os dois e dizer qual o USCIS segue.

### *Marital union* — o que quebra a via

`8 CFR 319.1(b)`:

- **Divórcio, morte ou expatriação** do cônjuge cidadão **antes** da admissão à cidadania → **inelegível** sob 319(a). Casar de novo com outro cidadão **não** “restaura” a elegibilidade da petição antiga.  
- **Separação legal** quebra a continuidade da união.  
- Separação **informal** = análise caso a caso.  
- Separação **involuntária** (serviço militar, demanda ocupacional essencial) **não** impede, se a união marital permanece.  
- **Exceção — vítima de violência:** cônjuge ou ex-cônjuge que obteve a residência como vítima de agressão ou crueldade extrema do cidadão americano é dispensado de estar casado no protocolo, da união marital e da cidadania do cônjuge (INA 319(a) · `12 USCIS-PM G.3`). Não fechar a via de 3 anos sem fazer essa pergunta, com cuidado.

**Nunca esteve nos EUA:** `319.1(c)` — se o cônjuge alien **nunca** esteve nos EUA, a via 319.1 **não** se estabelece só por união marital no exterior.

**INA 319(b)** (cônjuge de USC em emprego qualificado no exterior): regime **distinto** (sem o mesmo pacote 3 anos/18 meses). Não misturar com 319(a) sem reler a página USCIS e o estatuto no dia.

---

## Early filing — 90 dias de calendário

A página do N-400 permite protocolar até **90 calendar days** **antes** de completar o continuous residence exigido, se a base for:

- LPR de pelo menos 5 anos; **ou**  
- LPR de pelo menos 3 anos **e** casado com cidadão americano.

Fonte: https://www.uscis.gov/n-400  

⛔ Early filing só deixa em aberto o **tempo de residência contínua**. Na via de 3 anos o USCIS é expresso: *"All other requirements for naturalization must be met at the time of filing"* (`12 USCIS-PM G.3`), inclusive os 3 anos de união marital e a physical presence. Na via de 5 anos, a `12 USCIS-PM D.6` também antecipa só a residência contínua (https://www.uscis.gov/policy-manual/volume-12-part-d-chapter-6). Se os 3 meses no distrito ainda não estiverem completos, a jurisdição é medida nos 3 meses antes do **exame**. ⛔ Não protocolar “no escuro” se viagens longas ou GMC estiverem no fio — skill `residencia-e-presenca` e `bom-carater-gmc` primeiro.

---

## Investigação de vizinhança — retomada em 22/08/2025 (PM-602-0189) e levada ao Policy Manual em 25/08/2026 (PA-2026-10)

`12 USCIS-PM B.2` — https://www.uscis.gov/policy-manual/volume-12-part-b-chapter-2 · https://www.uscis.gov/sites/default/files/document/policy-manual-updates/20260825-InvestigationsForNatzEligibility.pdf · base: INA 335(a)

- Acabou a dispensa geral. Salvo dispensa no caso, a investigação vale para **todos**, em geral **antes da entrevista**, e pode ocorrer até o Oath. Alcança pedidos **novos e pendentes**.  
- **Pelo menos duas cartas** junto com o N-400 ajudam o USCIS a decidir se dispensa. São **opcionais**. De preferência assinadas por **cidadãos americanos** que conheçam a pessoa: vizinhos, empregadores, colegas.  
- ⛔ Carta de **familiar** não é considerada.  
- Não ter cartas **não** prova, por si, falta de GMC, mas pode pesar na decisão de investigar.  
- ⛔ Não prometer dispensa.

## Endereço — avisar em 10 dias

Mudou de endereço durante o processo, ou mesmo sem processo: avisar o **USCIS** em **10 dias** (INA 265 · `8 CFR 265.1`). Aviso ao correio (USPS) não vale. Ver `linha-do-tempo-do-caso`.

---

## O que esta skill **não** resolve sozinha

| Tema | Skill |
|---|---|
| Quebra de residência por viagem / N-470 | `residencia-e-presenca` |
| GMC, voto ilegal, DMV, crime | `bom-carater-gmc` |
| Qual teste cívico (2025 vs 2008) | `teste-civico-2025` |
| Entrevista, Oath, mito da dupla cidadania | `entrevista-e-juramento` |
| N-400 negado | `negativa-n336-i290b` |
| Taxa do N-400 / reduced fee / waiver | **Só** https://www.uscis.gov/g-1055 + página do form no dia (`varredura-de-vigencia`). Pedido de taxa reduzida ou de isenção exige N-400 **em papel**. Desde 28/10/2025 o pagamento é **eletrônico**: cartão, ou débito em conta pelo G-1650, com exceção pelo G-1651 (https://www.uscis.gov/sites/default/files/document/policy-manual-updates/20250829-ElectronicPayments.pdf) |
| Quem representa no USCIS | `trava-de-representacao` |

---

## Checklist rápido 👤

```text
[ ] Sou LPR? Desde quando (data do green card / admissão)?
[ ] Via: 5 anos geral OU 3 anos com cônjuge USC + marital union intacta?
[ ] Completei (ou estou a ≤90 dias de) continuous residence da via?
[ ] Physical presence: ≥30 meses (5y) ou ≥18 meses (3y)?
[ ] ≥3 meses no state/district atual?
[ ] Viagens >6 meses / ≥1 ano? → residencia-e-presenca
[ ] Histórico criminal, impostos, pensão, voto, DMV? → bom-carater-gmc
[ ] Estudo civics **2025** (N-400 novo)? → teste-civico-2025
[ ] Edição do N-400 conferida HOJE em uscis.gov/n-400 (01/30/26 é a única a partir de 19/01/2027)
[ ] Lista de redes sociais dos últimos 5 anos, inclusive contas apagadas
[ ] Pelo menos 2 cartas de quem me conhece (não familiares; de preferência cidadãos)
[ ] Via 3 anos: união marital nos 3 anos ANTES do protocolo?
[ ] Mudei de endereço? USCIS avisado em 10 dias
[ ] Dossiê documental completo ANTES de protocolar (TRAVA 2)
```

## Entrega ⚖️

1. Identificar a via e o **dies a quo** do LPR.  
2. Linha do tempo de residência/presença + red flags de abandono.  
3. GMC screen (incluindo checklist eleitoral/DMV).  
4. Conferir a **edição** do N-400 no dia, reunir as cartas para a investigação de vizinhança e só então montar o formulário; G-28 **somente** se o representante está na lista de `8 CFR 292.1` aplicável **dentro** dos EUA.  
5. Zero valor em dólar / processing time no corpo da peça de orientação — URL + data da consulta.

## Guard

1. **5 anos** e **3 anos** são vias **distintas**; 3 anos exige união marital + cidadania do cônjuge no período.  
2. Continuous residence ≠ physical presence — nunca “só contar dias”.  
3. Policy Manual **não** é lei (`mapa-normativo-eua`); citar estatuto/CFR e URL.  
4. **Nenhum** fee, cota ou processing time hardcoded — G-1055 e ferramenta de times no dia.  
5. Representação BR: linha geográfica — `trava-de-representacao`.  
6. Edição do formulário, investigação de vizinhança e forma de pagamento são **fatos móveis**: reler no dia.  
7. União marital: contar do **protocolo**, não do exame.

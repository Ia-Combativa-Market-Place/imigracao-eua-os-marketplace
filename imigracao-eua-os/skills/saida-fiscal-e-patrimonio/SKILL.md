---
name: saida-fiscal-e-patrimonio
description: "Saída fiscal e patrimônio que fica no Brasil quando o cliente emigra. Caminho RFB: comunicação de saída definitiva + Declaração de Saída Definitiva do País (DSDP) + comunicação a fontes pagadoras (IN RFB 208/2002 e correlatas). Traz os prazos oficiais e o efeito do atraso. Zero valor e zero alíquota no corpo. Fora de escopo declarado: bitributação BR-EUA, FATCA/FBAR, exit tax americano (lacunas do corpus). Frentes 👤💼⚖️."
---

# SAÍDA-FISCAL-E-PATRIMÔNIO — DSDP · comunicação · o que fica no BR

> **Camada C8 · Ponte Brasil.** Frentes: 👤 imigrante · 💼 comercial · ⚖️ advogado (tributário/civil BR).  
> ⛔ **Nenhum valor, nenhuma alíquota** nesta skill — só o **caminho**, os **prazos legais** e a **URL** oficial.  
> ⛔ **Fora de escopo (lacuna assumida do corpus):** bitributação BR–EUA, FATCA/FBAR, *exit tax* / *covered expatriate* IRS. Remeter a **especialista** (tributarista internacional / counsel US tax).

## O que o cliente precisa entender (👤)

- Ter *green card*, visto longo ou morar fora **não** "fecha" automaticamente o IRPF brasileiro.  
- **Saída fiscal** (comunicação + DSDP) é regime da **Receita Federal do Brasil**.  
- O MRE registra que a saída definitiva **produz efeitos fiscais** e **não** impede, por si, o acesso a serviços consulares — ler a página MRE no dia:  
  https://www.gov.br/mre/pt-br/assuntos/portal-consular/saida-fiscal-definitiva-do-brasil  

---

## Caminho oficial (RFB) — sem valores

Fontes a **abrir no dia** (prazos conferidos em 28/12/2026; valor nunca):

| Passo | O quê | URL |
|---|---|---|
| 1 | **Comunicar** a saída definitiva do país | https://www.gov.br/pt-br/servicos/comunicar-saida-definitiva-do-pais |
| 2 | **DSDP** — Declaração de Saída Definitiva do País (DIRPF em razão da saída / condição de não residente) | https://www.gov.br/receitafederal/pt-br/assuntos/meu-imposto-de-renda/preenchimento/dsdp |
| 3 | **Pagar** o IR apurado **conforme** as regras e o sistema do dia (⛔ sem alíquota aqui) | orientações na página DSDP / e-CAC |
| 4 | **Avisar fontes pagadoras** para retenção correta na condição de não residente | serviço gov.br + IN aplicável |

Legislação de referência citada nos serviços RFB: **IN RFB nº 208/2002** e correlatas de DIRPF — buscar o texto atualizado em:

- https://www.gov.br/receitafederal  
- normas oficiais da RFB (portal de legislação da Receita)

### Prazos e efeito do atraso (conferido em 28/12/2026)

Fontes: https://www.gov.br/pt-br/servicos/comunicar-saida-definitiva-do-pais · nota da RFB de outubro de 2025: https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2025/outubro/receita-federal-alerta-para-fake-news-sobre-rastreamento-de-brasileiros-que-passaram-a-residir-no-exterior/ne-saida-definitiva-do-pais.pdf · MRE: https://www.gov.br/mre/pt-br/assuntos/portal-consular/saida-fiscal-definitiva-do-brasil/saida-fiscal-definitiva-do-brasil-orientacoes-para-brasileiros-no-exterior

| Ponto | Regra |
|---|---|
| **Comunicação** (CSDP) — saída **permanente** | Da **data da saída** até o **último dia de fevereiro** do ano seguinte |
| **Comunicação** (CSDP) — saída **temporária** que se prolongou | Da **data em que vira não residente** (dia seguinte aos 12 meses consecutivos fora) até o último dia de fevereiro do ano seguinte **a essa data**. Ex.: saiu em 2025, virou não residente em 2026 → até fevereiro de 2027 |
| **Declaração** (DSDP) | No ano seguinte ao da saída definitiva **ou** ao da caracterização como não residente, no prazo da declaração anual; imposto em **quota única** |
| Saiu em definitivo **sem comunicar** | Vira não residente depois de **12 meses consecutivos** fora; até lá segue tratado como residente |
| Perdeu o prazo, não residente há **menos de 6 anos** | A CSDP não é mais aceita; entrega-se a **DSDP**, com multa por atraso (valor: só na fonte) |
| Não residente há **mais de 6 anos**, sem comunicar | Só regularização do **CPF** |
| Empresa no Brasil | Não residente **não** pode ser **MEI**, nem **titular ou sócio** de empresa do **Simples** (LC 123, art. 17, II: https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp123.htm). A nota da RFB inclui também o **administrador**, que a lei não cita: conferir. Resolver **antes** da saída |

Definição operacional (RFB, página DSDP — reler no dia): a DSDP é a declaração de imposto de renda de quem deixa o país com **ânimo definitivo** (não pretende voltar a residir no Brasil) ou se enquadra como **não residente**.

---

## Patrimônio que **fica** no Brasil

A skill **mapeia temas** e **encaminha** — não liquida tributo:

| Tema | O que fazer |
|---|---|
| Imóveis, aluguéis, venda | Renda de fonte BR na não residência; retenção; escritura — tributarista BR |
| Participações societárias / holding | Não residente não pode ser MEI, nem titular ou sócio de empresa do Simples (administrador: ver tabela acima): checar antes de sair. Reorganização, ITCMD, ITBI se integralização — skills da família holding/imobiliário/tributário **BR**, não imigração US |
| Contas, aplicações, previdência | Comunicação a instituições; condição de não residente |
| Procurações / administração | Cadeia cartorária (`cadeia-documental-br` · `apostila-de-haia` se for usar no exterior) |
| Sucessão | Planejamento sucessório BR **≠** *estate tax* US (fora de escopo desta skill) |

⛔ Não misturar "emigrou" com "já resolveu inventário/ITCMD". São frentes distintas.

---

## Protocolo

1. **Ânimo / fato gerador:** saída definitiva vs ausência temporária — a classificação fiscal é da RFB; a skill **não** rotula o cliente sem os critérios oficiais da página do dia.  
2. Abrir as URLs RFB/gov.br acima e registrar **data da consulta**.  
3. Checklist de atos: comunicação → DSDP → fontes pagadoras → (se houver) regularização de pendências no e-CAC.  
4. Separar **fiscal BR** de **imigração US** (duas linhas no contrato comercial).  
5. Se aparecer bitributação, FATCA, FBAR, *exit tax* US → **declarar fora de escopo** e referir especialista.  
6. Zero inventar multa, alíquota ou valor de DARF. Prazo: só os da tabela acima, relidos na fonte no dia.

### Formato de saída

```text
## Saída fiscal e patrimônio (BR)
- Data da consulta RFB: AAAA-MM-DD
- URLs lidas:
  - comunicação: …
  - DSDP: …
- Tipo de saída: permanente | temporária
- Data da saída: AAAA-MM-DD
- Data em que virou não residente, se temporária (após 12 meses fora): AAAA-MM-DD
- Prazo da comunicação (permanente: conta da data da saída; temporária: da data em que virou não residente): AAAA-MM-DD | dentro do prazo? sim | não
- Passos aplicáveis: [ ] comunicar [ ] DSDP [ ] fontes pagadoras [ ] MEI/Simples [ ] CPF
- Patrimônio que permanece no BR: (lista factual do cliente — sem valor de tributo)
- ⛔ Fora de escopo: bitributação · FATCA/FBAR · exit tax US
- ⛔ Nenhum valor/alíquota nesta saída
- Encaminhamento: tributarista BR | counsel US tax (se o cliente insistir no gap)
```

---

## As 3 frentes

| Frente | Entrega |
|---|---|
| 👤 | Entende o **caminho** e as URLs; sabe que visto/green card **não** substitui a RFB |
| 💼 | SKU legítimo: **pacote de saída fiscal BR** (comunicação + DSDP + orientação a fontes) — precifica o **serviço**, não o imposto |
| ⚖️ | Executa/acompanha DSDP e comunicações; coordena patrimônio (holding, ITCMD, ITBI) **sem** se passar por *immigration counsel* nem por tax counsel US nos gaps |

---

## Fora de escopo (obrigatório declarar)

Conforme **ACHADOS-CORPUS** (gap 13) e a régua do plugin:

1. **Tratado / bitributação** Brasil–EUA  
2. **FATCA / FBAR** e obrigações de *U.S. person*  
3. ***Exit tax*** e regras de *covered expatriate* (IRS)  
4. Planejamento de *estate tax* americano  

Esses temas **não** são preenchidos com treino do modelo. A skill **nomeia a lacuna** e para.

---

## Guard (inviolável)

1. **Zero** valor em R$ ou US$, **zero** alíquota, **zero** multa numérica.  
2. Só **caminho, prazo legal + URL RFB/gov.br** (+ data).  
3. Marcar bitributação / FATCA / exit tax US como **fora de escopo**.  
4. Não confundir saída fiscal BR com abandono de residência imigratória US.  
5. Entrega 💼/⚖️ de imigração US continua sob `trava-de-representacao`.  
6. IN 208/2002 e correlatas: citar e mandar ler o texto oficial atualizado — não parafrasear artigo de alíquota.

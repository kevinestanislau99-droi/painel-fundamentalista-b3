# Painel Fundamentalista B3

Saúde financeira das empresas abertas brasileiras, de 2016 a 2025 nas análises setoriais e desde 2010 no modelo de crédito, a partir dos
dados públicos da CVM, do Banco Central e da ANBIMA: **rentabilidade, endividamento, risco de
crédito e crescimento, por setor e por empresa**, com cada grupo econômico contado
uma única vez.

O projeto vai do dado bruto à decisão: Python baixa e organiza os arquivos da CVM,
o DuckDB monta as tabelas de análise com dezenas de conferências automáticas, um
**modelo de risco de crédito validado fora do período** dá a cada empresa uma
probabilidade de pedir recuperação em 12 meses, os **preços de mercado das debêntures**
(ANBIMA) testam essa probabilidade contra a opinião de quem negocia a dívida, e o Power BI e
um relatório Excel mostram o resultado.

**Nesta página:** o [painel em PDF](painel_fundamentalista_b3.pdf) e o
[relatório Excel](analise_setorial.xlsx), com o resumo por setor e ano.

> **Aviso:** projeto de estudo e portfólio. Não é recomendação de investimento.

![Risco de Crédito](imagens/risco_credito.png)

---

## As perguntas que o painel responde

| Pergunta | Onde |
|---|---|
| **Quais empresas um gestor de crédito deve acompanhar hoje, e com que prioridade?** | **Risco de Crédito** |
| **A probabilidade de default do modelo bate com o que aconteceu?** | **Risco de Crédito** |
| **Esta debênture paga o risco que carrega? Onde o mercado e o modelo discordam?** | **Debêntures** |
| Quais setores estão mais alavancados ? | Endividamento e Risco |
| **Quanto as empresas pagam pela dívida, e quem fica apertado quando a Selic sobe?** | **Juros e Setores** |
| **Quais empresas têm, ao mesmo tempo, negócio bom e crédito sólido? E quais evitar?** | **Screener** |
| Que empresas mostram sinais de risco de crédito antes de pedir recuperação judicial? | Risco de Crédito · Endividamento e Risco · Recuperação Judicial |
| Quanto as empresas rendem sobre o capital dos sócios, e quanto do lucro vira caixa? | Rentabilidade e Caixa |
| O crescimento da receita é das empresas ou da entrada de novas empresas na bolsa (IPOs)? | Crescimento |
| Quanto do lucro total depende da Petrobras e das 10 maiores? | Visão Geral |
| Como estão os bancos, separados das demais empresas? | Bancos e Financeiras |
| Como foi o último trimestre, empresa a empresa? | Resultados Trimestrais · Ficha da Empresa |

## Principais leituras

Valores das empresas não financeiras, salvo indicação. Lucro contábil, em reais nominais quando não se diz "real".

**O modelo de crédito separa o risco em anos que ele não viu.**
Ajustado com balanços entregues de 2011 a 2017 e testado em 2018–2025, o modelo teve AUC de **0,834**, contra **0,804** do Z″ sozinho. A lista de alerta (PD a partir de 0,75%, corte escolhido no período de ajuste) reuniu **27% dos balanços** e **85% dos pedidos de recuperação** do teste; a zona de risco do Z″ reuniu 32% dos balanços e 82% dos pedidos. Só a faixa mais grave (**Evitar / reduzir**, nota 7) reuniu **4% dos balanços** e **26% dos pedidos**. Na escala de notas, a nota 7 previu **7,9%** de pedidos em 12 meses, e aconteceram **8,8%**.

**Na prática, o alerta veio cedo.**
Dos **15 pedidos de recuperação** de companhias abertas não financeiras entre julho de 2025 e novembro de 2026, **14** estavam em alerta no último balanço entregue antes do pedido, e **12** estavam em alerta havia **mais de 12 meses**: Casas Bahia desde 2022 (**53 meses**), Braskem desde 2024 (**29 meses**), GPA desde 2025 (**13 meses**). Raízen e Kora entraram no alerta logo acima do corte (PD de 0,77% e 0,80%). A Aeris, que estava em Evitar / reduzir, pediu recuperação em novembro de 2026, depois que a lista foi montada. O único erro foi a **Ambipar**, com Z″ de 2,61 (zona segura) e nota 4, numa crise que, segundo o noticiado, veio de um contrato de derivativos e do vencimento antecipado de dívidas em poucas semanas. Parte desses balanços foi usada no ajuste do modelo final: a prova independente é o período de teste, acima.

**Hoje, 123 empresas estão em alerta.**
Entre as 466 não financeiras com balanço entregue nos últimos 18 meses: **12** em Evitar / reduzir, **38** em Acompanhar de perto e **73** em Monitorar. Muitas das notas 7 são empresas pequenas, já reestruturadas e sem dívida negociável relevante. Com o filtro de porte do painel em médias e grandes (receita acima de R$ 500 milhões), sobram **2**, **14** e **36**: as que cabem numa carteira de crédito.

**O mercado de debêntures concorda com o modelo.**
O modelo foi feito só com balanços e eventos da CVM, sem nenhum preço. Mesmo assim, nas debêntures da ANBIMA (02/12/2026), o spread mediano sobe com a nota. Nas **DI+**: **0,64%** na nota 2, **0,65%** na 3, **1,26%** na 4 e **1,80%** na 5, com correlação de postos de **0,56** entre a PD do modelo e o spread (503 séries). Nas **IPCA+**, com o spread medido sobre a NTN-B de referência: **0,27%**, **0,63%** e **1,16%** nas notas 2 a 4, com correlação de **0,50** (463 séries). Juntas, **0,53** em 966 séries, quase todo o mercado com PD. Com a PD calibrada, a perda esperada (PD × LGD de 60%) é de 0,27% ao ano na nota 4 e de **1,21%** na nota 5: na nota 4 o mercado paga cerca de 1 ponto além da perda esperada, e na nota 5 só 0,6 ponto. A nota 5 é a faixa em que o investidor é **menos bem pago pelo risco**. As **18 debêntures** de emissoras que já estão em recuperação (Aeris, Casas Bahia, GPA, Braskem, Oncoclínicas, Raízen) eram de empresas que o modelo tinha nas notas 5 a 7, e hoje são negociadas entre **12% e 62% do par**.

**Onde mercado e modelo discordam, está o trabalho do analista.**
De 1.062 debêntures com PD, 124 têm algum sinal de atenção. Em **65**, o mercado vê um risco que o modelo não vê: empresas alavancadas pagam DI + 4% a 10% com nota 4 (Aegea e Equipav, Simpar pela Vamos, Armac), concessões pagam de 7% (Águas do Rio) a 8% (CSN Mineração) acima da NTN-B, e CSN, Hapvida e Viveo são negociadas entre 48% e 71% do par. O padrão aponta os pontos cegos do modelo: dívida concentrada na holding ou na concessão, necessidade de refinanciamento e o atraso do balanço anual. Em **15**, os dois concordam no risco alto sem que a empresa tenha pedido recuperação: Iguá (5,4% a 6,1% sobre a NTN-B), Giga Mais Fibra (até 9,3%), Highline, Norte Energia, CVC e IMC, todas na nota 5. No sentido contrário, em **26**, o spread **não cobre a perda esperada calibrada**: AXIA (Eletrobras), Comgás, Compass e Algar pagam DI + 0,5% a 0,9% com nota 5, cuja perda esperada é de 1,21% ao ano. São utilities e infraestrutura regulada, cuja alavancagem estrutural o Z″ lê como fragilidade, e o mercado precifica a receita regulada e o porte. Completam a lista Usiminas (nota 6) e Metrô SP, estatal com apoio do Estado que o modelo não enxerga.

**O screener separa negócio e crédito, e os dois juntos enxergam mais que a nota.**
Cada empresa recebe dois placares de 0 a 6: **qualidade do negócio** (ROE acima da Selic do mesmo ano, caixa acima do lucro e resiliência na Selic alta) e **solidez do crédito** (nota do modelo, dívida líquida/EBITDA e cobertura de juros). Entre as 311 médias e grandes não financeiras com balanço de 2025 (janela de 6 anos): **104 Candidatas** (as duas notas altas), 43 com negócio bom e dívida apertada, 46 com crédito sólido e negócio fraco, **99 em Evitar** e 19 em recuperação. No topo, com 12 de 12 pontos: WEG, TOTVS, Santos Brasil, Rodovias das Colinas, BradSaúde, J. Macedo, Metisa, Electro Aço Altona e CSU Digital. Das 10 médias e grandes que pediram recuperação **depois** do balanço de 2025, **7 estavam só em Monitorar** no rating (nota 5), e o screener punha **6 dessas 7 em Evitar** (a Raízen ficou em "negócio bom, dívida apertada"); nenhuma era Candidata. O caso mais claro é a **Casas Bahia**: saiu da recuperação extrajudicial de 2024 (encerrada em abril de 2025, pela regra de 12 meses), teve nota 5 no balanço de 2025 e **zero de qualidade** no screener, e pediu recuperação judicial em agosto de 2026.

**Na Selic alta, o que piora é o custo, não a alavancagem.**
Comparando cada empresa com ela mesma nos dois regimes de juros (Selic média ≥ 10% contra ≤ 7%, sem 2020), em 341 empresas com pelo menos dois anos em cada: o ROE mediano cai de **9,6% para 8,1%**, a cobertura de juros de **1,64x para 1,25x** e o custo da dívida pago em caixa sobe de **6,3% para 9,1%**, enquanto a dívida líquida/EBITDA fica igual (**1,68x** e **1,69x**). As empresas não se endividaram mais; a mesma dívida ficou mais cara.

**A Selic chega à dívida das empresas com atraso e só em parte.**
O custo da dívida é medido em faixa: o **piso** são os juros pagos em caixa (DFC) e o **teto** é a despesa financeira da DRE, os dois sobre a dívida bruta média. Na mediana das empresas, o piso foi de **5,3% em 2021** para **10,0% em 2025**, enquanto a Selic média foi de 4,4% para 14,3%; o teto foi de 13,8% para 17,9%. Na queda anterior, a Selic caiu de 14,1% (2016) para 2,8% (2020) e o piso só de 8,7% para 4,9%. Boa parte da dívida é pré-fixada, em IPCA, do BNDES ou em dólar, e o choque demora a chegar aos balanços. Mesmo assim, a cobertura de juros agregada caiu de **2,12x (2021)** para **1,30x (2025)**, e a parcela de empresas cujo EBIT não paga a despesa financeira subiu de **39%** para **47,5%**.

**Os setores mais apertados pela alta dos juros são os dos pedidos de recuperação.**
De 2021 para 2025, o piso do custo da dívida mais que dobrou em **Serviços Médicos** (5,5% → 13,2%) e no **Varejo** (4,9% → 13,1%), setores com dívida atrelada ao CDI. Em Serviços Médicos, a cobertura mediana caiu de 1,64x para **0,52x**, e **60%** das empresas passaram a ter cobertura abaixo de 1x. São os setores de Oncoclínicas, Kora e Alliança (saúde) e de Casas Bahia, GPA e Toky (varejo), que pediram recuperação em 2025–26. Energia e Saneamento, com dívida longa em IPCA e BNDES, sentiram menos (piso de 5,2% para 8,5% em Energia). Os setores que mais perderam cobertura (Farmacêutico 5,1x → 1,4x, Metalurgia 3,8x → 1,0x, Máquinas 2,7x → 0,8x) são os mesmos que mais ganharam na queda de 2016 a 2021: são cíclicos, e a cobertura deles mede o lucro tanto quanto os juros. Serviços Médicos é o caso oposto: a cobertura já caía com o juro em queda, e a alta só acelerou a piora.

**O total da bolsa é concentrado.**
Em 2025, as empresas não financeiras somaram **R$ 4,64 tri** de receita e margem líquida de **5,3%**. A Petrobras respondeu por **44%** do lucro, e as 10 maiores, por **79%**. Sem a Petrobras, a margem cai para **3,4%**. A margem da empresa mediana foi de **5,0%**.

**Boa parte do crescimento vem da composição, não das empresas.**
De 2024 para 2025, a receita total passou de R$ 4.489 bi para R$ 4.640 bi. As empresas presentes nos dois anos cresceram R$ 347 bi (**+8,2% nominal, +3,0% acima do IPCA**). O resto veio de entradas (+R$ 37 bi), saídas (−R$ 214 bi) e empresas que ainda não entregaram a DFP (−R$ 19 bi). O crescimento real da mesma base oscila muito de ano para ano: **+24,3% em 2021** (commodities) e **−4,7% em 2023**.

**A alavancagem voltou a subir depois de 2021.**
A dívida líquida sobre o EBITDA caiu de cerca de **2,8x (2016)** para **1,2x (2021)** e voltou a **1,90x (2024)** e **2,07x (2025)**. Em 2024, o EBITDA cobria **2,8 vezes** a despesa financeira líquida. A parcela de empresas na zona de risco do Z″ foi de cerca de **43% (2016)**, **32% (2021)** e **35% (2023–2025)**.

**O Z″ funciona como triagem, não como previsão.**
De 66 pedidos de recuperação desde 2011 com balanço disponível, **57 (86%)** estavam na zona de risco no último balanço entregue *antes* do pedido. Entre todas as empresas, essa parcela é de 37%. Em 24 meses, pediram recuperação **3,4%** das empresas na zona de risco, contra **0,3%** na zona segura. Mas a maioria das empresas na zona de risco não quebra, e houve falhas importantes: Americanas (zona cinzenta, caso de fraude contábil) e Ambipar (zona segura). O modelo de crédito parte do Z″ e acrescenta o que ele não mede, principalmente o **custo** da dívida.

**O ROE alto de 2021 foi das gigantes.**
O ROE agregado chegou a **25,0%** em 2021, enquanto o da empresa mediana ficou em **12,4%**. Desde 2018, a mediana fica entre cerca de 7% e 12%. Em 2024, tanto o agregado (**9,7%**) quanto a mediana (**8,5%**) ficaram abaixo da Selic do ano. O caixa operacional foi **3,65 vezes** o lucro, e o fluxo de caixa livre, **R$ 300 bi**.

**Bancos: rentabilidade estável e líderes conhecidos.**
O ROE agregado das financeiras ficou entre **10,6% (2020, pandemia)** e **16,5% (2022)**. Em 2024: Itaú **20,5%**, BTG **19,2%**, Banco do Brasil **15,1%**, Santander **11,4%** e Bradesco **10,3%**. O lucro do setor (sem equivalência patrimonial) foi de **R$ 66 bi em 2016** para **R$ 127 bi em 2025**.

---

## O painel

| | |
|---|---|
| ![Risco de Crédito](imagens/risco_credito.png) **Risco de Crédito** | ![Endividamento e Risco](imagens/endividamento_risco.png) **Endividamento e Risco** |
| ![Visão Geral](imagens/visao_geral.png) **Visão Geral** | ![Crescimento](imagens/crescimento.png) **Crescimento** |
| ![Rentabilidade e Caixa](imagens/rentabilidade_caixa.png) **Rentabilidade e Caixa** | ![Bancos e Financeiras](imagens/bancos_financeiras.png) **Bancos e Financeiras** |
| ![Recuperação Judicial](imagens/recuperacao_judicial.png) **Recuperação Judicial** | ![Resultados Trimestrais](imagens/resultados_trimestrais.png) **Resultados Trimestrais** |
| ![Debêntures](imagens/debentures.png) **Debêntures** | ![Juros e Setores](imagens/juros_setores.png) **Juros e Setores** |
| ![Screener](imagens/screener.png) **Screener** | ![Ficha da Empresa](imagens/ficha_empresa.png) **Ficha da Empresa** |

## Páginas do painel

| Página | Conteúdo |
|---|---|
| Visão Geral | Receita, lucro e margem por setor e ano; peso da Petrobras e das 10 maiores; valores nominais ou corrigidos pelo IPCA |
| Resultados Trimestrais | Receita, lucro e margem por trimestre, com o 4º trimestre calculado e o trimestre ainda incompleto destacado |
| Ficha da Empresa | Histórico de uma empresa e a cadeia de controle que define se ela conta no total |
| Validação | Conferências dos números do painel |
| Recuperação Judicial | Pedidos de recuperação judicial e extrajudicial e falências desde 2010, por setor e situação |
| Crescimento | Ponte da receita: mesma base, entradas, saídas e empresas sem DFP; crescimento nominal e real |
| Endividamento e Risco | Dívida líquida, Dívida/EBITDA, cobertura de juros, zonas do Z″ e o Z″ antes de cada pedido de recuperação |
| Rentabilidade e Caixa | ROE agregado e da empresa mediana, ROE por setor, caixa operacional × lucro × fluxo de caixa livre |
| Bancos e Financeiras | Lucro, ROE agregado e mediano, e as 10 financeiras com maior lucro |
| **Risco de Crédito** | Lista de acompanhamento de hoje por faixa de ação, com PD, motivo, dívida vencendo em 12 meses e porte; escala de notas (PD prevista × taxa observada, com intervalo de 95%); acertos e erros dos pedidos dos últimos 18 meses, com o tempo em alerta antes do pedido |
| **Juros e Setores** | Faixa do custo da dívida (piso pelos juros pagos, teto pela despesa financeira) contra a Selic, por ano e setor; cobertura de juros mediana por setor entre dois anos escolhidos (ciclo de queda 2016 → 2021 e de alta 2021 → 2025) |
| **Screener** | Qualidade do negócio × solidez do crédito: matriz de 0 a 6 pontos com os quatro quadrantes, janela de 4, 6 ou 10 anos, filtros de porte e setor, e a tabela com os pontos de cada critério; empresas com recuperação aberta hoje marcadas à parte |
| **Debêntures** | O mercado concorda com o modelo? Spread DI+ mediano × perda esperada por nota; debêntures com sinal de atenção, do mais grave ao menos grave, com PD, spread, preço (% do par), prazo e situação de recuperação hoje |

O [relatório Excel](analise_setorial.xlsx) traz o resumo por setor e ano com as mesmas regras do painel, a base por empresa e um dicionário de colunas.

---

## Método

### Fontes

| Fonte | O que traz |
|---|---|
| CVM: DFP | Demonstrações anuais: balanço, resultado e fluxo de caixa |
| CVM: ITR | Demonstrações trimestrais |
| CVM: FRE | Formulário de Referência: acionistas e participações (para a regra de controle) |
| CVM: IPE | Fatos relevantes e comunicados (para datar pedidos de recuperação judicial e extrajudicial, que são os eventos de default do modelo de crédito) |
| Banco Central: SGS 433 | IPCA mensal (correção pela inflação) |
| Banco Central: SGS 4189, 7326 e 1207 | Selic mensal (custo da dívida × Selic) e PIB real e nominal |
| ANBIMA: mercado secundário de debêntures | Taxa indicativa, preço (PU e % do par) e duration de cerca de 1.260 debêntures por dia útil (DI+, % do DI, IPCA+, prefixadas) |
| ANBIMA: mercado secundário de títulos públicos | Taxas indicativas das NTN-B (e demais títulos), usadas como referência livre de risco das debêntures IPCA+ |

### Cada grupo econômico contado uma vez

Somar todas as empresas listadas conta o mesmo grupo várias vezes: a Cemig e a
Cemig Distribuição, a Gerdau e a Metalúrgica Gerdau, a Petrobras e a Vibra
quando era controlada. Uma regra em três camadas resolve isso:

1. **Regra automática (FRE):** uma empresa sai do total quando outra empresa do painel tem **mais de 50%** das ações ordinárias dela no mesmo ano, subindo a cadeia de controle.
2. **Mapeamento manual**, revisado empresa a empresa: holdings com receitas idênticas às da controlada, controladoras estrangeiras e casos que o FRE não mostra. Cada linha tem a justificativa.
3. **Contenção por ano:** pontos cegos de anos sem FRE entregue (Vibra 2016, Sendas 2019, Éxito 2021, BRF a partir de 2025).

Em 2025, sem nenhuma exclusão, a soma daria R$ 6,0 tri de receita. Com a regra, **R$ 4,64 tri**.

### Outras regras

- **Financeiras separadas.** Bancos, seguradoras e afins têm outra estrutura de resultado e ficam fora dos totais das demais empresas, com página própria. O patrimônio dos bancos é lido no layout de instituição financeira (contas 2.05, 2.07 ou 2.08).
- **Lucro contábil.** O lucro publicado na DFP, sem ajustes gerenciais ou "recorrentes".
- **4º trimestre calculado:** DFP do ano menos a soma dos três ITRs. Quando o resultado sai incoerente (receita negativa), o trimestre é descartado.
- **Mesma base:** a variação da receita é separada entre empresas presentes nos dois anos, entradas, saídas e empresas que ainda não entregaram a DFP.
- **IPCA:** valores corrigidos para reais do mês mais recente da série.
- **ROE:** lucro dos controladores ÷ patrimônio líquido médio dos controladores, só com PL médio positivo. Quando mais de 25% das empresas de um setor ficam de fora por PL negativo, a barra do setor aparece em cinza.
- **Cobertura de juros:** EBIT ÷ despesa financeira. Quando a empresa informa só o resultado financeiro líquido e deixa receitas e despesas financeiras zeradas, usa-se o líquido, se negativo.
- **Z″ de Altman para mercados emergentes:** 6,56·X1 + 3,26·X2 + 6,72·X3 + 1,05·X4. Zonas: acima de 2,60 segura, de 1,10 a 2,60 cinzenta, abaixo de 1,10 risco. Financeiras ficam fora.
- **Validação do Z″ sem olhar o futuro:** para cada pedido de recuperação, usa-se o último balanço **entregue à CVM antes da data do pedido**, e não o do ano do pedido.

### Modelo de risco de crédito

**Pergunta.** Qual a probabilidade de uma empresa não financeira pedir recuperação judicial, extrajudicial ou falência nos **12 meses seguintes à entrega** de cada balanço anual (PD de 12 meses)?

**Base.** Um registro por balanço anual de empresa não financeira que conta no total, entregue de 2011 a 2025: **6.445 balanços** e **69 pedidos** em 12 meses (cerca de 1,1% ao ano). A base começa em 2010, o primeiro ano com DFP estruturada na CVM; as páginas setoriais começam em 2016, porque a revisão manual dos grupos econômicos foi feita a partir desse ano. Regras para não olhar o futuro:

- O relógio começa na **data de entrega da DFP à CVM**, e não no fim do exercício.
- Um balanço só entra no ajuste quando a janela de 12 meses **já terminou**.
- Balanços de empresas que **já estavam em recuperação** na entrega ficam fora: o modelo prevê a entrada, não a permanência.
- Um pedido de uma controlada é atribuído à empresa do grupo que conta no total.

**Variáveis.** Escolhidas pelo sentido econômico e testadas por faixa antes de entrar:

| Variável | Peso padronizado | Por quê |
|---|---|---|
| Cobertura de juros (limitada entre −2x e 4x) | **−0,563** | Quanto a operação cobre o **custo** da dívida, que o Z″ não mede. Quanto menor, maior o risco |
| Z″ (limitado entre −10 e 15) | **−0,519** | Liquidez, histórico de lucros, rentabilidade e alavancagem num só número |
| EBITDA negativo | +0,287 | A operação queima caixa antes dos juros |
| PL negativo | +0,040 | Passivo maior que o ativo |

A cobertura de juros entrou primeiro como sim/não (abaixo de 1x). Com a base desde 2010, essa versão criou um degrau: uma cobertura de 0,99x ou de 1,01x mudava a nota em até 3 posições, e empresas sólidas (Embraer, Sanepar) caíam em "Acompanhar de perto". A versão graduada separa melhor nos dois testes: AUC de 0,834 contra 0,822 em 2018–2025, e de 0,847 contra 0,842 em 2021–2025.

**Ajuste.** Regressão logística com penalização ridge, implementada do zero.

**Validação fora do período.** O modelo é ajustado só com balanços entregues de **2011 a 2017** e aplicado em **2018–2025**:

| Modelo | AUC no ajuste | AUC no teste | Gini no teste | KS no teste |
|---|---|---|---|---|
| Z″ sozinho | 0,787 | 0,804 | 0,609 | 0,609 |
| **Modelo (escolhido)** | 0,841 | **0,834** | **0,668** | 0,619 |
| Modelo + % da dívida vencendo em 12 meses | 0,849 | 0,829 | 0,657 | 0,618 |
| Modelo com cobertura sim/não (versão anterior) | 0,837 | 0,822 | 0,643 | 0,554 |

Com o corte em 2020 (ajuste em 2011–2020, teste em 2021–2025), o resultado se repete: 0,847 do modelo contra 0,819 do Z″.

A variável de vencimento melhorou o ajuste e **piorou** o teste, um sinal de sobreajuste. Por isso, ela ficou fora da nota. Ela continua na lista de acompanhamento como informação de **momento**: em quebras rápidas (Alliança, Oncoclínicas, CVLB), 85% a 100% da dívida vencia em 12 meses, em geral por quebra de covenant, que reclassifica a dívida para o curto prazo.

**Corte da lista de alerta.** Escolhido no período de ajuste, sem olhar o teste: o menor corte de PD que capturava pelo menos 85% dos pedidos de 2011–2017 foi **0,75%** (34% dos balanços, 85,7% dos pedidos). No teste, o mesmo corte capturou **85,3%** dos pedidos com **26,6%** dos balanços. É o limite entre as notas 4 e 5.

**Escala de notas** (todos os anos, modelo final):

| Nota | PD de | PD até | Balanços | Pedidos | Taxa observada | PD média prevista | **PD calibrada** |
|---|---|---|---|---|---|---|---|
| 1 | 0% | 0,10% | 217 | 0 | 0,00% | 0,07% | 0,03% |
| 2 | 0,10% | 0,25% | 1.175 | 1 | 0,09% | 0,19% | 0,10% |
| 3 | 0,25% | 0,50% | 1.577 | 1 | 0,06% | 0,38% | 0,10% |
| 4 | 0,50% | 0,75% | 1.415 | 6 | 0,42% | 0,61% | 0,45% |
| 5 | 0,75% | 2,50% | 1.310 | 28 | 2,14% | 1,20% | **2,01%** |
| 6 | 2,50% | 5,00% | 534 | 14 | 2,62% | 3,57% | 2,88% |
| 7 | 5,00% | — | 217 | 19 | 8,76% | 7,93% | 8,36% |

A taxa observada sobe de nota em nota a partir da nota 3; as notas 1 a 3 ficam todas perto de zero. A regressão com penalização **ordena** bem o risco, mas encolhe as PDs em direção à média: na **nota 5**, a PD prevista (1,20%) ficava abaixo da taxa observada (2,14%) e fora do intervalo de 95% (Wilson).

**Calibração (escala mestra).** A nota continua vindo do modelo (a ordenação, o AUC e a lista de alerta não mudam); o que muda é o número da PD de cada nota, que passa a ser a taxa de default observada nela, suavizada com o peso de 200 balanços com a PD prevista (notas com poucos pedidos ficam perto do modelo) e sem cair de uma nota para a seguinte. A PD calibrada da nota 5 é **2,01%**, dentro do intervalo de 95%. É ela que entra nas contas (perda esperada das debêntures); a PD contínua do modelo continua sendo usada para ordenar.

**Validação da calibração fora do período.** Calibrada só com 2011–2017 e conferida em 2018–2025, a PD da nota 5 seria 1,42%, ainda **abaixo** do intervalo do teste (1,62% a 4,22%; taxa de 2,63%): o risco dessa faixa **subiu** no período recente, que inclui o ciclo de juros altos de 2022–2025. No total, o modelo previa 36,8 pedidos no teste e aconteceram 34; nas outras seis notas, a PD cai dentro do intervalo. A calibração com todos os anos corrige o nível de hoje, mas a lição é que a PD de ciclo médio não acompanha a Selic: é o próximo passo do modelo.

**Faixas de ação.** Transformam a nota em decisão. A lógica de estágios segue a ideia do IFRS 9 (piora significativa de risco desde o ano anterior):

| Faixa | Regra | No teste (2018–2025): balanços | Pedidos capturados | Taxa de pedido |
|---|---|---|---|---|
| Evitar / reduzir | nota 7 | 4,4% | 26,5% | 5,8% |
| Acompanhar de perto | nota 6, ou queda de 2 notas ou mais até nota 5 ou pior | 6,1% | 14,7% | 2,3% |
| Monitorar | nota 5 (PD a partir de 0,75%) | 15,8% | 44,1% | 2,7% |
| Normal | nota 4 ou melhor | 72,4% | 14,7% | 0,2% |

A lista de alerta (nota 5 ou pior) captura **85%** dos pedidos com **27%** dos balanços; a zona de risco do Z″ captura 82% com 32%. O modelo pega mais pedidos com uma lista menor e ordena dentro dela: a nota 7 sozinha concentra 26% dos pedidos em 4% dos balanços.

**Acertos e erros recentes.** Para cada pedido dos últimos 18 meses, o painel usa o **último balanço entregue antes do pedido**, e não o balanço mais recente: Raízen e Estrela entregaram a DFP depois do pedido, e o balanço atual já mostraria a empresa em recuperação. "Em alerta desde" é o primeiro balanço da sequência ininterrupta com nota 5 ou pior.

### Debêntures: o mercado concorda com o modelo?

**Pergunta.** Esta debênture paga o risco que carrega? O modelo de crédito nunca viu um preço; o mercado secundário de debêntures resume a opinião de quem negocia a dívida. Comparar as duas visões valida o modelo de forma independente e mostra onde ele falha.

**Dados.** O arquivo diário da ANBIMA, com taxa indicativa, PU, % do PU par e duration de **1.261 debêntures de 389 emissoras** (27/11/2026). Cada arquivo baixado é guardado, e o banco acumula o histórico.

**Ligação debênture → empresa.** O arquivo traz só o nome da emissora, sem CNPJ. A ligação é feita em camadas, da mais segura para a menos segura:

| Camada | Regra | Exemplo |
|---|---|---|
| Manual | Lista revisada, com a justificativa de cada linha | Eletrobras → AXIA Energia; BK Brasil → Zamp; 3R → Brava |
| Exato | Nome igual depois de normalizar (sem acento, sem "S/A", COMPANHIA = CIA) | COMPANHIA SIDERÚRGICA NACIONAL = CIA SIDERURGICA NACIONAL |
| Parte | O nome principal ou a sigla final é igual a um nome da CVM | "... DE SP - SABESP" → SABESP |
| Aproximado | Mesmas palavras, na mesma ordem, aceitando só abreviações | TRANS. = TRANSMISSORA; S.P. = SAO PAULO |

Uma palavra realmente diferente **impede** a ligação: Equatorial Piauí não é ligada à Equatorial Pará, nem a Energisa Mato Grosso do Sul à Energisa Mato Grosso. São empresas irmãs, com balanços próprios, e ligar uma à outra daria à debênture a PD de outra pessoa jurídica. Resultado: **85% das séries** ligadas a empresas da CVM; quase todo o resto são SPEs e subsidiárias sem registro.

**PD própria ou do grupo.** Controladas que estão dentro do consolidado de outra empresa da base (Comgás na Cosan, Vamos na Simpar, RGE na CPFL) ficam fora do modelo, para a mesma dívida não contar duas vezes; o default delas já conta como evento do grupo. Para as debêntures dessas controladas vale a PD da controladora, subindo até 3 níveis na cadeia de controle e identificada em cada linha. Assim, **1.062 debêntures (84%) de 251 emissoras** têm PD: 648 com PD própria e 414 com a do grupo.

**Spread e perda esperada.** Nas debêntures **DI+**, a taxa indicativa já é o spread de crédito sobre o DI. Nas **IPCA+**, o spread é a taxa da debênture menos a taxa da **NTN-B de referência** que a própria ANBIMA indica para cada série (dados de 02/12/2026), na mesma data (ou na mais recente anterior): as duas são juros reais, então a diferença é o prêmio de crédito acima do título público. Assim, **984 séries** têm spread (509 DI+ e 475 IPCA+). A perda esperada é a **PD calibrada** de 12 meses da nota × LGD de **60%** (premissa de mercado para dívida sem garantia real, com recuperação de cerca de 40%). A diferença entre spread e perda esperada é o **spread excedente**: o que sobra para pagar liquidez, prazo e a incerteza do modelo.

**Debêntures incentivadas.** As debêntures de infraestrutura da Lei 12.431 são **isentas de IR para pessoa física**, então o investidor aceita uma taxa menor do que a da NTN-B, que paga imposto. Vale, Petrobras, Suzano e Klabin chegam a ter spread **negativo** sobre a NTN-B. Como o arquivo diário não diz quais séries são incentivadas, e a maioria das IPCA+ é, nas IPCA+ só o spread **alto** vira sinal (pagar muito, mesmo com a isenção, é risco). Os sinais de spread **baixo** ficam só para as DI+.

**Situação de hoje.** Uma emissora é tratada como "em default" quando tem uma recuperação judicial ou extrajudicial **aberta na data do arquivo da ANBIMA**, e não só na entrega do último balanço. Braskem, Casas Bahia e Aeris entregaram o balanço antes de pedir recuperação; o que vale para a decisão de hoje é a situação de hoje.

**Sinais, do mais grave ao menos grave:**

| Grau | Sinal | Regra | Debêntures |
|---|---|---|---|
| 1 | Em default | Emissora em recuperação hoje | 18 |
| 2 | Mercado e modelo veem risco alto | Estresse **e** nota 5 ou pior | 15 |
| 3 | Mercado vê risco que o modelo não vê | Estresse com nota 4 ou melhor | 65 |
| 4 | Spread não cobre a perda esperada | Spread DI+ menor que PD calibrada × LGD | 26 |
| 5 | Modelo vê risco que o mercado não paga | Nota 5 ou pior e spread DI+ abaixo de 1% (com a PD calibrada, esses casos já caem no grau 4) | 0 |
| — | PD desatualizada | Último balanço 2 anos ou mais atrás, sem controladora (incorporadas) | 18 |
| — | Coerente | O resto | 920 |

Estresse: spread a partir de **4% ao ano** (DI+ ou IPCA+ sobre a NTN-B); nas DI+ e % do DI, também preço abaixo de **90% do par**. Nas IPCA+ com spread, o preço não entra, porque ele também cai quando os juros sobem: uma IPCA+ longa a 63% do par com spread normal é efeito de juros, não de crédito. Sem spread (prefixadas, IGP-M), só um preço abaixo de **70% do par** conta.

**Spread mediano por nota** (sem as emissoras em recuperação):

| Nota | Séries DI+ | Spread DI+ | Séries IPCA+ | Spread IPCA+ (sobre a NTN-B) | Perda esperada (PD calibrada × 60%) |
|---|---|---|---|---|---|
| 2 | 27 | 0,64% | 23 | 0,27% | 0,06% |
| 3 | 154 | 0,65% | 203 | 0,63% | 0,06% |
| 4 | 258 | 1,26% | 185 | 1,16% | 0,27% |
| 5 | 60 | 1,80% | 50 | 1,00% | 1,21% |
| 6 | 4 | 1,46% | — | — | 1,73% |
| 7 | — | — | 2 | 3,12% | 5,02% |

As notas 6 e 7 têm só 4 e 2 séries (Usiminas e uma emissora): são casos, não padrões. Nas IPCA+, o spread fica abaixo do das DI+ porque muitas séries são incentivadas.

### Juros e setores

**Pergunta.** Quanto as empresas pagam pela dívida, setor a setor, e quem fica apertado quando a Selic sobe?

**Custo da dívida em faixa.** Para cada empresa não financeira que conta no total, com dívida bruta média de pelo menos R$ 50 milhões:

| Medida | Conta | Por que erra, e para que lado |
|---|---|---|
| **Piso (caixa)** | juros pagos na DFC ÷ dívida bruta média | Fica **abaixo** do custo verdadeiro: a dívida em IPCA paga em caixa só o cupom real (a correção vai para o saldo), BNDES e dívida em dólar custam menos que a Selic, juros de obras são capitalizados e o calendário de pagamento atrasa |
| **Teto (contábil)** | despesa financeira da DRE ÷ dívida bruta média | Fica **acima**: inclui variação cambial, atualização monetária, juros de arrendamento, multas e encargos |

O custo verdadeiro fica entre os dois. A linha de juros pagos tem dezenas de nomes na DFC ("Juros pagos", "Pagamento de juros sobre empréstimos", "Amortização de juros"...). Ficam de fora os ajustes sem caixa, o JCP (que é dividendo), os juros recebidos, os arrendamentos, os derivativos e a cessão de crédito. A linha existe para 72% a 86% das empresas com dívida, conforme o ano.

**Medianas e atípicos.** A leitura principal é a mediana (a empresa típica), mais resistente a câmbio e a casos isolados. O piso fora de 0,5%–40% e o teto acima de 60% ao ano ficam fora das medianas (cerca de 5% das empresas-ano: dívida pequena, câmbio, encargo atípico). Os anos de dólar forte (2015, 2020 e 2024) ficam marcados, porque inflam o teto. Anos ainda incompletos (empresas com exercício fora do calendário) ficam fora da tabela por setor.

**Cobertura de juros por setor nos dois ciclos.** A cobertura mediana (EBIT ÷ despesa financeira) é comparada entre dois anos escolhidos no painel: o fim do juro baixo (2021, Selic de 4,4%) com o último ano completo (2025, 14,3%), ou o ciclo de queda (2016 → 2021). Só entram setores com pelo menos 8 empresas nos dois anos.

| Setor | Cobertura 2016 → 2021 (aprox.) | Cobertura 2021 → 2025 | Piso 2021 → 2025 |
|---|---|---|---|
| Farmacêutico e Higiene | 0,3x → 5,1x | 5,1x → 1,4x | 5,0% → 12,1% |
| Metalurgia e Siderurgia | 0,1x → 3,8x | 3,8x → 1,0x | 5,6% → 8,4% |
| Máquinas e Veículos | ~0x → 2,7x | 2,7x → 0,8x | 4,2% → 7,2% |
| Serviços Médicos | (menos de 8 empresas em 2016) | 1,6x → 0,5x | 5,5% → 13,2% |
| Comércio (Varejo) | 0,9x → 1,3x | 1,3x → 0,9x | 4,9% → 13,1% |
| Energia Elétrica | 0,9x → 2,0x | 2,0x → 1,3x | 5,2% → 8,5% |
| Transporte e Logística | 0,8x → 1,0x | 1,0x → 1,2x | 4,5% → 8,1% |
| **Todas** | 0,6x → 1,6x | 1,6x → 1,1x | 5,3% → 10,0% |

### Screener de qualidade × solidez

**Pergunta.** Entre as empresas não financeiras, quais combinam negócio bom e crédito sólido, e quais têm uma coisa sem a outra?

Dois placares de 0 a 6, com três critérios de 0 a 2 pontos cada, calculados no último balanço completo (2025):

| Placar | Critério | 2 pontos | 1 ponto | 0 ponto |
|---|---|---|---|---|
| **Qualidade** | Rentabilidade: ROE acima da Selic **do mesmo ano** | em ≥ 2/3 dos anos da janela | em ≥ 1/3 | menos |
| | Qualidade do lucro: caixa operacional ÷ lucro (mediana da janela) | ≥ 1 | ≥ 0,5 | abaixo, ou prejuízo na maioria dos anos |
| | Resiliência: ROE mediano na Selic alta − na baixa | ≥ 0 | até −5 p.p. | pior que −5 p.p. |
| **Solidez** | Nota do modelo de crédito | 1 a 3 | 4 | 5 a 7 |
| | Dívida líquida/EBITDA | ≤ 2x, ou caixa líquido | ≤ 3,5x | acima, ou EBITDA ≤ 0 |
| | Cobertura de juros (EBIT ÷ despesa financeira) | ≥ 2,3x, ou sem despesa financeira | ≥ 1x | abaixo |

**Quadrantes**, com corte em 4 pontos em cada placar: **Candidata** (os dois altos), **Negócio bom, dívida apertada**, **Crédito sólido, negócio fraco** e **Evitar**. Quem tem recuperação judicial ou extrajudicial **aberta hoje** vai para **Em recuperação**, mesmo que o pedido seja posterior ao último balanço; a origem fica registrada ("no balanço", "pedido após o balanço" ou "em andamento desde antes do balanço").

**Janela de 4, 6 ou 10 anos** para rentabilidade e lucro (mínimo de 3, 4 e 7 anos com dado). A padrão é 6 (2020–2025): pega o fim do juro baixo e todo o ciclo de alta de 2022–2025. A de 10 anos inclui o ciclo de 2016–2017, mas deixa de fora as empresas com IPO recente.

**Regimes de juros.** Selic média do ano ≥ 10% é regime alto e ≤ 7% é baixo; os anos intermediários não entram na comparação. **2020 fica fora** por ser atípico (pandemia: lucros e juros fora do padrão). A comparação exige pelo menos 2 anos com ROE em cada regime; sem isso, a resiliência fica **neutra** (1 ponto), para não punir nem premiar quem não tem histórico.

**Dados sem leitura não punem.** ROE com patrimônio líquido abaixo de 5% do ativo não tem leitura (o ROE explode com PL pequeno): a rentabilidade passa a ser julgada pela margem, com no máximo 1 ponto, e o valor original fica guardado. Quando o EBITDA aproximado não pode ser calculado (conta ausente no balanço), o critério de dívida fica neutro; EBITDA zero ou negativo com dívida continua com 0. O diagnóstico mostrou 23 empresas no primeiro caso, entre elas CEG (Gás do Rio), Rota do Oeste e Celeo Redes, com lucro e cobertura acima de 1,5x, e 22 no segundo, quase todas com prejuízo.

### Problemas de dados encontrados e corrigidos

As conferências por setor e a análise dos erros do modelo revelaram problemas que o total escondia:

| Problema | Efeito antes da correção |
|---|---|
| Muitas empresas informam o lucro dos controladores (3.11.01) **zerado** e põem o lucro só na conta do período | Até 72 empresas por ano com ROE 0% (Sabesp, Klabin, TIM…); a mediana do ROE de 2024 caía de 8,5% para 5,5% |
| O patrimônio dos bancos fica em outro código de conta | ROE dos bancos vazio |
| O Santander Espanha entrava no total das financeiras | Lucro global do grupo somado ao do Santander Brasil em 2016–2017 (R$ 27 bi a mais) |
| O layout de banco aplicado a holdings não financeiras | PL perto de zero e ROE de até 74.950% em uma holding |
| Anos sem FRE entregue | Controladas de grandes grupos (Vibra, Sendas, Éxito, BRF) contadas junto com a controladora |
| Empresas que informam só o resultado financeiro líquido, com receitas e despesas financeiras zeradas (GPA, Casas Bahia, Sabesp, Motiva…) | Cobertura de juros vazia em cerca de 6% dos balanços por ano, que o modelo lia como "cobertura confortável". O GPA aparecia com nota 3; corrigido, entrou em alerta antes do pedido |
| Recuperação extrajudicial sem documento de encerramento ficava "em andamento" para sempre | A empresa saía do modelo por anos e um segundo pedido não era contado (Casas Bahia: REJ em 2024 e RJ em 2026) |

A recuperação extrajudicial passou a ser encerrada pela data do documento de encerramento, quando existe (a da TPI durou de 2017 a 2025), ou por convenção **12 meses após o pedido**. Um pedido de recuperação judicial durante uma extrajudicial encerra a extrajudicial e abre um episódio novo. As regras têm testes automatizados próprios.

O pipeline imprime mais de 60 conferências a cada execução (somas, casos conhecidos, quantidades que precisam ser zero), para que um erro desse tipo apareça logo.

### Limitações

**Gerais**

- **EBITDA aproximado:** EBIT mais depreciação e amortização do fluxo de caixa. Lucros retidos aproximados por reservas de lucro e lucros acumulados.
- **Despesa financeira com câmbio:** a conta da CVM inclui variação cambial, o que distorce a cobertura de juros de empresas com dívida em dólar nos anos de câmbio forte.
- **Composição:** "mesma base" não é crescimento orgânico. Inclui aquisições, venda de ativos e câmbio.
- **Empresas estrangeiras** com BDR (Dufry, Éxito, Aura, Biotoscana…) contam pelo consolidado global, que inclui receita de fora do Brasil.
- **Trimestres:** em cerca de 1% dos casos o ITR só tem a demonstração individual enquanto a DFP usa a consolidada. Seis diferenças residuais entre a soma dos trimestres e a DFP (empresas no ano do IPO). O trimestre mais recente fica parcial até o fim do prazo de entrega.
- **Z″** sem valor para pedidos de 2010 e início de 2011 (não há balanços de 2009 na base) e para empresas que não entregaram DFP nos dois anos anteriores ao pedido.
- **Atualização:** a CVM atualiza os arquivos semanalmente. Os números mudam quando empresas reapresentam demonstrações.
- **Casos residuais:** três empresas-ano (2016 e 2020) com lucro dos controladores zerado no balanço individual.

**Do modelo de crédito**

- **Universo:** só companhias abertas que entregam DFP. Empresas fechadas com dívida relevante (como a Chilli Beans, em recuperação extrajudicial em 2026) ficam fora.
- **Choques súbitos:** o modelo lê uma foto anual do balanço e pega deterioração gradual, não eventos de semanas (Ambipar).
- **A nota diz quem, não quando:** a Lupatech e a Estrela estavam em alerta desde 2011, o início da base, até os pedidos de 2026. Para o momento, a lista mostra a dívida vencendo em 12 meses.
- **Poucos eventos:** 69 pedidos em 15 anos. As notas 1 a 3 têm taxas observadas perto de zero (0 a 1 pedido cada) e não se distinguem estatisticamente. Acompanhar de perto e Monitorar têm taxas próximas no teste (2,3% e 2,7%).
- **Calibração retrospectiva:** a PD calibrada usa a taxa observada de todos os anos. Calibrada só com o passado (2011–2017), a nota 5 ainda ficaria abaixo do que aconteceu em 2018–2025 (1,42% contra 2,63%): o risco da faixa sobe com os juros, e a PD de ciclo médio não capta isso.
- **Alertas no limite:** Raízen e Kora entraram na lista com PD logo acima do corte (0,77% e 0,80%). Pequenas mudanças no balanço as deixariam fora.
- **PDs de ciclo médio:** não variam com a Selic nem com o ciclo econômico.
- **Concessionárias** (*project finance*) podem aparecer como falso positivo: dívida longa e cobertura baixa por estrutura, não por estresse.
- **Holdings sem operação:** com dívida quase zero, a cobertura de juros explode. O painel mostra esses casos como "Negativa" e o filtro de porte os separa.
- **Teto do Z″:** o Z″ é limitado em −10 no modelo, então as empresas em pior situação ficam com PDs parecidas, perto do máximo (cerca de 11%).
- **Janela de 12 meses:** um pedido mais de 12 meses depois do último balanço não conta como default na validação (Estrela, que atrasou a DFP de 2025 e pediu 14 meses após a de 2024).
- **Convenção da recuperação extrajudicial:** sem documento de encerramento, ela termina 12 meses após o pedido, mesmo que a homologação demore mais.
- **Cobertura pelo resultado líquido:** quando usada, sai um pouco otimista, porque o líquido já desconta as receitas financeiras.
- **Composição da dívida:** as subcontas de moeda e debêntures são pouco confiáveis na CVM (Petrobras e Vale sem abertura; JBS com R$ 110,9 bi como "nacional"; Rumo sem debêntures) e não entram no modelo. Curto × longo prazo e arrendamentos são confiáveis.
- **Páginas setoriais desde 2016:** os anos de 2010 a 2015 ficam fora das páginas setoriais e do Excel até a revisão manual dos grupos econômicos desses anos. O modelo de crédito usa esses anos, porque olha cada empresa e não somas por setor.

**Das debêntures**

- **Uma foto por dia:** o histórico gratuito da ANBIMA cobre só 5 dias úteis. O projeto guarda cada arquivo e acumula o histórico a partir de novembro de 2026.
- **Taxas indicativas:** são a referência diária da ANBIMA, não negócios fechados. Papéis pouco negociados podem ter taxa desatualizada ou nenhuma taxa.
- **LGD fixa de 60%:** premissa para dívida sem garantia real. Debêntures com garantia recuperam mais, e a perda esperada delas fica superestimada.
- **Incentivadas não identificadas:** o arquivo diário não diz quais IPCA+ são isentas de IR. Nelas, o spread sobre a NTN-B subestima o prêmio de crédito, e os sinais de spread baixo não são usados.
- **Prefixadas e IGP-M sem spread:** só o preço (abaixo de 70% do par) gera sinal.
- **PD de 12 meses para papéis de prazos diferentes:** num papel de 1 ano, a PD anual exagera o risco; num de 10 anos, o risco acumulado é maior do que a PD de um ano sugere.
- **PD do grupo para controladas:** é a leitura do consolidado. Uma controlada pode ter risco próprio maior (dívida sem garantia da controladora) ou menor (concessão regulada).
- **Ligação pelo nome:** o arquivo não traz CNPJ. 15% das séries ficam sem ligação, quase todas SPEs e subsidiárias sem registro na CVM.
- **Debêntures reestruturadas** (Light, pós-recuperação) são negociadas abaixo do par pelos termos novos, não por risco novo.

**Do screener**

- **Pesos iguais e cortes escolhidos:** os critérios valem o mesmo e os cortes (2/3 dos anos, 2x de dívida, 2,3x de cobertura) são de mercado, não estimados. O screener é uma triagem para o analista, não um segundo modelo de PD.
- **Sem validação fora do período:** diferente do modelo de crédito, o screener foi montado com os dados de hoje. A leitura dos pedidos de 2026 é indicativa, não uma prova.
- **Poucos anos de Selic baixa:** só 2018, 2019 e 2021 entram como regime baixo. Empresas com IPO depois de 2020 ficam com a resiliência neutra.
- **Muitas Candidatas:** um terço das médias e grandes. Para uma carteira, a ordem pela pontuação total importa mais que o quadrante.

**Dos juros e setores**

- **Faixa, não ponto:** nenhuma das duas medidas é o custo exato da dívida. O piso subestima e o teto superestima, pelos motivos da seção de método.
- **Cobertura mistura lucro e juros:** em setores cíclicos, a variação da cobertura vem mais do EBIT (boom de commodities em 2021) do que da Selic. O piso dos juros pagos é a medida que isola o efeito dos juros.
- **Juros pagos não informados:** de 14% a 28% das empresas com dívida não abrem a linha na DFC, e ficam só com o teto. Elas representam 27% a 49% da dívida total, porque algumas das maiores usam nomes que o filtro não reconhece ou não abrem a linha.
- **Dívida bruta sem arrendamentos separados:** em algumas empresas, a conta de empréstimos inclui arrendamentos, o que reduz um pouco o custo calculado.
- **Medianas de setores pequenos** oscilam muito; por isso o corte de 8 empresas na comparação entre anos.

---

## Tecnologia

| Etapa | Ferramenta |
|---|---|
| Coleta e carga | Python (download dos arquivos da CVM, do Banco Central e da ANBIMA) |
| Modelagem e conferências | DuckDB (SQL), com mais de 60 conferências automáticas a cada execução |
| Modelo de crédito | Python (numpy): regressão logística com penalização, validação fora do período, escala de notas com PD calibrada e faixas de ação |
| Debêntures | Ligação por nome em camadas (normalização, abreviações e lista revisada), PD própria ou do grupo, spread DI+ e IPCA+ (sobre a NTN-B) × perda esperada |
| Juros e setores | Custo da dívida em faixa (juros pagos da DFC e despesa financeira da DRE) contra a Selic do Banco Central, por setor e ciclo |
| Screener | Dois placares (qualidade do negócio e solidez do crédito) com janelas de 4, 6 e 10 anos e comparação de cada empresa na Selic alta × baixa |
| Testes | pytest (234 testes) |
| Visualização | Power BI (13 páginas) e relatório Excel gerado pelo pipeline |

O pipeline completo é executado com um único comando, e uma atualização semanal agendada: baixa as fontes, recria as tabelas de análise, roda as conferências, reajusta o modelo de crédito, mede o custo da dívida contra a Selic, recalcula o screener, compara com o mercado de debêntures e atualiza o painel e o relatório. Uma coleta diária guarda os preços da ANBIMA, que só ficam disponíveis por 5 dias úteis.

**O código-fonte está em repositório privado** e pode ser apresentado mediante solicitação.

---

## Próximos passos

- **Debêntures, próximas etapas:** identificar as incentivadas pelo cadastro da ANBIMA (e medir o desconto da isenção), histórico diário para ver se as divergências se resolvem a favor do modelo ou do mercado, e cronograma de vencimentos por emissor.
- **PD que varia com o ciclo (point-in-time):** ajustar a PD pela Selic e pelo PIB, já carregados, para captar o aumento do risco da nota 5 nos anos de juros altos; e testar o **atraso na entrega da DFP** como variável (Alliança e Estrela atrasaram a DFP antes do pedido).
- **Páginas setoriais desde 2010**, depois da revisão dos grupos econômicos de 2010–2015.
- **Empresas × economia:** crescimento real das empresas comparado ao do PIB.
- **Ficha de crédito da empresa:** uma página por empresa com nota, PD, critérios do screener, debêntures e os indicadores na Selic alta × baixa lado a lado.
- **Monitoramento semanal:** o que mudou desde a última atualização (notas, quadrantes, pedidos de recuperação e spreads).
- **Valuation:** cotações históricas da B3 para P/L, EV/EBITDA e dividend yield, cruzadas com o rating.

---

Autor: Kevin Estanislau

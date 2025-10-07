# Relatório – Diagnóstico e Propostas de Melhoria dos Processos de Compras

## Três Pilares de Análise
1. **Apontamentos da Auditoria**  
2. **Boas Práticas – Time Global**  
3. **Expertise e Benchmark de Mercado**

A proposta é alinhar os processos atuais de compras da GL Events a esses três pilares, buscando soluções estruturadas, sustentáveis e aderentes às melhores práticas globais.

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Alinhamento com diretrizes de governança global  
- Reforço da credibilidade do departamento de Compras perante auditorias e matriz  
- Criação de um modelo único, escalável e comparável entre unidades  

</details>

<details>
<summary><strong>📈 Nível de Maturidade do Processo de Compras</strong></summary>

O processo de compras deve evoluir continuamente em cinco níveis de maturidade:

| Nível | Descrição | Foco |
|-------|------------|------|
| **1 – Operacional** | Atuação reativa, compras por urgência, ausência de métricas. | Execução |
| **2 – Estruturado** | Fluxos documentados, início da padronização e controles. | Procedimentos |
| **3 – Controlado** | Implementação de SLAs e indicadores de performance. | Monitoramento |
| **4 – Integrado** | Alinhamento com orçamento, jurídico e controladoria. | Integração |
| **5 – Estratégico** | Compras com visão de supply chain, indicadores preditivos e compliance pleno. | Planejamento |

O objetivo é que a GL avance de um modelo predominantemente **operacional** para um modelo **estratégico**, medido trimestralmente por painéis de maturidade e compliance.

</details>

---
<details>
<summary><strong><span style="font-size: 20px; color:#0d47a1;">🔍 Correlação com Auditoria e 9 GO’s de Compras</span></strong></summary>

📊 **Base de referência:**  
Abaixo, a planilha completa com os apontamentos oficiais da auditoria e respectivas classificações (MAJOR, MINOR, OBS):

👉 [**EXECUTIVE SUMMARY – List of Identified Deficiencies (clique para abrir)**](https://glevents-my.sharepoint.com/:x:/r/personal/ricardo_nascimento_gl-events_com/_layouts/15/doc2.aspx?sourcedoc=%7BA49FE60E-D98A-4116-A99F-F4A7F9E6002F%7D&file=EXECUTIVE%20SUMMARY%20%E2%80%93%20List%20of%20identified%20deficiencies.xlsx&action=default&mobileredirect=true&DefaultItemOpen=1)

Essa planilha serviu como base para correlação **ponto a ponto** entre os apontamentos da auditoria e as propostas de melhoria descritas neste relatório.
<details>
<summary><strong>🧭 9 GO’s de Compras – Pilares Globais de Governança</strong></summary>

1. **GO1 – Governance & Compliance**  
   Garantir a segregação de funções, trilhas de auditoria e controles internos.  

2. **GO2 – Procurement Policy**  
   Assegurar a existência e aplicação de uma política formal de compras.  

3. **GO3 – Purchase Request (RC)**  
   Formalizar e aprovar previamente as requisições antes das cotações.  

4. **GO4 – Sourcing Process**  
   Conduzir processos de concorrência estruturados (RFI, RFQ, RFP, BID), com documentação completa.  

5. **GO5 – Supplier Management**  
   Homologar, avaliar e acompanhar a performance dos fornecedores.  

6. **GO6 – Contract Management**  
   Gerir contratos, vigências e cláusulas padrão em conformidade com as políticas corporativas.  

7. **GO7 – Purchase Order (PO)**  
   Emitir pedidos formalmente aprovados, vinculados ao orçamento e ao processo de compra.  

8. **GO8 – Payment Control**  
   Garantir integração entre Compras, Contas a Pagar e Controladoria, assegurando o controle de três vias (pedido, nota e pagamento).  

9. **GO9 – Performance & Reporting**  
   Monitorar KPIs, savings, compliance e relatórios de desempenho, fortalecendo a tomada de decisão baseada em dados.  

</details>



</details>

⚠️ Sumário de Apontamentos da Auditoria - A seguir, os principais apontamentos pela Auditoria Global, correlacionados aos temas tratados neste relatório.

| Nº | Tema do Apontamento | Descrição Resumida | Impacto | Correlação com GO’s | Status / Proposta |
|----|----------------------|--------------------|----------|----------------------|--------------------|
| **1** | **Qualification of the Need / Purchase Request (PR)** | PR (Pedido de Compra) não é emitido sistematicamente no SAP nem formalizado. PRs não qualificados nem revisados pela gestão (sem opção de aceitar/rejeitar). | **Risco alto de não conformidade e ausência de controle orçamentário.** | **GO3 – Purchase Request**<br>**GO1 – Governance & Compliance** | Endereçado na **Etapa 1 – Mapeamento do Cenário Atual** |
| **2** | **Approbation Workflow** | PO (Pedido de Compra) emitidas diretamente pelo requisitante. Fluxo de aprovação inadequado no EBMS. Ausência de revisão anual da matriz de aprovação. | **Violação da segregação de funções e falhas de governança.** | **GO1 – Governance & Compliance**<br>**GO7 – Purchase Order** | Endereçado em **Workflow e Governança** |
| **3** | **PO Raised After Contract** | 90% das POs são emitidas após a assinatura do contrato (até 78 dias depois). | **Risco de contratação sem cobertura orçamentária e desvio de compliance.** | **GO6 – Contract Management**<br>**GO7 – Purchase Order** | Endereçado em **Contratos e Negociações Anuais** |
| **4** | **Supplier Database Management** | Dados sensíveis (bancários) armazenados sem validação ou contrachecagem formal. | **Risco de fraude, inconsistência e exposição de dados.** | **GO5 – Supplier Management**<br>**GO1 – Governance & Compliance** | Endereçado em **Gerenciamento de Fornecedores** |

**Apontamento Auditado – ETAPA 1 (Classificação: MAJOR RISK)**  
*“Uma Requisição de Compra (RC) não é emitida sistematicamente no SAP, nem aprovada.”*  
*“A RC não é qualificado, não é revisado pela gestão adequada (sem opção de aprovar ou rejeitar).”*

**Correção Proposta neste Relatório:**  
✔ Aprovação Obrigatória de RC.\
✔ Implantação de modelo unificado de RC com bloqueio sistêmico no SAP para RC sem centro de custo e verba aprovada.  
✔ Reestabelecimento do fluxo de aprovação antes da emissão da PO (segregação de funções).  
✔ Inclusão de etapa de qualificação obrigatória (RFI/RFQ/RFP) como gate de controle.  
✔ Responsabilidade formal da área requisitante pela validação orçamentária.  

</details>

## 🔹Etapa 1 – Diagnóstico – Situação Atual

- O **solicitante não realiza uma tomada de preços prévia** antes de abrir a solicitação de compras.  
- Esse modelo **favorece ingerências e má gestão de verbas**, já que o requisitante **não possui visão clara de custo**.  
- Há **transferência indevida da responsabilidade orçamentária** para o setor de Compras, quando deveria permanecer na **área de origem da despesa**.  
- A **RC (Requisição de Compras) não passa por aprovação formal**, ficando a aprovação **restrita à PO (Pedido de Compra)**, onde o próprio requisitante atua como **aprovador final**.  
- Esse cenário **foge às práticas de mercado**, **fragiliza a imparcialidade** e **enfraquece o controle do processo**.  
- Observa-se **ausência de padronização nas requisições**, enviadas por diversos canais (e-mail, ligação, WhatsApp, Teams), **sem rastreabilidade nem detalhamento adequado**.  
- Em alguns casos, **não há RC formal**, resultando em **emissão de POs sem processo prévio**.


**Além disso, a RC não passa por aprovação formal, ficando a aprovação restrita à PO, onde o próprio requisitante atua como aprovador final — o que foge à prática de mercado e fragiliza a imparcialidade e o controle do processo.**  
Outro ponto crítico é a **ausência de padronização** nas requisições, que chegam por diversos canais como e-mail, ligação, WhatsApp ou Teams, **sem rastreabilidade ou detalhamento adequado** — e, por vezes, **sem RC formal**, resultando em **POs emitidas sem processo prévio**.

<details>
<summary><strong>📎 Modelo unificado de requisição (obrigatório)</strong></summary>

Para adequação às boas práticas de mercado, é fundamental implantar um **modelo unificado e obrigatório de RC**, contendo:

- **Produtos:** descrição, modelo, referência, quantidade, imagem, local e prazo de entrega.  
- **Serviços:** escopo técnico definido, **prazo**, **local de execução**, **forma de medição** e **responsável técnico**.

Sempre que o serviço for recorrente, o **escopo deve ser elaborado pela área solicitante**, e não pelo fornecedor — isso preserva a comparabilidade de propostas, a credibilidade e o poder de negociação.

O fortalecimento dessas etapas — **planejamento, formalização e padronização** — é essencial para garantir **transparência, previsibilidade e governança** em todo o ciclo de suprimentos.
</details>

<details>
<summary><strong>🚨 Quadro de riscos prioritários (motivo & impacto)</strong></summary>

**1️⃣ Ausência de aprovação formal da RC**  
**Motivo:** ponto mais crítico sob a ótica de auditoria e governança. Aprovação apenas na PO, pelo requisitante, **viola segregação de funções**.  
**Impacto:** risco de direcionamento, fragilidade de controle interno e **não conformidade** com compliance.

**2️⃣ Falta de padronização e rastreabilidade das requisições**  
**Motivo:** demandas por canais informais (e-mail, WhatsApp, Teams) **impedem controle e auditoria**, gerando retrabalho e inconsistência de dados.  
**Impacto:** dificulta qualificação, **prejudica geração de SLAs/KPIs** e compliance.

**3️⃣ Solicitações sem validação orçamentária prévia**  
**Motivo:** ausência de planejamento financeiro, compras analisadas só **após** cotação.  
**Impacto:** atrasos, retrabalhos e **perda de poder de negociação**.

**4️⃣ Uso de Compras apenas como tomador de preços**  
**Motivo:** simulações sem intenção real mobilizam time e fornecedores sem avanço para contratação.  
**Impacto:** **perda de credibilidade** no mercado e desperdício de esforço operacional.
</details>

<details>
<summary><strong>💰 Validação Orçamentária e Responsabilidade de Área</strong></summary>

Antes de acionar Compras, a **área requisitante** deve validar **verba** e **centro de custo** disponíveis.  
Recomenda-se configurar o SAP para **bloquear o envio de RC** sem orçamento/centro de custo aprovados.  
Este é o **marco de início** do processo e da **contagem do SLA**.
</details>

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Redefinição de responsabilidades e fortalecimento da governança  
- Maior previsibilidade orçamentária e controle das verbas por área  
- Otimização do tempo de Compras, priorizando negociações estratégicas  
- Redução de retrabalho e ganho de poder de barganha junto ao mercado
</details>

---

## Etapa 2 – Qualificação da Demanda (RFI, RFQ e RFP)

Quando a solicitação chega ao departamento de Compras, é fundamental aplicar um processo estruturado de qualificação da demanda, avaliando se se trata de um item de prateleira ou de um desenvolvimento.

<details>
<summary><strong>📌 Alinhamento com Auditoria (clique para expandir)</strong></summary>

Esta etapa atende apontamentos formais de auditoria, reforçando segregação de funções, critérios de priorização e trilha de auditoria de ponta a ponta do processo de compras.

</details>

### Objetivos da Qualificação
- Instituir SLA de atendimento da área de Compras  
- Aplicar RFI/RFQ/RFP/BID para detalhamento técnico e comercial  
- Categorizar as demandas: Spot, Desenvolvimento, Projeto ou Contrato  
- Classificar o nível de urgência: Baixa, Média, Alta e Desvio de Processo  
- Criar o conceito de Desvio de Processo, aplicável em situações emergenciais sem concorrência formal  

<details>
<summary><strong>📝 Requisitos mínimos para “RC completa” (gatilho de SLA)</strong></summary>

A contagem do SLA inicia **somente com RC completa**, contendo:

- **Tipo** (produto, serviço, projeto ou contrato)  
- **Natureza** (spot, recorrente, desenvolvimento ou emergencial)  
- **Grau de urgência** (baixa, média, alta ou desvio de processo)  
- **Centro de custo / orçamento vinculado (PEP, etc.)**  
- **Anexos obrigatórios** (foto/ficha técnica para produto; **escopo** para serviço)

Esse padrão melhora qualidade de entrada, reduz retrabalho e dá previsibilidade ao requisitante.

</details>

### Qualificação – Responsabilidade de Compras
Após o recebimento da RC, o time de Compras deve validar e qualificar a solicitação, confirmando a coerência das informações e definindo qual processo será aplicado: **RFI, RFQ, RFP ou BID.**

<details>
<summary><strong>📋 Quadro rápido – Classificação x Qualificação</strong></summary>

| Etapa            | Responsável  | Ação                                                                 | Objetivo                                                        |
|------------------|--------------|----------------------------------------------------------------------|----------------------------------------------------------------|
| **Classificação**| Requisitante | Define **tipo, natureza, urgência** e informa **orçamento**         | Contexto, responsabilidade orçamentária e priorização           |
| **Qualificação** | Compras      | **Valida** RC, escolhe **RFI / RFQ / RFP / BID** e conduz o processo| Isonomia, compliance e direcionamento correto do fluxo          |

**Compras atua como gatekeeper**: não (re)classifica; **valida e direciona** conforme a política.

</details>

<details>
<summary><strong>🧭 Qualificação e Fluxo de Processos (RFI / RFQ / RFP / BID)</strong></summary>

Essa qualificação garante que cada demanda siga o fluxo adequado, de acordo com sua natureza e complexidade:

| **Tipo de Demanda** | **Etapa / Ferramenta** | **Quando Utilizar** | **Resultado Esperado** |
|----------------------|------------------------|----------------------|-------------------------|
| **Pesquisa de soluções técnicas ou inovações para manutenção predial** | **RFI (Request for Information)** | Desenvolvimento(novos)e Fase inicial de projetos ou estudos de viabilidade | Mapeamento de mercado e identificação de fornecedores potenciais |
| **Materiais de reposição elétrica, hidráulica, EPIs e itens padronizados** | **RFQ (Request for Quotation)** | Itens de Prateleira - consumo recorrente e baixo risco | Itens Prateleira e obtenção de melhores preços e prazos em condições comparáveis |
| **Contratos de manutenção, limpeza técnica, climatização ou segurança** | **RFP (Request for Proposal)** | Serviços recorrentes e estratégicos | Seleção de fornecedor com base em desempenho, custo e SLA |
| **Obras civis, reformas estruturais e ampliações prediais** | **BID (Processo de Licitação / Concorrência)** | Após RFP, com escopo e orçamento definidos | Concorrência transparente e melhor custo-benefício global |
| **Projetos complexos de automação ou modernização predial** | **RFI + RFP + BID** | Desenvolvimento técnico de alto investimento | Processo completo de análise, cotação e contratação estratégica |
| **Serviços padronizados ou fornecimentos de alto valor** | **RFQ / BID** | Itens de prateleira com grande impacto financeiro | Garantia de competitividade, transparência e economia |
| **Reparos emergenciais em sistemas elétricos ou hidráulicos** | **Desvio de Processo (Formulário Emergencial)** | Situações críticas com urgência comprovada | Aquisição imediata com rastreabilidade e aprovação formal |

Essa estrutura padroniza o uso das ferramentas e reforça a rastreabilidade, garantindo que cada tipo de demanda siga o processo mais eficiente e aderente às boas práticas de compras corporativas.

</details>

<details>
<summary><strong>🆘 Desvio de Processo – requisitos de controle</strong></summary>

- **Formulário padrão obrigatório** (justificativa, valor, fornecedores envolvidos, motivo da não concorrência)  
- **Aprovação de Diretoria** para autorização da exceção  
- Registro em base própria para **indicadores de exceção** (% do total, valores, áreas, causas)  
- Auditoria periódica para evitar recorrência e endereçar ações corretivas  

</details>

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Melhoria na qualidade das solicitações e definição técnica das demandas  
- Redução de urgências e improvisos operacionais  
- Maior transparência e previsibilidade nas decisões de compra  
- Base estruturada para geração de indicadores e acompanhamento de performance  

</details>

---

## Indicadores (KPIs)

Com a qualificação estruturada da demanda, será possível:
- Mensurar o percentual de compras fora de catálogo  
- Identificar o volume de demandas urgentes  
- Medir o cumprimento do SLA de Compras  
- Monitorar níveis de concorrência, lead time e savings  

<details>
<summary><strong>📊 KPIs Estratégicos de Compras</strong></summary>

Além dos indicadores operacionais já existentes, é necessário monitorar KPIs estratégicos que expressem governança e eficiência global:

- **% de demandas com orçamento validado**  
- **Tempo médio de ciclo de compra (lead time total)**  
- **% de fornecedores homologados por categoria**  
- **Taxa de adesão a contratos vigentes (compliance contratual)**  
- **% de savings sustentados (não pontuais)**  

Esses indicadores fortalecem a previsibilidade, permitem análises por BU e suportam decisões táticas e de longo prazo.

</details>

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Criação de métricas auditáveis e indicadores de performance  
- Maior previsibilidade e controle sobre entregas  
- Identificação de gargalos e oportunidades de economia real  

</details>

---

## Workflow e Governança

Hoje, o solicitante atua também como aprovador final, o que compromete a imparcialidade e a concorrência.  
A nova proposta prevê que a aprovação ocorra no momento da requisição, com a obrigatoriedade de um orçamento prévio trazido pelo solicitante.  
Após a RC aprovada, a área de Compras assume o processo, realizando a qualificação comercial e definindo se se trata de uma compra de prateleira ou um desenvolvimento.  

<details>
<summary><strong>🤝 Integração Interdepartamental</strong></summary>

O processo de compras depende da **cooperação entre Compras, Controladoria e as áreas requisitantes**.  
Mais do que segregar funções, é necessário **alinhar objetivos e expectativas** por meio de ritos formais, como:

- Reuniões periódicas entre Compras, Financeiro e Controladoria para alinhamento de orçamento e pipeline.  
- Definição de **pontos de controle compartilhados** (RC completa, aprovação, concorrência, contrato).  
- Integração de dados entre sistemas (SAP, Netlex, Guepardo e BI).  

Essa governança colaborativa reduz retrabalhos e consolida Compras como área estratégica.

</details>

<details>
<summary><strong>🏁 Fechamento do processo competitivo (Award & Contratação)</strong></summary>

- **Relatório/Ata de julgamento**: critérios técnicos e comerciais, pesos e justificativa da escolha  
- **Comunicação de Award**: ciência às partes e registro no dossiê de compra  
- **Formalização**: emissão de **pedido/contrato** conforme a modalidade e controles de vigência  
- **Handover para Contract Management**: indicadores, SLAs e governance de execução  

</details>

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Segregação de funções e fortalecimento da integridade do processo  
- Eliminação de aprovações cruzadas e conflitos de interesse  
- Maior agilidade e clareza nas etapas do fluxo de compras  
- Padronização do workflow em conformidade com auditorias  

</details>

---

## Contratos e Negociações Anuais

- Consolidar demandas por BU, com controle de vigência, valores e descrição  
- Padronizar cláusulas contratuais e aditivos  
- Inserir campos obrigatórios: início, término, SLA, spend e descrição detalhada  
- Futuramente, bloquear POs para fornecedores sem contrato vigente  

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Redução de riscos contratuais e maior controle sobre vigências e escopos  
- Melhoria na rastreabilidade jurídica e operacional  
- Prevenção de contratações sem cobertura contratual  
- Visão consolidada de compromissos e prazos por BU  

</details>

---

## Gerenciamento de Fornecedores

### Homologação e Critérios
A base de fornecedores é extensa, reflexo da baixa criticidade na homologação.  
Devem ser adotados critérios mínimos:  
- Regime tributário e porte financeiro  
- Classificação fiscal  
- Existência de ambiente virtual (site, canal institucional)  
- Tempo mínimo de abertura da empresa  

### Scorecard de Fornecedores
Criação de um Scorecard de Desempenho, avaliando qualidade, prazo, conformidade e sustentabilidade.

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Base de fornecedores mais qualificada e confiável  
- Redução de riscos fiscais, jurídicos e reputacionais  
- Melhoria contínua via avaliação de desempenho (scorecard)  
- Aderência a critérios ESG e políticas globais de compliance  

</details>

---

## Catálogo e Rate Card

A aplicação de catálogos transforma o contrato em um instrumento estratégico de custo e qualidade.  
Isso garante concorrência contínua, redução de lead time e padronização de insumos.

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Consolidação de políticas de preço e fornecimento  
- Redução de lead time e aumento de previsibilidade  
- Facilitação das cotações e aprovações  
- Controle de qualidade e padronização de insumos e serviços  

</details>

---

## Compras de Pequeno Valor (até R$ 5.000)

O objetivo não é restringir, mas regulamentar.  
Aplicar travas sistêmicas no SAP: se um usuário não comprador realizar mais de três compras de R$ 5 mil com o mesmo fornecedor no mês, ou compras repetidas, o sistema deve bloquear a transação.

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Prevenção de fracionamento de compras e riscos de bypass  
- Maior controle e integridade das pequenas despesas  
- Automação de regras e redução de intervenção manual  

</details>

---

## Saving

O saving deve ser mensurado:
- A partir da tomada de preços prévia à aprovação da RC  
- Pela redução obtida frente ao menor preço anterior  
- Pelo ganho de gestão de estoque e eventuais rebates  

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Mensuração real dos ganhos obtidos em cada negociação  
- Criação de métricas de economia sustentada  
- Reforço da cultura de eficiência e gestão de valor  

</details>

---

## Make or Buy

Aplicar o conceito à realidade dos Venues, avaliando oportunidades de internalização de serviços hoje terceirizados, com estudo de viabilidade junto ao RH e demais áreas.

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Redução de custos fixos de terceiros no médio prazo  
- Melhor aproveitamento de recursos e produtividade interna  
- Decisões baseadas em análise técnica e econômica  

</details>

---

## Supply Chain Management

A proposta visa estruturar o processo de Compras para gerar indicadores confiáveis, possibilitando monitoramento contínuo da performance e integração com o Supply Chain.

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Integração entre planejamento, compras e operações  
- Visão de ponta a ponta da cadeia de suprimentos  
- Dados confiáveis para decisões estratégicas  

</details>

---

## Troubleshooting e Catálogo

A implantação do catálogo contribui diretamente para reduzir informalidades e fortalecer o controle dos processos de compras.

<details>
<summary><strong>⚠️ Gestão de Exceções e Desvios de Processo</strong></summary>

Deve ser criado um **repositório digital exclusivo para exceções**, contendo:

- **Formulário padrão** com motivo, valores, justificativa e aprovação da Diretoria;  
- **Classificação de exceção** (emergencial, técnica, jurídica, comercial);  
- **Indicadores de reincidência** por área e motivo;  
- **Relatório trimestral de exceções** apresentado à Diretoria e Auditoria.  

Esse controle formaliza a transparência e reforça o compromisso de melhoria contínua, permitindo corrigir causas recorrentes.

</details>

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Mitigação de desvios e informalidade processual  
- Aumento da eficiência e rastreabilidade das solicitações  
- Padronização operacional e melhoria contínua  

</details>

---

## Perguntas Norteadoras – Scorecard

- Revisão das políticas de fornecedores com critérios ESG  
- Inclusão de cláusulas ESG nos contratos  
- Avaliação de risco socioambiental dos fornecedores  
- Aderência ao código de conduta e políticas de compliance global  

<details>
<summary><strong>👁️ Benefícios (clique para expandir)</strong></summary>

- Aderência às políticas globais de sustentabilidade e ética  
- Reforço da imagem institucional e reputacional da GL  
- Maior controle sobre riscos sociais, ambientais e legais  

</details>

---

## Pontos de Atenção

- Gestão de Notas Fiscais: novo processo com GUEPARDO (implementação prevista para o próximo ano)  
- Concorrência: deve ser aplicada a partir da RC aprovada, não na etapa anterior  
- Escopo e Sistemas de Compras: necessidade de padronização e integração sistêmica  

<details>
<summary><strong>📣 Comunicação e Engajamento Interno</strong></summary>

A efetividade das mudanças depende da **adesão dos requisitantes e gestores**.  
Recomenda-se implementar um plano de comunicação e capacitação com:

- **Guias rápidos** sobre abertura de RC e tipos de demanda;  
- **Campanhas internas** de esclarecimento sobre papéis e responsabilidades;  
- **Treinamentos periódicos** presenciais e online;  
- **Dashboard de acompanhamento** da performance do processo.  

O objetivo é promover uma cultura em que Compras seja reconhecida como **parceira estratégica** e não apenas operacional.

</details>

<details>
<summary><strong>🧮 Matriz de Risco & Maturidade</strong></summary>

A adoção de uma **Matriz de Risco** permite priorizar esforços conforme o impacto e a probabilidade de falhas no processo:

| Criticidade | Exemplo de Ocorrência | Ação Recomendada |
|--------------|------------------------|------------------|
| **Alta** | Compras sem orçamento ou sem contrato | Revisão imediata e bloqueio sistêmico |
| **Média** | Fornecedor não homologado | Monitorar reincidência e reforçar controles |
| **Baixa** | Retrabalho administrativo | Treinamento e ajuste de fluxo |

O cruzamento dessa matriz com o **nível de maturidade do processo** permite traçar planos de evolução contínua e metas realistas para cada unidade.

</details>


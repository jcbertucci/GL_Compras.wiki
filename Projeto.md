# Plano de Ação – Estruturação de Processos de Compras e Sourcing

## Sumário Estrutural do Projeto

1. Padronização de Solicitações  
2. Processos de Compras e Negociação  
3. Sistema de Compras e Governança (Workflow Base – RC, baseline, aprovações, catálogo)  
4. Ganhos Específicos da RC Aprovada Antes da PO  
5. Handover e Operação – SP Expo  
6. Processos e Transações  
7. Contratos e Controle Sistêmico  
8. Indicadores, Monitoramento, Comunicação e Entregáveis  

---

<details>
<summary><strong>0. Arquitetura de Comunicação do Projeto e Ferramentas</strong></summary>

# 0. Arquitetura de Comunicação do Projeto e Ferramentas

Esta seção conecta o **conteúdo do plano** com a forma como ele será **apresentado e comunicado** para as áreas impactadas.

## 0.1. Documentos principais do projeto

Para comunicar a reestruturação de forma clara e consistente, o projeto será suportado por três tipos de documento:

1. **Documento-Mãe (este plano)**  
   - Formato: Word / Confluence.  
   - Conteúdo: visão completa da reestruturação, incluindo:
     - capítulos 1 a 8;  
     - detalhamento de processos;  
     - regras, critérios, workflows;  
     - apêndices com quadros e mapas.  
   - Público: áreas de Compras, Controladoria, Jurídico, TI, gestores-chave.

2. **Apresentação Executiva (PPT / Google Slides / PowerPoint online)**  
   - Conteúdo enxuto derivado deste plano:  
     - contexto / por que mudar;  
     - principais mudanças por macro-tema;  
     - ganhos (financeiros, de governança, de agilidade);  
     - cronograma e fases de implementação.  
   - Público: diretoria, comitês, sponsors, gestores.

3. **Guias Rápidos por Público**  
   - 1 página ou poucas páginas por perfil:
     - “Guia do Requisitante” (como fazer RC, qualificar demanda, o que muda na prática);  
     - “Guia do Aprovador” (como ler uma RC, o que analisar, relação baseline x aprovação);  
     - “Guia do Comprador” (visão do fluxo, responsabilidades, principais regras).  
   - Linguagem mais simples, foco em “o que eu tenho que fazer diferente”.

---

## 0.2. Mapas de processo (visual)

Os fluxos descritos nos capítulos 1, 2 e 3 serão traduzidos em **mapas visuais**, usando ferramentas como:

- **Miro / Mural / Lucidchart** (para desenho colaborativo dos fluxos);  
- **Visio / Draw.io / Figma** (se a TI já tiver padrão).

Exportação típica:

- Exportar os fluxos em **PNG / SVG / PDF**;  
- Inserir como figuras nos capítulos correspondentes (ex.: Cap. 3 – fluxo padrão de RC → PO);  
- Usar versões resumidas nos slides executivos.

---

## 0.3. Quadros “O que muda / Quem impacta / Como impacta / Ganhos / Ação”

Para cada capítulo (especialmente 1, 2, 3, 6 e 7), serão criados **apêndices em formato de tabela**, com as colunas:

- **O que muda**  
- **Quem impacta**  
- **Como impacta (na prática)**  
- **Ganhos**  
- **Ação necessária / Próximos passos**

Esses quadros serão usados:

- como **material de apoio** em workshops com as áreas;  
- como base para comunicação interna (intranet, e-mail, treinamentos);  
- como “cola” para o gestor explicar o projeto para o próprio time.

---

## 0.4. Ferramentas de gestão do projeto

Para gerenciar a implementação:

- **Kanban / Board** (Trello / Planner / Jira / Monday):  
  - cada capítulo (1 a 8) vira um **workstream**;  
  - cada ação detalhada vira um **card**, com responsável, prazo, status;  
  - permite acompanhar a execução de forma visual.

- **Power BI / Excel**:  
  - para consolidar indicadores de adoção (número de RCs aprovadas, % via catálogo, % desvios etc. – ligados ao Cap. 7).

---

</details>

<details>
<summary><strong>1. Padronização de Solicitações</strong></summary>

# 1. Padronização de Solicitações

Este capítulo define como as solicitações de compras passam a ser feitas na empresa, desde o primeiro pensamento do requisitante (“preciso comprar algo”) até o momento em que a demanda entra formalmente no fluxo de Compras.

O objetivo é que toda demanda siga um padrão único, evitando pedidos informais, re-trabalho, conflitos de interesse e perda de controle de verba.

---

## 1.1. Objetivos da padronização

- Definir um único ponto de entrada para demandas de compras (RC + Ambiente de Compras).  
- Eliminar pedidos informais (WhatsApp, e-mail sem padrão, telefonemas).  
- Garantir que toda solicitação tenha um orçamento prévio (baseline).  
- Criar uma cultura em que o gestor é dono da verba (ownership da verba), não apenas aprovador de PO.  
- Preparar o terreno para:
  - uso do módulo de contratos SAP,  
  - funcionamento de catálogo e rate card,  
  - e aplicação correta dos workflows de aprovação.

---

## 1.2. Ponto de partida: qualificação da demanda

Antes de solicitar qualquer compra, o requisitante deve responder à pergunta:

> “Que tipo de demanda eu tenho?”

No sistema, isso será registrado no campo:

**Qualificação da demanda** (substitui o campo “Tipo” atual), com as opções:

- RFI  
- RFQ  
- RFP  
- Desvio de Processo  
- Single Sourcing  
- Itens de Catálogo  

Essa qualificação:

- orienta como Compras vai tratar a demanda (Cap. 2),  
- define SLA padrão (tempo de resposta),  
- e já educa o requisitante sobre as modalidades de compra.

---

## 1.3. Instruções práticas sobre a qualificação da demanda  
*(RFI, RFQ, RFP, Tomada de Preço, Concorrência/BID, Single Sourcing, Desvio de Processo, Itens de Catálogo)*

Este tópico tem o objetivo de **explicar de forma simples e prática** cada modalidade utilizada no processo de compras, para que requisitantes, aprovadores e compradores falem a mesma língua.

A ideia é que qualquer pessoa, lendo apenas esta parte, consiga entender:

- o que significa cada sigla ou termo;  
- quando usar;  
- o que precisa fazer na prática.

> A qualificação escolhida pelo requisitante na RC (RFI, RFQ, RFP, Desvio de Processo, Single Sourcing, Itens de Catálogo) define como Compras irá conduzir o processo (Cap. 2) e qual será o SLA esperado.

---

### 1.3.1. RFI – Request for Information
serviço não tyem escopo e pode ser usado para tomada de preço
**O que é**  
A RFI é uma **consulta de informações ao mercado**. Serve para entender melhor:

- quais soluções existem;  
- quais fornecedores atuam naquela área;  
- tecnologias, capacidades, faixas de preço.

Não é uma cotação final, é uma **fase exploratória**.

**Quando usar**

- Quando ainda **não está claro o escopo** final;  
- Quando a área quer comparar **alternativas de solução** (tecnologias, modelos de serviço, formatos de contrato);  
- Antes de montar uma RFP ou um BID mais estruturado.

**O que o requisitante precisa fazer**

- Descrever o **problema ou necessidade** de forma clara, sem engessar a solução;  
- Envolver Compras para estruturar quais perguntas serão enviadas ao mercado;  
- Anexar, se existirem, documentos que ajudem a explicar o contexto (plantas, fotos, fluxos de processo etc.).

**Como Compras atua**

- Ajuda a montar o questionário de RFI;  
- Sugere fornecedores a serem consultados;  
- Consolida as respostas e apoia a área na leitura das opções.

**Ponto de atenção**

- A RFI **não substitui** a cotação nem o BID;  
- Ela é uma etapa anterior, para **clarear o escopo** e preparar uma futura RFQ/RFP mais assertiva.

---

### 1.3.2. RFQ – Request for Quotation  - caiu - 
 
**O que é**  
A RFQ é o **pedido formal de cotação**. É usada quando o escopo já está definido e o objetivo é **coletar preços e condições comerciais comparáveis**.

**Quando usar**

- Quando a necessidade é **pontual ou de menor complexidade**;  
- Quando o serviço/produto já está **bem definido** (quantidade, especificações, prazo);  
- Em tomadas de preço e cotações simples.

**O que o requisitante precisa fazer**

- Garantir que a RC tenha um **escopo claro** e completo;  
- Indicar prazos e restrições importantes (prazo de entrega, janela de execução, local etc.);  
- Enviar, via formulário de Compras, os anexos necessários (plantas, memorial descritivo, lista de materiais etc.).

**Como Compras atua**

- Estrutura a RFQ (modelo de pedido de cotação) e envia aos fornecedores;  
- Coleta e consolida as propostas;  
- Compara preços, prazos e condições;  
- Gera o **mapa comparativo** para decisão.

**Ponto de atenção**

- RFQ funciona melhor quando o escopo é **padronizável** entre fornecedores;  
- A qualidade da RFQ depende diretamente de uma RC **bem preenchida**.

---

### 1.3.3. RFP – Request for Proposal

**O que é**  
A RFP é um **pedido de proposta técnica + comercial**. Ela é utilizada quando a empresa precisa de uma **solução estruturada**, e não apenas de um preço.

**Quando usar**

- Projetos;  
- Serviços de médio/alto valor;  
- Contratos de longo prazo;  
- Situações em que o fornecedor precisa propor **metodologia, equipe, cronograma, indicadores de desempenho (SLAs)**.

**O que o requisitante precisa fazer**

- Definir claramente o **objetivo do projeto/serviço**;  
- Indicar requisitos mínimos (tecnologias, qualificação da equipe, experiência prévia, prazos críticos etc.);  
- Trabalhar junto com Compras na definição dos **critérios de avaliação** (peso técnico, peso preço, critério de desempate).

**Como Compras atua**

- Estrutura o documento de RFP;  
- Conduz o processo (envio, esclarecimentos, Q&A com fornecedores);  
- Consolida as propostas em **visão técnico-comercial**;  
- Suporta a área técnica na recomendação final.

**Ponto de atenção**

- A RFP exige mais tempo que uma RFQ simples;  
- Deve ser reservada para **temas relevantes**, em que o ganho de qualidade e segurança compensa o investimento de tempo.

---

### 1.3.4. Tomada de Preço

**O que é**  
A tomada de preço é uma **cotação simplificada**, com um fornecedor base, para **itens de menor valor e baixa complexidade**.

**Quando usar**

- Compras pontuais (ex.: pequenos materiais, serviços de rotina simples, itens não estratégicos);  
- Quando a empresa já conhece alguns fornecedores que prestam aquele serviço ou fornecem aquele item;  
- Quando o valor está dentro do limite definido na política para tomada de preço.

**O que o requisitante precisa fazer**

- Garantir que a RC traga o **escopo mínimo necessário**;  
- Respeitar as regras de baseline (sem marketplace 3P, sem orçamento informal em serviços);  
- Enviar a demanda ao Compras pelo formulário padronizado.

**Como Compras atua**

- Coleta **pelo menos 2–3 propostas** de fornecedores habilitados;  
- Compara preços e condições;  
- Recomenda o fornecedor mais adequado;  
- Formaliza isso na PO ou em contrato, conforme o caso.

**Ponto de atenção**

- Tomada de preço **não é** um BID completo, mas deve respeitar as regras de **qualificação de fornecedor e baseline**;  
- Não deve ser usada para **“empurrar” compras de alto valor** que deveriam estar em BID ou contrato.

---

### 1.3.5. Concorrência / BID

**O que é**  
A concorrência/BID é um **processo estruturado de competição** entre fornecedores, com:

- critérios de avaliação claros;  
- etapas de envio de propostas;  
- possibilidade de rodadas de negociação;  
- registro formal de decisão.

**Quando usar**

- Contratos de **maior valor**;  
- Serviços continuados;  
- Itens/serviços **críticos para operação**;  
- Construção de **catálogos** e **contratos guarda-chuva**.

**O que o requisitante precisa fazer**

- Descrever o escopo de forma robusta;  
- Indicar expectativas de prazo, nível de serviço, métricas de desempenho;  
- Apoiar Compras na avaliação técnica.

**Como Compras atua**

- Desenha e conduz o BID (cronograma, convites, esclarecimentos, recebimento de propostas, negociação);  
- Consolida resultado em **mapa técnico-comercial**;  
- Registra a decisão (justificativa, classificação dos fornecedores, recomendações futuras).

**Ponto de atenção**

- O BID normalmente é mais demorado do que uma tomada de preço, porque gera um **resultado estrutural** (contrato, catálogo, rate card);  
- O ganho é de **longo prazo**, com redução de esforço em compras recorrentes.

---

### 1.3.6. Single Sourcing

**O que é**  
Single Sourcing é a **contratação de um único fornecedor**, sem competição aberta, por motivo justificado.

**Quando usar**

- Exclusividade tecnológica ou comercial (fabricante único, garantia, licenças proprietárias);  
- Contratos globais/corporativos que determinam fornecedor;  
- Situações em que a competição é artificial (só um player realmente pode atender).

**O que o requisitante precisa fazer**

- Justificar claramente **por que só aquele fornecedor pode atender**;  
- Preencher o **Formulário de Single Sourcing**;  
- Encaminhar a RC com essa indicação de qualificação.

**Como Compras atua**

- Valida a justificativa;  
- Verifica riscos (preço, dependência, continuidade);  
- Propõe, se necessário, mecanismos de mitigação (cláusulas contratuais, revisões periódicas, benchmarks).

**Ponto de atenção**

- Single sourcing é **exceção**, não regra;  
- Sempre deve estar documentado e aprovado em nível hierárquico superior.

---

### 1.3.7. Desvio de Processo

**O que é**  
Desvio de processo é a **autorização formal para não seguir o fluxo padrão** (por exemplo, não fazer cotação, pular etapas ou regularizar algo já executado).

**Quando usar**

- Risco imediato à operação ou segurança;  
- Falha sistêmica que impeça uso do workflow normal;  
- Urgência real, não previsível, em que seguir o fluxo padrão geraria impacto desproporcional.

**O que o requisitante precisa fazer**

- Preencher o **Formulário de Desvio de Processo**, explicando:
  - motivo do desvio;  
  - risco de não executar;  
  - por que o fluxo normal não foi possível.  
- Encaminhar para aprovação conforme a política (gestor, diretoria, controladoria).

**Como Compras atua**

- Registra o desvio;  
- Apoia na formalização das compras emergenciais;  
- Alimenta base de dados de **desvios** para análise posterior.

**Ponto de atenção**

- Desvio de processo deve ser **monitorado por indicador**;  
- Uso recorrente pode indicar problema de planejamento ou de capacidade de atendimento do fluxo padrão.

---

### 1.3.8. Itens de Catálogo

**O que é**  
Itens de catálogo são **produtos ou serviços padronizados**, com:

- preços tabelados;  
- condições já negociadas em **BID prévio**;  
- registrados em **contratos SAP**.

**Quando usar**

- Compras recorrentes de itens já negociados em catálogo (ex.: materiais de manutenção, materiais de escritório, itens padrão de eventos etc.);  
- Quando a RC indicar “Itens de Catálogo” como qualificação, e houver contrato SAP ativo.

**O que o requisitante precisa fazer**

- Selecionar **“Itens de Catálogo”** na qualificação da RC;  
- Garantir que a RC esteja alinhada ao **catálogo** (item correto, unidade, quantidade, centro de custo, verba);  
- Após RC aprovada:
  - emitir a PO diretamente, se a política permitir; ou  
  - enviar a demanda a Compras para criação da PO com base no contrato.

**Como Compras atua**

- Na construção do catálogo: conduz BID com grandes players (Leroy, Obramax etc.);  
- Registra os resultados em **contratos SAP** com preços e condições;  
- Mantém e revisa o catálogo (reajustes, inclusão/exclusão de itens, troca de fornecedores).

**Ponto de atenção**

- Catálogo **não elimina** a necessidade de RC aprovada: a verba continua sendo aprovada na origem;  
- A grande vantagem é que **não há necessidade de BID a cada compra** de item catalogado – a concorrência já foi feita antes.

---

### 1.3.9. Quadro-resumo das qualificações da demanda

| Qualificação        | Quando usar                                                                 | Quem aciona primeiro       | Precisa de BID agora?                    | Usa contrato SAP?                        | SLA típico*                   | Observações-chave                                                                                           |
|---------------------|-----------------------------------------------------------------------------|----------------------------|------------------------------------------|-------------------------------------------|-------------------------------|------------------------------------------------------------------------------------------------------------|
| Tomada de preço                 |  |  |                |  |              |                |
| RFI                 | Quando ainda não se sabe exatamente qual solução/tecnologia usar; fase de estudo de mercado. | Área requisitante + Compras | Não. É fase exploratória.                | Não necessariamente. Pode levar a um futuro BID/contrato. | Ex.: 5 dias/ se necessário VT 10 dias             | Serve para entender opções, players, tecnologias e faixas de preço antes de fechar o escopo.              |
| RFQ                 | Quando o escopo já está definido e o objetivo é obter preços comparáveis.   | Área requisitante          | Sim, em formato de cotação estruturada.  | Ainda não, mas pode resultar em contrato ou PO direta.    | Ex.: 5 dias              | Usada em compras pontuais ou de menor complexidade, com foco em preço e condições comerciais.             |
| RFP                 | Quando é necessário avaliar proposta técnica + comercial (serviços, projetos, soluções complexas). | Área requisitante + Compras | Sim, como concorrência/BID formal.       | Pode originar contratos SAP e/ou POs vinculadas.          | Ex.: 10 dias/ se necessário VT 15 dias            | Envolve critérios técnicos, cronograma, metodologia, equipe, SLAs; exige análise mais profunda.           |
| Desvio de Processo  | Quando o fluxo padrão não pode ser seguido (urgência real, risco operacional, falha sistêmica etc.). | Área requisitante (com justificativa) | Não, via de regra dispensa BID, mas exige justificativa formal e aprovação extra. | Não é foco primário, pode gerar PO pontual.              | Ex.: tratar “o mais rápido possível”, com aprovação em poucas horas/dia | Sempre documentado em formulário de desvio; exceção, não regra. Monitorado por auditoria/compliance.      |
| Single Sourcing     | Quando só um fornecedor é elegível (exclusividade técnica, contrato global, garantia etc.). | Área requisitante + Compras | Não há BID competitivo, mas exige análise de mercado mínima e justificativa. | Pode e deve ser vinculado a contrato SAP, quando aplicável. | Ex.: 5 a 10 dias             | Sempre com Formulário de Single Sourcing, avaliação de risco e aprovações superiores.                      |
| Itens de Catálogo   | Quando o item já está em catálogo negociado (grande BID prévio com players como Leroy, Obramax etc.). | Área requisitante          | Não. O BID já foi feito anteriormente por Compras. | Sim. Deve usar contrato SAP para puxar preços tabelados. | Ex.: 0 a 2 dias (quase imediato) | RC aprovada + contrato SAP. Requisitante pode emitir PO (se política permitir) ou Compras emite sem novo BID. |

\* SLA típico: meramente ilustrativo – deve ser calibrado de acordo com a capacidade do time e complexidade das demandas.

---

## 1.4. RC como porta de entrada única

A partir desta reestruturação:

> Toda solicitação de compras começa com uma RC (Requisição de Compras) – devidamente preenchida, com orçamento prévio e aprovada.

Isso significa:

**Não haverá mais:**

- “pede pro comprador fazer um orçamento rapidinho”,  
- “faz uma PO direto sem RC”,  
- “manda um e-mail pro fornecedor e depois regulariza”.

O fluxo passa a ser:

1. Requisitante qualifica a demanda (RFI/RFQ/RFP/Desvio/Single/Catálogo);  
2. Preenche a RC no SAP (ou sistema equivalente);  
3. Insere o orçamento prévio (baseline);  
4. Envia a RC para aprovação via workflow interno.

Somente após a RC aprovada a demanda segue para Compras (ou diretamente para PO, no caso de itens de catálogo, conforme política).

---

## 1.5. Estrutura mínima da RC

A RC passa a ser um documento rico, com informações suficientes para Compras atuar com qualidade.

### 1.5.1. Campos obrigatórios (exemplo)

A RC deve conter, no mínimo:

- **Qualificação da demanda**  
  (RFI / RFQ / RFP / Desvio de Processo / Single Sourcing / Itens de Catálogo)

- **Descrição da necessidade**  
  (o que será comprado / serviço prestado, com breve detalhamento)

- **Centro de custo / projeto / evento**

- **Quantidade estimada**

- **Prazo desejado** (data limite)

- **Justificativa da necessidade**

- **Orçamento prévio (baseline)**  
  - valor total,  
  - fonte de referência (orçamento de fornecedor, tabela, contrato etc.)

- **Anexos relevantes**  
  (escopo técnico, memorial descritivo, prints, plantas, etc.)

Esses campos podem ser ajustados à realidade da empresa, mas a lógica é:

> RC fraca = Compras fraca / RC forte = Compras forte.

---

## 1.6. Orçamento prévio (baseline) – regras de uso

O orçamento prévio deixa de ser “algo que às vezes tem, às vezes não” e passa a ser obrigatório em toda RC. Ele será a linha de base (baseline) para:

- negociação,  
- controle de budget,  
- e trava da PO (Cap. 3).

### 1.6.1. Serviços – combate à informalidade

Para serviços, não é aceitável utilizar como orçamento prévio:

- empresas muito pequenas sem estrutura ou claramente informais,  
- situações em que o preço baixo se explica pela falta de adequação trabalhista/fiscal.

**Racional:**

Um orçamento “barato demais” de empresa informal não pode ser baseline. Ele distorce a negociação e incentiva práticas que a empresa não quer patrocinar.

Na prática:

O requisitante deve buscar orçamentos de fornecedores que:

- atendam critérios mínimos de qualificação (tempo de abertura, regularidade fiscal etc.),  
- sejam aderentes à política de cadastro de fornecedores.

---

### 1.6.2. Materiais – vedação de marketplace

Para materiais:

**Não pode usar como baseline:**

- preços de marketplace (Mercado Livre, anúncios de terceiros em plataformas, etc.);

**Pode usar:**

- preços de grandes varejistas 1P (venda direta pelo varejista: Leroy Merlin, Obramax, etc.) como referência de mercado.

**Racional:**

Preços de marketplace são voláteis, pouco rastreáveis e frágeis para auditoria. Já preços de grandes varejistas 1P são referências mais estáveis e auditáveis.

---

## 1.7. Workflow: aprovadores da PO migram para a RC

Hoje o fluxo de aprovação está concentrado na PO. Na nova governança, a lógica é:

> Os aprovadores que hoje aprovam a PO passam a aprovar a RC.

Isso gera duas consequências importantes:

- A gestão da verba passa a ser feita na origem da demanda, antes de Compras atuar;  
- O módulo de contratos SAP e o uso de catálogo passam a funcionar como desenhado pelo sistema.

---

### 1.7.1. O que muda para o requisitante

Ele sabe que:

- sem RC aprovada, nada segue para Compras;  
- o orçamento prévio será levado a sério, não é “número de fachada”;  
- o gestor da área realmente está assumindo a responsabilidade pela verba.

---

### 1.7.2. O que muda para os aprovadores

- Saem de uma lógica “aprovador de PO” no fim da cadeia;  
- Entram numa lógica de “gestor de orçamento” no início da cadeia (RC).

A aprovação passa a ser:

- sobre necessidade + verba + aderência às regras de baseline,  
- e não apenas sobre “pagar essa PO ou não”.

---

## 1.8. Ambiente de Compras e formulários padronizados

Depois da RC aprovada, a demanda entra no Ambiente de Compras, sempre por meio de formulário padronizado.

### 1.8.1. Formulário de Compras (demanda para o comprador)

O formulário (via portal, SharePoint, Forms, etc.) deve conter:

- Número da RC aprovada;  
- Qualificação da demanda (RFI/RFQ/RFP, Desvio, Single, Itens de Catálogo);  
- Resumo do escopo;  
- Prazos e restrições relevantes;  
- Eventuais anexos adicionais.

Esse formulário substitui pedidos informais por e-mail/WhatsApp e garante que Compras receba tudo padronizado.

---

### 1.8.2. Outros formulários relacionados

Para reforçar a padronização, serão criados:

- **Formulário de Single Sourcing**  
  (justificativa, riscos, aprovações extras).

- **Formulário de Desvio de Processo**  
  (motivo da urgência, impacto se não fizer, quem aprova).

- **Modelos de escopo para serviços críticos**  
  (texto padrão a ser validado com o Jurídico).

- **Formulário de devolução / correção de processo**, quando a RC não atende os requisitos mínimos.

---

## 1.9. Itens de Catálogo – simplificando a solicitação

Na qualificação “Itens de Catálogo”:

- O requisitante ainda assim cria RC e ela passa pelo workflow de aprovação (verba).  
- Como o item já faz parte de um catálogo negociado e está vinculado a contrato SAP:
  - não há necessidade de novo BID, pois Compras já atuou antes, no grande BID de construção do catálogo.

Após RC aprovada:

- o requisitante pode, se a política permitir, emitir diretamente a PO referenciando o contrato;  
- ou encaminhar para Compras emitir a PO usando o contrato, sem nova negociação.

Itens de catálogo são a forma mais rápida e segura de comprar itens recorrentes, pois combinam:

- padronização de solicitação (RC + qualificação),  
- orçamento prévio,  
- e preço já negociado via contrato SAP.

---

## 1.10. Responsabilidades na padronização de solicitações

**Requisitante**

- Qualificar corretamente a demanda (RFI/RFQ/RFP/Desvio/Single/Catálogo).  
- Preencher RC com todas as informações obrigatórias e orçamento prévio adequado.  
- Respeitar as regras de baseline (sem informalidade em serviços, sem marketplace para materiais).  
- Encaminhar a RC para aprovação no workflow.

**Gestor/aprovador**

- Analisar a RC sob a ótica de:
  - necessidade real;  
  - aderência ao orçamento da área;  
  - riscos (serviço informal, referência inadequada de preço).  
- Assumir ownership da verba, não apenas “apertar botão”.

**Departamento de Compras**

- Recusar demandas sem RC aprovada ou com baseline inadequado.  
- Atuar de forma coerente com a qualificação da demanda.  
- Orientar requisitantes sobre o uso correto de catálogo, contratos e formulários.

---

## 1.11. Ganhos esperados com a padronização

- Visão única de todas as solicitações de compras, desde o nascimento.  
- Redução de canais paralelos (WhatsApp, e-mail solto), diminuindo confusão e retrabalho.  
- Maior controle de orçamento, com baseline claro e RC aprovada antes de envolver Compras.  
- Preparação para uso pleno do SAP:
  - módulo de contratos,  
  - catálogos,  
  - rate card.  
- Base sólida para auditoria:
  - cada compra tem uma RC aprovada,  
  - um baseline rastreável  
  - e um fluxo claro.

---

</details>

<details>
<summary><strong>2. Processos de Compras e Negociação</strong></summary>

# 2. Processos de Compras e Negociação

Este capítulo estabelece como a empresa passa a comprar: quais modalidades utilizar, em que situações, quais exceções são admitidas e quais critérios asseguram imparcialidade, competitividade e conformidade com orçamento e auditoria.

O objetivo é sair de uma lógica informal ou tratada como “commodity” e avançar para um modelo padronizado, rastreável e alinhado à cultura de gestão de verba.

---

## 2.1. Objetivos do novo modelo de processos de compras

- Garantir imparcialidade e confiabilidade na seleção de fornecedores.  
- Assegurar aderência ao orçamento prévio (“ownership da verba”).  
- Reduzir a informalidade, especialmente em serviços.  
- Diminuir retrabalho e tempo de ciclo em BID e cotações repetitivas.  
- Atender às exigências de auditoria interna e externa.  
- Criar uma linguagem comum sobre tomada de preço, BID, RFQ, RFP, RFI, single sourcing, desvio de processo e itens de catálogo.

**Quem é impactado:**  
Todas as áreas requisitantes, time de Compras, Jurídico, Controladoria, Financeiro e áreas de apoio envolvidas em aprovação de orçamento.

---

## 2.2. Conceitos e definições – referência

As definições das modalidades utilizadas (RFI, RFQ, RFP, tomada de preço, concorrência/BID, single sourcing, desvio de processo e itens de catálogo) estão consolidadas no **item 1.3** deste documento.

Neste capítulo, essas definições são consideradas **como premissa** e o foco passa a ser:

- **como escolher** a modalidade correta;  
- **quando** usar cada uma delas;  
- **quais regras** e **critérios** devem ser seguidos.

---

## 2.3. Critérios para escolha da modalidade

A escolha entre tomada de preço, BID, single sourcing, desvio de processo ou uso de catálogo deixa de ser decisão informal e passa a seguir critérios pré-estabelecidos, que serão detalhados na política específica.

De forma geral:

**Tomada de preço**

- Valor até \[definir valor] e baixa complexidade técnica;  
- Escopo padronizado, sem grande risco de desempenho;  
- Fornecedores disponíveis em quantidade suficiente.

**Concorrência / BID**

- Valor acima de \[definir valor] e/ou contratos de longo prazo;  
- Serviços contínuos ou itens críticos para operação;  
- Necessidade de comparar propostas em múltiplos critérios (técnico + comercial).

**Single sourcing**

- Apenas quando se enquadrarem critérios objetivos (ver item 2.6).

**Desvio de processo**

- Situações de urgência real, risco operacional ou outra exceção estruturada (ver item 2.7).

**Itens de catálogo**

- Quando o item já foi negociado em BID prévio e está contemplado em contrato SAP com preços tabelados, conforme Capítulo 3.

**O que muda:**

A escolha da modalidade deixa de depender apenas de hábito ou preferência da área requisitante e passa a ser uma decisão parametrizada, documentada e alinhada com o nível de risco, valor e impacto da compra.

---

## 2.4. Regras para itens de prateleira e referência de preços

Para compras em varejistas e uso de preços públicos como referência:

Será adotada a distinção entre:

- **Itens de prateleira (1P):** vendidos diretamente pelo grande varejista, com nota fiscal própria.  
- **Itens de marketplace (3P):** vendidos por terceiros na plataforma do varejista.

Regras gerais:

- Preços de grandes varejistas 1P podem ser considerados como parâmetro de mercado em tomadas de preço e análises de competitividade.  
- Preços de marketplace (3P) não serão adotados como referência formal para tomada de preço, por apresentarem maior volatilidade e menor controle de origem.  
- Compras em varejo não podem ser usadas para contornar processos de BID ou orçamento, especialmente em casos de estouro de budget.

**Quem é impactado:**  
Todas as áreas que utilizam varejo para aquisições emergenciais ou de baixo valor, além de Compras e Controladoria.

---

## 2.5. Contratação de serviços e mitigação da informalidade

Para reduzir riscos de informalidade na contratação de serviços, serão adotados critérios mínimos de qualificação do prestador, tais como (a detalhar em política):

- Tempo mínimo de existência da empresa (ex.: mais de 1 ano).  
- Situação fiscal regular.  
- Atividade compatível com o serviço contratado.  
- Atendimentos a requisitos específicos (alvarás, registros profissionais, certificações, quando aplicável).

Além disso:

- Escopos de serviço devem ser descritos de forma clara e objetiva, preferencialmente por meio de formulários e textos padrão, a serem validados com o Jurídico.  
- Contratações recorrentes devem ser preferencialmente estruturadas via contratos guarda-chuva, vinculados a rate cards e catálogos.

**O que muda:**

A contratação de serviços passa a seguir critérios de formalidade e qualificação mínimos, reduzindo contratações “informais” e exposições jurídicas.

---

## 2.6. Single Sourcing – uso e justificativa

O single sourcing (contratação de um único fornecedor) passa a ser exceção, permitida apenas quando:

- Houver exclusividade técnica ou comercial comprovada (fabricante único, tecnologia proprietária, manutenção de garantia etc.).  
- Existirem contratos globais/corporativos vigentes que determinem o fornecedor.  
- Houver histórico de performance que justifique a continuidade com um único parceiro (desde que combinado com avaliação de risco e mercado).  
- A natureza do objeto inviabilize competição real.

**Obrigatoriedade:**

Em todos os casos de single sourcing, será obrigatório o preenchimento de **Formulário de Single Sourcing**, contendo:

- Justificativa técnica e/ou comercial;  
- Avaliação de riscos;  
- Aprovação de nível hierárquico superior (ex.: gestor da área + Compras + Controladoria, conforme política).

**Quem é impactado:**  
Áreas técnicas/especialistas, Compras, Controladoria e Jurídico.

---

## 2.7. Desvio de processo – quando é permitido

O desvio de processo é a autorização formal para não seguir o fluxo padrão de compras (por exemplo, dispensar cotação ou BID), em situações específicas previamente definidas.

Exemplos (a serem detalhados na política):

- Risco imediato à operação ou segurança, que demande ação emergencial.  
- Falha sistêmica que impeça o uso do workflow normal.  
- Demandas urgentes não previsíveis, cuja postergação gere impacto desproporcional ao negócio.

Regras gerais:

Todo desvio de processo deverá:

- Estar documentado em formulário específico de desvio, com justificativa detalhada;  
- Ser aprovado por nível hierárquico superior (ex.: Diretoria/Controladoria);  
- Ser registrado em base de dados para acompanhamento periódico (indicador de desvios).

**O que muda:**

Deixa de existir “jeitinho” para fugir do processo; sempre que o fluxo padrão não for seguido, isso será claramente classificado como desvio, com justificativa e aprovação.

---

## 2.8. Fluxo normal de compras – quando “está tudo certo”

Considera-se que o processo está dentro do fluxo normal de compras quando:

- A demanda nasce a partir de RC devidamente preenchida e aprovada, com orçamento associado.  
- A modalidade de compra (tomada de preço, BID, contrato, catálogo/rate card) está em linha com os critérios formais definidos.  
- Não há conflito de interesse: quem solicita não é o aprovador final da compra.  
- As regras para itens de prateleira, marketplace, serviços e qualificação de fornecedores são respeitadas.  
- Não há necessidade de desvio de processo nem de single sourcing sem justificativa aprovada.

**Ganhos:**

- Aumento da imparcialidade e da transparência.  
- Maior segurança para os aprovadores, que passam a operar em ambiente com regras claras.  
- Redução de questionamentos futuros por auditoria e jurídico.

---

## 2.9. Interface com qualificação de fornecedores e SLAs

Este capítulo se conecta diretamente com:

**Qualificação de fornecedores**

- Fornecedores habilitados para participar de tomada de preço ou BID devem cumprir critérios mínimos de qualificação.

**SLAs de atendimento de Compras**

- Prazo de análise de RCs, condução de BID, formalização de contratos e resposta a desvios de processo.

Quanto mais o fluxo segue o padrão, mais previsível e mensurável se torna o tempo de resposta de Compras.

---

## 2.10. Ganhos esperados com o novo modelo

**Culturais:**

- Fortalecimento da cultura de gestão de verba (orçamento prévio).  
- Redução da visão de Compras como mero “tirador de pedido”.  
- Maior percepção de justiça e transparência no relacionamento com fornecedores.

**Processuais:**

- Clara distinção entre tomada de preço, BID, single sourcing, desvio de processo e itens de catálogo.  
- Menos retrabalho com cotações fragmentadas e negociações desalinhadas.  
- Melhor alinhamento com áreas técnicas e com o Jurídico.

**De controle e auditoria:**

- Menor risco de conflito de interesse (solicitante não sendo aprovador final único).  
- Fluxo alinhado à lógica de auditoria, com trilha de aprovação e justificativas.  
- Base de dados mais rica para análise de desvios, exceções e oportunidades de melhoria.

---

</details>

<details>
<summary><strong>3. Sistema de Compras e Governança (Workflow Base)</strong></summary>

# 3. Sistema de Compras e Governança  
## Fluxo Padrão de Requisição, Aprovação e Compras (Workflow Base)

Este capítulo descreve o fluxo padrão que toda demanda de compras deve seguir, desde a qualificação inicial (RFI/RFQ/RFP/Itens de Catálogo/Desvio/Single) até a emissão e aprovação da PO, incluindo o uso de orçamento prévio (baseline) e as regras de aprovação por valor.

Esse fluxo será a referência principal; variações e exceções serão tratadas em capítulos específicos.

---

## 3.1. Visão geral do fluxo

Em linhas gerais, o fluxo passa a ser:

1. Qualificação da demanda (RFI, RFQ, RFP, Itens de Catálogo, Desvio de Processo, Single Sourcing).  
2. Criação da RC com orçamento prévio (baseline).  
3. Aprovação da RC (workflow invertido: aprovadores da PO migram para a RC).  
4. Envio da RC aprovada para Compras via formulário/ambiente de compras.  
5. Atuação de Compras conforme a qualificação (RFI/RFQ/RFP, Itens de Catálogo, desvio, single).  
6. Emissão da PO com trava de baseline.  
7. Aprovação da PO conforme faixas de valor e respeito ao baseline.

---

## 3.2. Etapa 1 – Qualificação da demanda (RFI, RFQ, RFP, Desvio, Single, Itens de Catálogo)

Antes de iniciar qualquer requisição, o requisitante deve selecionar a **Qualificação da demanda** no sistema (campo que substitui o “Tipo” atual):

**Qualificação da demanda:**

- RFI  
- RFQ  
- RFP  
- Desvio de Processo  
- Single Sourcing  
- Itens de Catálogo  

### 3.2.1. Opções de qualificação

- **RFI** – quando é necessário levantar informações de mercado/soluções antes de fechar o escopo.  
- **RFQ** – quando o escopo está definido e o objetivo é obter cotação de preço.  
- **RFP** – quando é necessário receber proposta técnica + comercial estruturada.  
- **Desvio de Processo** – quando o fluxo padrão não pode ser seguido, conforme regras da política.  
- **Single Sourcing** – quando apenas um fornecedor é elegível, conforme critérios formais.  
- **Itens de Catálogo** – utilizada quando o item/serviço já está contemplado em contratos SAP e catálogo pré-negociado, oriundos de um grande BID realizado previamente pelo Departamento de Compras.

Cada qualificação terá um SLA padrão, definido em tabela própria (ex.: RFQ simples, RFP complexa, Itens de Catálogo etc.), dando previsibilidade à área requisitante.

---

## 3.3. Etapa 2 – Criação da RC com orçamento prévio (baseline)

Definida a qualificação da demanda, o requisitante deve criar a RC, obrigatoriamente contendo um:

> **Orçamento prévio (baseline)**

Esse orçamento será usado como linha de base para:

- Verificar aderência da proposta final.  
- Controlar estouro de budget.  
- Servir de referência para a negociação de Compras.

### 3.3.1. Regras para o orçamento prévio em serviços

Para serviços, o orçamento prévio não pode:

- Utilizar empresa muito pequena ou informal como referência de preço quando isso:
  - Indica possível informalidade na relação de trabalho;  
  - Demonstra falta de aderência a requisitos trabalhistas, tributários ou regulatórios.

### 3.3.2. Regras para o orçamento prévio em materiais

Para materiais, o orçamento prévio não pode:

- Utilizar preços de marketplace (Mercado Livre, anúncios de terceiros em plataformas, etc.) como base.

Valem somente referências de grandes varejistas 1P (o próprio varejista vendendo, e não terceiros usando a plataforma).

---

## 3.4. Etapa 3 – Aprovação da RC (inversão do workflow atual)

O workflow atual, que hoje atua na fase da PO, será invertido:

> Os aprovadores que hoje aprovam a PO passarão a aprovar a RC.

Ou seja, a validação de verba, necessidade e aderência ao orçamento ocorre na RC, antes de envolver Compras na cotação/negociação.

> “Nada segue para Compras sem RC aprovada.”

A RC com orçamento prévio passa pelo workflow de aprovação interno (gestor, diretoria, controladoria – conforme alçadas definidas).  
Somente após RC aprovada é que a demanda segue para o Departamento de Compras.

---

## 3.5. Etapa 4 – Envio ao Departamento de Compras

Com a RC aprovada, o requisitante acessa o Ambiente de Compras e:

- Preenche o formulário de Compras, contendo:
  - Número da RC aprovada;  
  - Qualificação da demanda (RFI/RFQ/RFP, Itens de Catálogo, desvio ou single);  
  - Escopo resumido;  
  - Prazos desejados;  
  - Informações complementares necessárias.  

- Envia o formulário ao Departamento de Compras, que passa a ser o “dono” do processo a partir desse ponto.

**Exceção estruturada – Itens de Catálogo:**

Dependendo da política, para Itens de Catálogo o requisitante poderá emitir a PO diretamente com base em contrato SAP, sem necessidade de acionar Compras, desde que respeitadas as permissões e alçadas definidas.

---

## 3.6. Etapa 5 – Atuação de Compras conforme qualificação da demanda

Ao receber a demanda (exceto nos casos em que o requisitante pode emitir PO diretamente por catálogo):

O comprador verifica a qualificação marcada na RC/formulário:

- RFI  
- RFQ  
- RFP  
- Desvio de processo  
- Single Sourcing  
- Itens de Catálogo (quando a PO será criada por Compras, mesmo sem novo BID)

Em função disso, ele segue o fluxo adequado (conforme Capítulo 2):

- Conduz RFI, RFQ ou RFP conforme escopo.  
- Registra e valida pedidos de desvio de processo.  
- Analisa e formaliza pedidos de single sourcing.  
- Para Itens de Catálogo, utiliza diretamente contratos SAP e tabela de preços vigente, sem novo BID.

Ao final da etapa de negociação/definição de fornecedor (quando aplicável), o comprador está pronto para emitir a PO, respeitando o baseline estabelecido na RC.

---

## 3.7. Etapa 6 – Emissão da PO com trava de baseline

Na emissão da PO, o sistema compara:

> **Valor da PO x Orçamento prévio (baseline) da RC**

As regras são:

**Se o valor da PO for MAIOR que o baseline:**

- A PO não permite aprovação (trava sistêmica).  
- O comprador deve:
  - Analisar a causa (erro de orçamento? aumento de escopo? mudança de preços?);  
  - Enviar e-mail ao seu gestor (e/ou área responsável) para definir:
    - Se será feita revisão do orçamento/RC;  
    - Se haverá nova aprovação de verba;  
    - Ou se o escopo será ajustado.

**Se o valor da PO for IGUAL ou MENOR que o baseline:**

- A PO pode seguir para aprovação, respeitando a alçada por valor (ver 3.8).

---

## 3.8. Etapa 7 – Aprovação da PO por faixas de valor

Uma vez respeitado o baseline, a PO entra no fluxo de aprovação com as seguintes regras:

**Caso 1: PO menor que o baseline e menor que R$ 10.000**

- Não há necessidade de aprovação do Gestor de Compras.  
- Fluxo sugerido:
  - Validação automática/simplificada em Compras ou aprovação em nível operacional.

**Caso 2: PO menor ou igual ao baseline e acima de R$ 10.000 até R$ 300.000**

A PO segue:

- Aprovação do Departamento de Compras;  
- Aprovação do Gestor de Compras.

**Caso 3: PO menor ou igual ao baseline e acima de R$ 300.000**

A PO segue:

- Aprovação do Departamento de Compras;  
- Aprovação do Gestor de Compras;  
- Aprovação do Diretor (nível diretivo).

(Os valores podem ser calibrados depois, mantendo a lógica de faixas.)

---

## 3.9. Qualificação “Itens de Catálogo” e uso de contratos SAP

A qualificação “Itens de Catálogo” é aplicada quando o objeto da compra já pertence a um catálogo estruturado de produtos, resultado de um grande BID prévio conduzido pelo Departamento de Compras com grandes players de mercado (ex.: Leroy Merlin, Obramax e outros fornecedores de grande porte).

### 3.9.1. Construção do catálogo

O Departamento de Compras conduz um BID estruturado com grandes fornecedores, definindo:

- Lista de itens padronizados (SKU, descrição, unidade de medida);  
- Preços tabelados;  
- Condições comerciais (prazos, fretes, reajustes, níveis de serviço);  
- Período de validade (ex.: 6 a 12 meses).

As condições aprovadas são registradas no módulo de contratos do SAP, criando:

- Contratos SAP por fornecedor e categoria;  
- Tabelas de preços associadas a cada item catalogado.

Compras já fez o BID uma vez; o resultado vira um catálogo contratual dentro do SAP.

---

### 3.9.2. Dependência da aprovação de RC no SAP

Nas conversas com a DLW foi identificado que:

- Para que o módulo de contratos funcione plenamente no SAP, é necessário que esteja habilitada a **aprovação de RC**.  
- O modelo atual, sem workflow de aprovação na RC, impede o uso correto do módulo de contratos.

Portanto, a mudança de workflow (aprovação na RC) é:

- Alinhamento ao benchmark de mercado, e  
- Uso do SAP conforme seu desenho natural.

---

### 3.9.3. Fluxo para Itens de Catálogo

Quando a demanda se enquadra como Itens de Catálogo:

1. O requisitante cria a RC, selecionando “Itens de Catálogo” na qualificação.  
2. A RC passa pelo workflow de aprovação (como qualquer outra RC), garantindo:
   - Verba aprovada;  
   - Centro de custo/projeto corretos;  
   - Alinhamento com orçamento.  
3. Após a RC aprovada, como os itens já estão:
   - Contratados via contratos SAP, e  
   - Com preços previamente cadastrados no sistema,  

existem duas possibilidades:

**Opção A – PO criada pelo requisitante:**

- O requisitante, dentro das suas alçadas e permissões, pode emitir diretamente a PO referenciando o contrato SAP (melhor prática).  
- O sistema puxa automaticamente os preços e condições.

**Opção B – PO criada pelo Departamento de Compras:**

- O requisitante encaminha a RC aprovada via Ambiente de Compras;  
- O comprador emite a PO usando o contrato SAP como referência, sem necessidade de novo BID.

---

### 3.9.4. Melhor prática: uso do contrato dentro da PO

A melhor prática é que:

- A PO seja vinculada ao contrato SAP correspondente (número de contrato / outline agreement), de forma que:
  - O sistema traga automaticamente o preço do item;  
  - Haja controle de saldo de contrato (consumo do teto);  
  - Fique registrada a ligação RC aprovada → contrato → PO.

---

### 3.9.5. Ganhos com a qualificação “Itens de Catálogo”

**Para o requisitante:**

- Processo mais rápido (pode, se autorizado, emitir PO diretamente com base em contrato).  
- Menos interação repetitiva com Compras para itens recorrentes.

**Para Compras:**

- Redução do volume de BID/cotação para itens padronizados.  
- Foco maior em negociações estratégicas e contratos guarda-chuva.

**Para a empresa:**

- Preços tabelados e previsíveis por 6–12 meses.  
- Melhoria de planejamento e orçamento.  
- Uso pleno do SAP conforme boas práticas de mercado.  
- Redução de riscos de desvio, informalidade ou compras fora de contrato.

---

## 3.10. Síntese do workflow base

1. Requisitante qualifica a demanda → RFI / RFQ / RFP / Itens de Catálogo / Desvio / Single.  
2. Cria RC com orçamento prévio (baseline) seguindo regras por tipo (serviço/material).  
3. RC entra no workflow de aprovação (aprovadores da antiga PO agora aprovam a RC).  
4. RC aprovada → Requisitante preenche formulário no Ambiente de Compras ou, no caso de catálogo, pode seguir direto para PO, conforme política.  
5. Compras assume a demanda, conduz RFI/RFQ/RFP ou trata desvio/single/catálogo.  
6. Compras negocia e emite PO respeitando o baseline da RC.  
7. Sistema trava PO acima do baseline → comprador aciona gestor para definição.  
8. PO ≤ baseline → entra no fluxo de aprovação por valor:
   - \< R$ 10k → sem aprovação do Gestor de Compras.  
   - ≥ R$ 10k e ≤ R$ 300k → Compras + Gestor de Compras.  
   - > R$ 300k → Compras + Gestor + Diretor.

---

</details>

<details>
<summary><strong>4. Ganhos Específicos com a RC Aprovada Antes da PO</strong></summary>

# 4. Ganhos Específicos com a RC Aprovada Antes da PO

Esta seção sintetiza os **ganhos diretos** da prática de **sempre aprovar a RC (com baseline) antes da PO**, conectando governança, sistema e dia a dia das áreas.

---

## 4.1. Governança e ownership da verba

- A decisão de gastar deixa de ser “no fim, na PO” e passa para a **origem da demanda**, na RC.  
- O gestor da área assume, de forma clara, o papel de **dono da verba**, e não apenas de “apertar botão” em PO.  
- Facilita reuniões de orçamento: é possível discutir **pipeline de RCs aprovadas**, não apenas POs emitidas.

---

## 4.2. Controle orçamentário e previsibilidade

- O baseline da RC passa a ser a “linha de base” para:
  - controle de estouro de budget;  
  - análise de variação entre previsto x contratado.  
- O Financeiro/Controladoria consegue enxergar o **compromisso de gasto** desde a RC, e não só no lançamento da PO.  
- Facilita projeção de fluxo de caixa e análise de **compromissos futuros**.

---

## 4.3. Qualidade da demanda que chega em Compras

- RC fraca gera cotação ruim; RC forte gera melhor negociação.  
- Ao exigir RC bem preenchida + baseline, a demanda chega em Compras:
  - mais clara;  
  - mais documentada;  
  - com menos idas e vindas.  
- Reduz o tempo gasto por Compras “reconstruindo” o escopo que deveria ter vindo da área.

---

## 4.4. Segurança jurídica e conforto para auditoria

- Cada compra passa a ter:
  - RC aprovada;  
  - baseline registrado;  
  - trilha de aprovações.  
- Isso gera **conforto para auditoria interna/externa**:
  - facilita rastreabilidade (“por que esse valor?” / “quem aprovou?”);  
  - reduz risco de questionamento sobre conflito de interesse.  
- A própria área requisitante e os aprovadores ganham **proteção**: está claro que a decisão foi tomada dentro de um processo.

---

## 4.5. Uso pleno do SAP (contratos, catálogos, rate card)

- Sem RC aprovada, o módulo de contratos não funciona como desenhado.  
- Com RC aprovada:
  - o SAP consegue **ligar RC → contrato → PO**;  
  - catálogos e rate cards podem ser usados em sua plenitude;  
  - os preços negociados em BID passam a ser **reutilizados de forma automática**.  
- A empresa deixa de usar o SAP como “emissor de PO” e passa a usar como **plataforma de governança**.

---

## 4.6. Separação saudável entre “definir o que comprar” e “comprar bem”

- RC aprovada = etapa em que a área de negócio define **o que precisa e quanto pretende gastar**.  
- Compras entra depois, para **comprar bem**, respeitando:
  - o baseline;  
  - a modalidade definida (RFI/RFQ/RFP, catálogo, etc.);  
  - as regras de governança.  
- Reduz pressão indevida sobre Compras (“dá um jeito de caber nesse orçamento mal feito”) e torna a discussão mais técnica.

---

## 4.7. Redução de “jeitinho” e desvios de processo

- Sem RC aprovada, é mais fácil:
  - emitir PO direta;  
  - negociar informalmente;  
  - regularizar depois o que já foi feito.  
- Com a trava de baseline na PO e a exigência de RC aprovada:
  - **desvios viram exceção formalizada** (formulário de desvio, aprovação extra);  
  - o “jeitinho” fica mais difícil e mais visível.  
- Isso melhora a percepção de **equidade** e combate a cultura de exceção permanente.

---

## 4.8. Melhoria real de savings

- Savings passam a ser medidos de forma mais séria:
  - baseline = orçamento prévio na RC;  
  - resultado = valor da PO/contrato.  
- Compras consegue demonstrar **saving real** (ex.: baseline R$ 100k, PO R$ 92k → saving de 8%).  
- Fica mais fácil mostrar para a diretoria o **valor gerado por Compras**, com dados objetivos.

---

## 4.9. Transparência e accountability entre áreas

- Fica claro **quem decidiu o quê, em que momento**:
  - área requisitante define necessidade e baseline;  
  - aprovadores avaliam e aprovam a RC;  
  - Compras conduz o processo dentro dos parâmetros.  
- Em eventuais divergências (“por que comprou isso?” / “por que custou isso?”), existe trilha clara:
  - RC;  
  - baseline;  
  - mapa de cotação/BID;  
  - PO.  
- Reduz discussões subjetivas e melhora o **clima entre áreas**.

---

## 4.10. Base de dados rica para indicadores e melhoria contínua

- Com RC aprovada antes da PO, o sistema passa a registrar:
  - valor orçado x valor contratado;  
  - tempo RC → PO;  
  - % de RCs com desvio de processo;  
  - % tratada via catálogo, contrato, BID etc.  
- Isso permite criar indicadores como:
  - aderência a baseline;  
  - percentual de savings;  
  - volume de exceções;  
  - taxa de uso de catálogo/contratos.  
- Esses dados alimentam ciclos de **melhoria contínua** (revisão de política, catálogo, contratos, SLAs).

---

## 4.11. Ganhos específicos para cada público

**Para o requisitante**

- Processo mais claro: sabe por onde começar (RC) e o que precisa preencher.  
- Maior previsibilidade de prazo (SLA ligado à qualificação).  
- Menos retrabalho com devolutivas de Compras pedindo mais informação.

**Para o gestor/aprovador**

- Visão consolidada das demandas da área (todas as RCs).  
- Conforto de estar aprovando algo alinhado às regras e políticas.  
- Redução de riscos pessoais de responsabilização por aprovações frágeis.

**Para Compras**

- Demandas melhor estruturadas.  
- Menos “bombeiro” e mais atuação estratégica (BID, contratos, catálogos).  
- Capacidade de mostrar savings e resultados de forma concreta.

**Para Auditoria/Jurídico/Compliance**

- Processo desenhado para ser **auditável** desde o início.  
- Redução de exposição em temas trabalhistas, fiscais e de integridade.  
- Facilidade de fazer testes de amostra (RC → PO → contrato → pagamento).

**Para a Diretoria**

- História clara para levar a conselho, controladores e matriz:  
  - “Gastos passam por RC aprovada, baseline, processo de compras definido e trilha sistêmica no SAP.”  
- Mais visibilidade sobre onde está o dinheiro e como está sendo contratado.  
- Base para decisões de ajuste de budget, investimentos e priorização.

---

## 4.12. Ganho adicional – Catálogo formalizado + contrato SAP

Com RC aprovada antes da PO e o uso de **catálogo formalizado + contrato SAP**, há um ganho específico e muito relevante:

- Quando existe um catálogo negociado (via BID) com um fornecedor e isso está registrado em contrato SAP:
  - **não é mais necessário rodar BIDs sequenciais** para cada compra daquele item;  
  - os aprovadores **não precisam mais analisar mapa com 3 preços** toda vez – porque a concorrência já foi feita antes, de forma estruturada.  

Na prática:

- se o item está no catálogo,  
- o contrato está cadastrado no SAP,  
- e a **RC já foi aprovada** (verba, necessidade, centro de custo, etc.),  

então o fluxo é simplesmente: **usar o contrato na PO**.

Isso traz para os aprovadores:

- **segurança** (sabem que já houve concorrência/BID);  
- **redução drástica de tempo gasto** revisando cotações repetitivas;  
- foco em exceções e temas realmente sensíveis.

**Resultado:**

- Catálogo + contrato SAP + RC aprovada =  
  → menos BIDs repetidos;  
  → menos análises de 3 preços;  
  → mais velocidade, com governança preservada.

---

</details>

<details>
<summary><strong>5. Handover e Operação – SP Expo</strong></summary>

# 5. Handover e Operação – SP Expo

*(a detalhar na próxima etapa do projeto)*

Sugestão de tópicos (para preencher depois):

- 5.1. Escopo específico para SP Expo  
- 5.2. Cronograma de handover (antes / durante / depois dos eventos)  
- 5.3. Interface Compras x Operação x Manutenção x Eventos  
- 5.4. Ajustes no fluxo padrão para picos de operação  
- 5.5. Checklist de go-live (treinamento, acessos, catálogo mínimo, contratos críticos)

---

</details>

<details>
<summary><strong>6. Processos e Transações (SAP/Fiori)</strong></summary>

# 6. Processos e Transações

*(a ser detalhado depois, conectado ao SAP/Fiori, transações-chave, etc.)*

- Mapeamento de transações SAP/Fiori por etapa do fluxo;  
- Papéis e permissões (quem pode criar RC, PO, contratos, etc.);  
- Boas práticas de registro (campos obrigatórios, textos padrão, anexos);  
- Integrações com financeiro, fiscal, estoque, inbound.

---

</details>

<details>
<summary><strong>7. Contratos e Controle Sistêmico</strong></summary>

# 7. Contratos e Controle Sistêmico

- Política de contratos guarda-chuva;  
- Construção e manutenção de catálogos;  
- Controle de saldo e teto contratual;  
- Rate card e reajustes;  
- Governança de renovação / encerramento de contratos.

# 7. Contratos e Controle Sistêmico  
## Integração Netlex + SAP + Power BI

Esta seção trata da **gestão contratual integrada**, conectando:

- **Netlex** – como repositório jurídico e fluxo de elaboração/assinatura;  
- **SAP (Contratos de Medição / Outline Agreements)** – como controle de teto de spend e amarração com RC/PO;  
- **SharePoint + Power BI** – como camada de consolidação, visualização e gestão para todos os envolvidos.

O objetivo é sair de um uso meramente “operacional” do contrato (pagar a fatura) e evoluir para um modelo em que:

- vigência, escopo, valores e aditivos sejam **claros, rastreáveis e padronizados**;  
- os dados possam ser **extraídos automaticamente** e usados para gestão proativa (renovações, consumo de teto, desempenho do fornecedor).

---

## 7.1. Objetivos da gestão contratual integrada

- Ter **relatórios confiáveis** de todos os contratos em vigor (Netlex) para alimentar um **repositório único** (SharePoint) e dashboards (Power BI).  
- Controlar **vigências** e **renovações** de forma proativa, com base:
  - nas datas contratuais e  
  - na avaliação do fornecedor (scorecard).  
- Usar o **SAP Contratos** como “teto sistêmico” de spend:
  - cada RC e PO consome o saldo desse contrato de medição;  
  - ao esgotar o teto, é necessário **aditivar** o contrato jurídico (Netlex).  
- Atender às demandas da auditoria:
  - reduzir casos de contrato feito **após** a PO;  
  - garantir alinhamento entre contrato jurídico, contrato SAP e execução financeira.

---

## 7.2. Problemas atuais na plataforma Netlex

Hoje, apesar de o Netlex ser uma plataforma de gestão de contratos, há **limitações que impedem o uso sistêmico dos dados**, entre elas:

1. **Relatórios deficitários**
   - O relatório exportado **não reflete tudo que foi alterado** após o preenchimento do questionário inicial.  
   - Alterações feitas na etapa de **“Editar contrato”** (pós-questionário) não aparecem corretamente no relatório.

2. **Campo “objeto” não padronizado**
   - Um dos campos mais importantes (“objeto”) normalmente vem com descrições genéricas, do tipo:  
     > “Fornecimento de bens/serviços conforme anexo”.  
   - Isso tira do aprovador a visão **do que está sendo contratado**; o e-mail de aprovação **não traz os anexos**, o que agrava o problema.  
   - Resultado: o gestor aprova sem ter clareza do escopo.

3. **Aditivos sem visão do valor total atualizado**
   - Aditivos muitas vezes registram apenas o **acréscimo de valor**, sem deixar claro o **novo valor total do contrato**.  
   - Na prática, o sistema e os relatórios confundem:
     - “valor adicional” x “valor total atualizado (base + aditivos)”.  
   - Fica difícil entender rapidamente **quanto já foi comprometido** naquele contrato guarda-chuva.

4. **Contratos HH / guarda-chuva sem teto explícito**
   - Em contratos de **hora-homem (HH)** ou guarda-chuva:
     - não há campo bem definido para o **valor máximo que o contrato comporta**;  
     - o objeto não traz premissas mínimas claras (ex.: “teto financeiro de R$ X para período Y”).  
   - Isso impede uma leitura rápida sobre **limite de exposição** com aquele fornecedor.

5. **Notificações limitadas de vigência**
   - O Netlex costuma notificar apenas a **pessoa que criou o contrato**, e não todos os stakeholders (compras, requisitante, jurídico, gestor da área).  
   - Isso torna ainda mais crítico que os **relatórios sejam confiáveis**, para que possamos:
     - extrair os dados;  
     - publicar no SharePoint;  
     - e usar o Power BI como “radar de vigência”.

---

## 7.3. Requisitos para um relatório de contratos confiável

Para que possamos automatizar a extração de dados do Netlex e alimentar o SharePoint/Power BI, são necessários alguns requisitos mínimos:

1. **Relatório baseado sempre na última versão do contrato**
   - O relatório deve refletir **a versão consolidada**, incluindo:
     - questionário inicial;  
     - alterações feitas em “Editar contrato”;  
     - aditivos aprovados.  
   - Ponto-chave: o campo “objeto”, vigências e valores precisam refletir a **situação atual**, não apenas o cadastro inicial.

2. **Campos essenciais padronizados**
   - Identificação única do contrato (ID Netlex + código interno).  
   - Fornecedor (nome e CNPJ).  
   - Unidade/empresa GL Events (CNPJ/filial).  
   - Tipo de contrato (fixo, HH, guarda-chuva, prestação de serviços, fornecimento, etc.).  
   - Data de início e data de término (e, se houver, data de renovação automática).  
   - Situação (ativo, encerrado, em renovação, rescindido, etc.).  
   - Valor:
     - valor original;  
     - soma dos aditivos;  
     - **valor total atualizado** (campo calculado ou explicitado).  

3. **Referência cruzada com SAP**
   - Campo para registrar o **número do contrato SAP** (outline agreement) associado.  
   - Com isso, conseguimos cruzar:
     - consumo do contrato no SAP (POs/medição)  
     - com dados jurídicos e de vigência no Netlex.

4. **Campos para gestão de renovação**
   - Flag de “renovação automática” x “renovação mediante avaliação”.  
   - Campo para linkar com **scorecard** do fornecedor (avaliado pelo requisitante).  
   - Data de “ponto de atenção para renovação” (ex.: 60 ou 90 dias antes do término).

---

## 7.4. Padronização do campo “objeto” e formulário específico

Para resolver o problema de objetos genéricos, a proposta é:

1. **Criar um “formulário de objeto” dentro do Netlex**
   - Estruturado em campos, por exemplo:
     - **Resumo do objeto** (1–2 frases claras);  
     - **Escopo principal** (lista de entregas/serviços);  
     - **Premissas e limites** (ex.: plafond financeiro, áreas atendidas, locais de execução);  
     - **Para contratos HH/guarda-chuva**:
       - valor máximo global;  
       - período de vigência;  
       - tipos de serviço cobertos.  

2. **Tornar o objeto “legível em texto corrido”**
   - A partir do formulário, o Netlex gera um texto padrão do objeto, que:
     - é inserido no corpo do contrato;  
     - aparece no e-mail de aprovação;  
     - aparece no relatório exportado.

3. **Obrigatoriedade de detalhamento mínimo**
   - Não permitir objetos apenas com “conforme anexo”.  
   - Anexos continuam sendo referência jurídica, mas o **texto do objeto** já deve dar visão clara a qualquer gestor/avaliador.

---

## 7.5. Tratamento de aditivos e valor total do contrato

Para resolver a confusão entre valor adicional e valor total, a proposta é:

- Em cada aditivo, o Netlex deve registrar:
  - **Valor do aditivo** (acréscimo ou redução).  
  - **Valor total atualizado do contrato** após o aditivo.  

- O relatório deve sempre trazer:
  - coluna de **valor original**;  
  - coluna de **soma dos aditivos**;  
  - coluna de **valor total atualizado** (para ser usada como referência principal nos dashboards).  

- Para contratos HH/guarda-chuva:
  - o **valor total atualizado** funciona como **teto de horas/serviços** para aquele período;  
  - isso será espelhado no **contrato SAP** correspondente.

---

## 7.6. Fluxo de dados: Netlex → SharePoint → Power BI

Com os relatórios confiáveis, o fluxo desejado é:

1. **Netlex**
   - Gera relatório completo e atualizado com:
     - vigências;  
     - valores;  
     - tipo de contrato;  
     - fornecedor;  
     - status;  
     - vínculo com contrato SAP.

2. **Extração automática / periódica**
   - Robô (RPA), integração ou export agendada extrai o relatório e grava em pasta controlada (ex.: SharePoint/OneDrive).

3. **SharePoint**
   - Tabelas de contratos em formato estruturado (Excel/CSV).  
   - Ambiente único acessível a Compras, Jurídico, Controladoria e áreas requisitantes.

4. **Power BI**
   - Dashboards para:
     - **vigências e renovações** (contratos a vencer em 30/60/90 dias);  
     - **consumo vs teto** (via integração com SAP);  
     - **distribuição de contratos por fornecedor, tipo, área, valor**;  
     - alertas visuais para contratos sem vínculo SAP, sem valor total definido, etc.

5. **Comunicação/substituição das notificações manuais**
   - Em vez de depender apenas de e-mails de alerta do Netlex para o criador do contrato:
     - os dashboards passam a ser **fonte de verdade** para todos os stakeholders;  
     - pode-se configurar **alertas no Power BI** (por e-mail) para contratos próximos do vencimento.

---

## 7.7. Integração com Contratos SAP (teto de spend)

A integração com o módulo de contratos do SAP traz uma camada adicional de controle:

1. **Criação do contrato SAP com teto financeiro**
   - Para cada contrato guarda-chuva/HH relevante, é criado um **contrato de medição no SAP** com:
     - fornecedor;  
     - lista de serviços/itens;  
     - **teto de valor** (alinhado ao valor total contratado no Netlex).

2. **Consumo via RC e PO**
   - RCs e POs passam a referenciar o **número do contrato SAP**, consumindo seu saldo.  
   - Conforme as medições e POs são lançadas, o saldo do contrato diminui.

3. **Esgotamento do contrato SAP**
   - Quando o teto é alcançado:
     - o SAP bloqueia novos lançamentos acima do saldo;  
     - é necessário **aditivar o contrato** (Netlex) e, em seguida, **atualizar o contrato SAP** com o novo teto.  
   - Isso impede que a empresa ultrapasse, sem controle, o valor originalmente pactuado.

4. **Alinhamento com apontamento da auditoria**
   - Redução de casos em que:
     - primeiro se faz a PO;  
     - só depois se formaliza o contrato.  
   - Passamos a operar com:
     - contrato jurídico (Netlex) → contrato SAP → RC/PO,  
     - tudo amarrado a um teto e a um processo de aprovação.

---

## 7.8. Ganhos esperados com a melhoria do Netlex + SAP

**Transparência e controle**

- Relatórios do Netlex passam a refletir a **realidade contratual** (vigência, objeto, valor total atualizado).  
- Painéis em Power BI oferecem visão consolidada para diretoria, compras, jurídico e áreas usuárias.

**Proatividade em renovações**

- Fácil identificação de contratos a vencer em 30/60/90 dias.  
- Possibilidade de cruzar:
  - proximidade de vencimento + scorecard do fornecedor →  
    decidir se renova, reabre BID ou encerra relação.

**Conformidade com auditoria**

- Redução de contratos feitos após a PO.  
- Clareza na relação:
  - contrato jurídico (Netlex);  
  - contrato SAP (teto de spend);  
  - execução financeira (POs, medições, pagamentos).

**Melhor leitura para aprovadores**

- Objetos padronizados e claros;  
- E-mails de aprovação com resumo do objeto (e, idealmente, link para os anexos);  
- Menos risco de aprovar “no escuro”.

**Gestão eficiente de contratos guarda-chuva/HH**

- Visão clara do **teto de cada contrato** e do **consumo acumulado**;  
- Menos risco de estouro de contrato sem percepção;  
- Ações de aditivo e renegociação mais bem embasadas.

---

> **Resumo da seção 7:**  
> - Ajustar o Netlex (questionário, objeto, aditivos, relatórios) para gerar dados confiáveis.  
> - Conectar esses dados ao SharePoint + Power BI para gestão compartilhada.  
> - Amarrar contratos jurídicos aos contratos SAP com teto de spend, usando RC e PO como ferramentas de controle.  
> - Atender auditoria, reduzir retrabalho e dar visibilidade real sobre “quanto, com quem e até quando” estamos contratando.

---

</details>

<details>
<summary><strong>8. Indicadores, Monitoramento, Comunicação e Entregáveis</strong></summary>

# 8. Indicadores, Monitoramento, Comunicação e Entregáveis

Aqui serão conectados:

**Indicadores e monitoramento**

- % compras via RC aprovada;  
- % via catálogo/contrato;  
- % desvios de processo;  
- Lead time RC → PO;  
- Savings vs baseline;  
- Aderência a SLA por qualificação (RFI/RFQ/RFP etc.).

**Comunicação e entregáveis**

- Documento-mãe (este plano);  
- Apresentação executiva;  
- Guias rápidos (requisitante, aprovador, comprador);  
- Fluxogramas (mapas de processo);  
- Calendário de treinamentos e workshops.

---

</details>

<details>
<summary><strong>Apêndice – Quadro de Padronização de Solicitações (Cap. 1)</strong></summary>

# Apêndice – Quadro de Padronização de Solicitações (Cap. 1)

### Quadro – Padronização de Solicitações (Cap. 1)

| O que muda                                                                 | Quem impacta                                           | Como impacta (na prática)                                                                                                                                         | Ganhos principais                                                                                                                                                                       | Ação necessária                                                                                                                                                             |
|----------------------------------------------------------------------------|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RC passa a ser **porta de entrada única** para compras                     | Todas as áreas requisitantes; Compras; Controladoria   | Nenhuma compra inicia sem RC aprovada; não se faz mais PO direta nem pedido apenas por e-mail/WhatsApp.                                                          | Visão única das demandas; rastreabilidade desde a origem; base sólida para auditoria.                                                                                                   | Comunicar nova regra; atualizar política/procedimento; ajustar perfis no SAP/Fiori para garantir uso da RC.                                                               |
| Fim dos **pedidos informais** (WhatsApp, e-mail solto, telefone)          | Requisitantes; Gestores; Compras                       | Pedidos passam obrigatoriamente pelo fluxo RC → aprovação → formulário de Compras.                                                                                | Redução de ruídos e retrabalho; menos risco de “comprei, depois regularizo”; mais controle da fila de demandas.                                                                        | Campanha de comunicação; treinamento dos requisitantes; criação de canal único (formulário/portal) para envio das demandas a Compras.                                     |
| Inclusão do campo **“Qualificação da Demanda”** (RFI, RFQ, RFP, Desvio, Single, Catálogo) | Requisitantes; Compras; Aprovadores                    | Requisitante precisa escolher a qualificação ao abrir a RC; Compras utiliza essa informação para definir o processo (tomada de preço, BID, catálogo etc.).        | Linguagem comum entre áreas; definição clara de SLA por tipo de demanda; melhor alinhamento de expectativa de prazo e profundidade da análise.                                         | Parametrizar campo no sistema; incluir explicações no treinamento; distribuir quadro-resumo de qualificações como anexo/folha de apoio.                                   |
| **Baseline (orçamento prévio) obrigatório** em toda RC                    | Requisitantes; Gestores; Controladoria; Compras        | Toda RC deve trazer valor de referência e fonte (cotação, tabela, contrato); RC sem baseline não segue no fluxo.                                                 | Maior controle de budget; base concreta para medir savings; melhor previsibilidade financeira.                                                                                          | Ajustar layout da RC; travar tecnicamente RC sem baseline; treinar requisitantes sobre como obter e registrar o orçamento prévio.                                         |
| Regras de baseline para **serviços** (sem empresa informal como referência) | Requisitantes de serviços; Compras; Jurídico           | Não é aceito usar orçamento de fornecedor visivelmente informal/sem estrutura; requisitante deve buscar fornecedores minimamente qualificados.                    | Mitigação de risco trabalhista/fiscal; baseline mais realista; redução de distorções de preço por informalidade.                                                                       | Definir critérios mínimos de qualificação; alinhar com cadastro de fornecedores; incluir essa regra na política e nos treinamentos.                                       |
| Regras de baseline para **materiais** (sem marketplace 3P)                | Requisitantes de materiais; Compras                    | Não se usa mais preço de marketplace (ML, 3P) como referência formal; só preços de grandes varejistas 1P ou fontes estruturadas.                                 | Maior robustez frente à auditoria; referências de preço mais estáveis; redução de distorções causadas por ofertas oportunistas de marketplace.                                         | Formalizar regra em política; criar exemplos práticos em treinamento; orientar requisitantes sobre como identificar 1P x 3P.                                             |
| **Inversão do workflow** – aprovadores da PO passam a aprovar a RC        | Gestores/aprovadores; Controladoria; Diretoria         | A aprovação passa a acontecer na RC (no início), e não apenas na PO (no fim). Gestores analisam necessidade + verba + baseline, não só “pagar ou não pagar”.      | Fortalecimento do ownership da verba; decisões melhores na origem; maior conforto para aprovadores e auditoria.                                                                        | Reconfigurar workflow no SAP; revisar matrizes de alçada; comunicar claramente a mudança de papel dos aprovadores.                                                        |
| Criação do **Ambiente de Compras** com formulário padronizado             | Compras; Requisitantes                                 | Demandas para Compras passam via formulário (portal/Forms/SharePoint) com RC aprovada, qualificação, resumo de escopo e anexos.                                  | Compras recebe informações completas e padronizadas; redução de retrabalho e idas e vindas por falta de dado.                                                                          | Desenhar formulário; publicar link único; ajustar instruções “como pedir para Compras” em manuais e comunicações internas.                                               |
| Criação de **formularizações específicas** (Single, Desvio, Escopos padrão) | Requisitantes; Compras; Jurídico; Compliance           | Sempre que houver single sourcing ou desvio de processo, o requisitante preenche formulário específico com justificativa e aprovações extras.                     | Exceções passam a ser visíveis e rastreáveis; maior conforto para Compliance/Auditoria; redução de “jeitinho” fora de processo.                                                        | Modelar formulários; validar com Jurídico/Compliance; configurar fluxo de aprovação; treinar times quanto ao uso obrigatório.                                             |
| Uso estruturado de **Itens de Catálogo** (RC aprovada + contrato SAP)     | Requisitantes; Compras; Controladoria; Diretoria       | Para itens em catálogo, requisitante qualifica como “Itens de Catálogo”, cria RC, aprova verba e depois emite PO (ou aciona Compras) usando o contrato SAP.       | Grande ganho de velocidade em compras recorrentes; redução de BIDs repetitivos; menos análise de 3 preços para o gestor; segurança de que a concorrência foi feita anteriormente.       | Montar catálogo via grande BID; cadastrar contratos SAP; definir política de quem pode emitir PO por catálogo; treinar usuários na navegação do catálogo e uso do contrato. |
| Clareza de **responsabilidades** (Requisitante x Gestor x Compras)        | Todas as áreas; Compras; Lideranças                    | Requisitante passa a ser responsável por qualificar demanda e baseline; gestor por aprovar a RC e assumir a verba; Compras por conduzir o processo adequado.     | Mais transparência e accountability; menos conflito sobre “quem decidiu o quê”; base clara para diálogo entre áreas e para melhoria contínua.                                         | Incluir quadro de responsabilidades em treinamento; alinhar em reuniões com gestores; reforçar mensagens em comunicados e guias rápidos.                                 |

</details>

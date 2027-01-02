<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:06281f,50:0b4f3a,100:0ea5a4&text=Dashboard%20de%20Meio%20Ambiente&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=Power%20BI%20%7C%20Noite%20Amaz%C3%B4nica%203D%20%7C%2027%20p%C3%A1ginas%20interativas&descAlignY=60&descSize=18" width="100%" alt="Dashboard de Meio Ambiente em Power BI" />

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Medidas%20%26%20KPIs-0b4f3a?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-0EA5A4?style=for-the-badge)
![Modelagem](https://img.shields.io/badge/Modelagem-Dimensional-06281f?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portf%C3%B3lio-0EA5A4?style=for-the-badge)

<br/><br/>

**Um painel analítico para enxergar o Brasil ambiental em camadas: energia, água, emissões, cobertura, território e clima — com navegação 3D e cruzamento de filtros entre páginas.

🎓 FORMAÇÃO:  - Químico Industrial pela UNIPAR, Gestor Ambiental pela Unicive, Engenheiro Ambiental e Sanitarista pela Unifateci. Especialista em Análises Químicas Ambientais pela UFCAT, Auditor Líder RAC pela ATSG.
**

<img src="images/capa.png" width="100%" alt="Capa do Dashboard de Meio Ambiente — Planeta Órbita" />

</div>

---

## 📌 Visão geral

O **Dashboard de Meio Ambiente** é um relatório interativo em **Power BI** com **27 páginas**, identidade visual própria no tema **Noite Amazônica 3D** e padrão de leitura **Brasil/UF**.

A proposta é sair do gráfico isolado e construir uma experiência de investigação: o usuário navega por botões e ícones, cruza filtros entre páginas, compara territórios e aprofunda cada tema sem perder o contexto nacional.

> Pergunta central do projeto: **como transformar dados ambientais dispersos em uma leitura territorial clara, comparável e útil para decidir?**

## De onde vêm os dados — fontes de dados

Todos os dados são públicos, tratados e agregados por UF/ano no padrão Brasil/UF. Origem de cada grupo usado no dashboard:
  - **Emissões de GEE:** SEEG (Sistema de Estimativas de Emissões de Gases de Efeito Estufa, Observatório do Clima) — emissões totais e por setor, uso da terra, agropecuária e energia.
- **Desmatamento:** INPE PRODES — incremento anual de desmatamento (km²/ano).
- **Focos de calor:** INPE Programa Queimadas / BDQueimadas — soma dos 12 meses por UF/ano.
- **Cobertura e uso da terra / floresta:** MapBiomas — cobertura florestal e uso da terra; o material particulado PM2,5/PM10 está associado à página NASA/MapBiomas, conforme já consta no dashboard.
- **Água e esgoto:** SINISA (Sistema Nacional de Informações em Saneamento Básico) — atendimento de água, coleta de esgoto e perdas.
- **Recursos hídricos/outorgas:** ANA/SNIRH, quando referido nas páginas de água e documentação.
- **Energia:** EPE/BEN, conforme já citado neste README e na metodologia do dashboard.

### NASA — observação da Terra em destaque

A página NASA e as camadas do mapa 3D usam dados de observação da Terra da NASA: **NASA POWER** (Prediction Of Worldwide Energy Resources) para temperatura, precipitação/chuva, umidade do solo na zona da raiz (GWETROOT) e radiação; **NDVI** (índice de vegetação) de sensores orbitais NASA; e **GRACE** (Gravity Recovery and Climate Experiment) para a anomalia de armazenamento total de água (TWS, cm). São médias zonais por UF (grade de ~0,5° no POWER), em séries anuais, e servem para cruzar clima, vegetação e água com focos de calor, PRODES, emissões e floresta nas correlações do dashboard. O portal de acesso aos dados NASA é o NASA Earthdata, conforme referido na metodologia.  

> **Nota de método:** dados públicos, tratados e agregados por UF/ano (Brasil/UF), sem dados confidenciais de empresa. Licenças, outorgas, condicionantes e laudos da seção operacional aguardam dados reais da empresa e não são inventados. Valores podem divergir por ano-base ou definição de cada fonte.  ### 🎬 Demonstração — mapa 3D em ação

<img src="images/dashboard-meio-ambiente-demo.gif" width="100%" alt="GIF demonstrativo do Dashboard de Meio Ambiente, com foco na representação 3D do mapa" />

*Demonstração lenta do dashboard, com foco na representação 3D do mapa do Brasil — Ambiente 3D Integrado e Cartografia Temática: o mapa fica frontal em pé, arrastar move/inclina livremente e as camadas territoriais respondem ao cruzamento de filtros.*

### KPIs da Central (2025 / Brasil)

| Indicador | Valor |
|---|---|
| Emissões | **2,06 Bi tCO2e** |
| Focos | **136,39 mil** |
| Floresta | **505,74 Mi ha** |
| Atendimento de água | **84,53%** |

---

## 🎯 Objetivo do projeto

- Consolidar indicadores ambientais em uma **visão executiva e territorial** do Brasil
- Permitir comparação **entre estados (UF)** e aprofundamento por tema
- Apoiar leitura de **energia, água, emissões, descarbonização e cobertura**
- Integrar **cartografia temática e mapeamento digital** à análise tabular
- Usar dados de referência como **NASA** e **MapBiomas** em uma narrativa visual única

---

## 📁 Estrutura do repositório

```text
dashboard-meio-ambiente-powerbi/
│
├── background/      # Referências do layout e da identidade visual
├── docs/            # Dicionário de dados e de indicadores
│   ├── dicionario_dados.md
│   └── dicionario-de-indicadores.md
├── images/          # Capturas reais, GIF demonstrativo 3D e fotos dos módulos
├── powerbi/         # Referências do relatório e do tema visual
└── README.md        # Apresentação do projeto
```

> Sem pasta `data/` pública: por governança e privacidade, dados brutos e arquivos internos do relatório não são publicados. O dicionário em `docs/` descreve fontes, períodos e regras sem expor base bruta.

---

## 🎨 Design e prototipação — Noite Amazônica 3D

O layout foi desenhado como identidade, não como enfeite:

- 🌌 **Tema escuro amazônico** com contraste pensado para leitura prolongada
- 🪐 **Capa Planeta Órbita** com globo, foto e marca do autor
- 🧩 **Ícones em tudo**, inclusive nos botões de navegação
- 🗺️ **Mapa 3D HTML interativo** dentro do próprio dashboard, sem botão externo
- 🧱 **Visual customizado de mapa do Brasil em 3D** com dezenas de camadas, botões flutuantes recolhíveis e cross-filter
- 🔄 **Interação natural:** arrastar para girar o mapa sem “deitar” a cena, mantendo as camadas nítidas
- 🇧🇷 **Padrão Brasil/UF** em títulos, filtros e comparativos

---

## 🏗️ Arquitetura da solução

### 1. Camada de dados — ETL

Fontes e períodos evidenciados:

| Fonte | Tema | Período |
|---|---|---|
| SEEG | Emissões GEE Brasil/UF por setor | 1990–2025 |
| MapBiomas | Cobertura e uso da terra | 1985–2025 |
| INPE/PRODES | Desmatamento e focos | focos 2026 parcial |
| EPE/BEN | Energia | 1970–2025 |
| SINISA | Água e esgoto | 2025 |
| SINIR/SINISA | Resíduos | — |
| NASA | Material particulado | — |
| Cartografia temática | Camadas territoriais | — |

Processo de ETL (ferramenta, etapas e transformações), Power Query, SQL e Python: **não evidenciados** na extração do modelo — não afirmados aqui.

### 2. Camada analítica — modelagem + DAX

- KPIs da Central e cruzamentos (cross-filter) entre páginas são evidenciados no relatório
- Tabelas fato e dimensão, colunas, relacionamentos, medidas DAX e fórmulas: **não evidenciados** na extração — preencher somente com o modelo (PBIP) em mãos, sem inventar

### 3. Camada visual — dashboard

- Storytelling em ordem de decisão: **visão geral → tema → território → detalhe**
- KPIs com hierarquia clara, slicers padronizados e navegação por botões e ícones
- Mapas e ambiente 3D como ferramenta analítica, não apenas ilustração
- Navegação com **botões, ícones e cruzamentos (cross-filter) em todas as páginas**

---

## 🗂️ Estrutura de dados

As fontes por tema e período estão na camada de dados acima e no dicionário em `docs/dicionario_dados.md`.

**Tabelas fato e dimensão: não documentadas.** A extração somente leitura não evidenciou tabelas, colunas nem relacionamentos do modelo interno, por isso nenhuma estrutura é afirmada aqui.

---

## ⭐ Modelagem dimensional

**Modelo interno não evidenciado** na extração: relacionamentos, grãos e direção de filtro ainda não foram documentados. Esta seção será preenchida a partir do modelo (PBIP), sem inferência.

---

## 📐 Métricas criadas (DAX)

Indicadores exibidos na Central de Indicadores (2025/Brasil): emissões de **2,06 Bi tCO2e**, **136,39 mil** focos, **505,74 Mi ha** de floresta e **84,53%** de atendimento de água.

Medidas DAX, categorias e fórmulas: **não evidenciadas** na extração — não reproduzidas aqui.

---

## 🧭 Estrutura do dashboard

As **27 páginas** do relatório: Capa, Central de Indicadores, Emissões GEE, Cobertura e Uso da Terra, Desmatamento e Focos, Energia, Água e Esgoto, Resíduos, Cartografia Temática, Documentos e Condicionantes, Descarbonização, Metodologia e Fontes, Cruzamentos por UF, Dinâmica Brasil no Tempo, Índice de Pressão Ambiental, Análises Guiadas, NASA e Material Particulado, Ambiente 3D Integrado, ETA, ETE e Análises Químicas, Regulação, Descarbonização e Selo Verde, Licenças e Prazos, Resíduos e MTR, Qualidade da Água — IQA, Visão Corporativa Ambiental, KPI Instantâneo, Índice Territorial Municipal e Empreendimentos e Potencial Poluidor.

| Área | O que o usuário encontra |
|---|---|
| 🏠 **Capa — Planeta Órbita** | Entrada visual do relatório, identidade do autor e navegação inicial |
| 🗂️ **Central de Indicadores** | Visão consolidada de KPIs e acesso aos módulos |
| 🏭 **Emissões GEE** | KPIs, ranking e leitura de fontes emissoras |
| 🌳 **Cobertura e Uso da Terra** | Cobertura territorial e detalhamento |
| 🔥 **Desmatamento e Focos** | Pressão sobre a floresta e focos de calor |
| ⚡ **Energia** | Indicadores e comparativos do tema energia |
| 💧 **Água e Esgoto** | Indicadores e totais de saneamento |
| ♻️ **Resíduos** | Geração e destinação de resíduos |
| 🗺️ **Cartografia Temática** | Mapas temáticos com camadas e interação territorial |
| 📄 **Documentos e Condicionantes** | Central de conformidade ambiental |
| 🌱 **Descarbonização** | Trajetória, KPIs e leitura de transição |
| 🔬 **Metodologia e Fontes** | Premissas, métodos e fontes |
| 🧭 **Cruzamentos por UF** | Comparação territorial entre estados |
| ⏳ **Dinâmica Brasil no Tempo** | Séries históricas 1970–2025 |
| 📍 **Índice de Pressão Ambiental** | Leitura sintética de pressão por território |
| 🧪 **Análises Guiadas** | Investigações orientadas por pergunta |
| 🛰️ **NASA e Material Particulado** | Camada de referência espacial e qualidade do ar |
| 🌐 **Ambiente 3D Integrado** | Mapa 3D interativo do Brasil com camadas selecionáveis |
| 🧫 **ETA, ETE e Análises Químicas** | Limites de referência e rotina de laudos |
| 🏅 **Regulação, Descarbonização e Selo Verde** | Marcos legais, escopos GEE e evidências |

---

## 🧩 Seção operacional — módulos novos

Sete módulos operacionais foram implantados a partir da Central de conformidade (Documentos e Condicionantes), com grelha de sub-botões de navegação. Estão em **estado aguardando dados da empresa**: KPIs exibem «—» e nenhum número, documento ou índice é inventado até ao cadastro real de licenças, outorgas, condicionantes, laudos e evidências. Onde há dados públicos já existentes no modelo, os painéis trazem visuais reais (por exemplo, declarantes SINIR por UF em Resíduos e MTR e atendimento de água/esgoto por UF no IQA).

1. **Licenças e Prazos** — tipos de licença, janela legal de renovação e semáforo de vencimentos
2. **Resíduos e MTR** — manifestos, destinação e passivo de declarantes
3. **Qualidade da Água — IQA** — índice de qualidade da água e cobertura de saneamento
4. **Visão Corporativa Ambiental** — energia, emissões e cobertura em leitura executiva
5. **KPI Instantâneo** — indicadores operacionais do dia
6. **Índice Territorial Municipal** — leitura ambiental por município
7. **Empreendimentos e Potencial Poluidor** — cadastro e potencial poluidor

<img src="images/documentos-e-condicionantes.png" width="100%" alt="Documentos e Condicionantes — Central de conformidade" />

*Documentos e Condicionantes — Central de conformidade, aguardando dados da empresa.*

<img src="images/modulo-licencas-e-prazos.png" width="100%" alt="Módulo Licenças e Prazos" />

*Módulo Licenças e Prazos.*

<img src="images/modulo-residuos-e-mtr.png" width="100%" alt="Módulo Resíduos e MTR" />

*Módulo Resíduos e MTR.*

<img src="images/modulo-qualidade-da-agua-iqa.png" width="100%" alt="Módulo Qualidade da Água — IQA" />

*Módulo Qualidade da Água — IQA.*

<img src="images/modulo-visao-corporativa.png" width="100%" alt="Módulo Visão Corporativa Ambiental" />

*Módulo Visão Corporativa Ambiental.*

---

## 🔍 Principais análises possibilitadas

✅ Comparar indicadores ambientais **entre estados** em um mesmo padrão de leitura
✅ Cruzar **tema + território + período** sem reconstruir o relatório
✅ Identificar **setores e territórios críticos** em emissões e cobertura
✅ Acompanhar a **trajetória de descarbonização** com KPIs dedicados
✅ Explorar o Brasil em **mapa 3D com camadas** e voltar ao detalhe tabular
✅ Conectar **dados de referência (NASA/MapBiomas)** à decisão local

---

## 🔗 Acesso ao Dashboard

➡️ **[Abrir o dashboard publicado no Power BI](https://app.powerbi.com/view?r=eyJrIjoiMTQ3YmFmM2ItZDViMy00NGYwLTgxNmEtMjJjM2QyNDdhNmUwIiwidCI6ImExNDk1MDI5LThjYjAtNGM3YS1hNWVjLWE3OTQ1NTRlODQzMCJ9&pageName=5574aed07b512ee37b03)** — link público, sem login.

---

## 🧰 Stack

**Stack:** Power BI · DAX · visual customizado de mapa 3D · cartografia temática · tema Noite Amazônica 3D

---

## 🛠️ Tecnologias utilizadas

- **Power BI** — relatório, navegação, bookmarks e publicação
- **Visual customizado (`.pbiviz`)** — mapa do Brasil em 3D com camadas
- **HTML interativo** — experiência de mapa 3D dentro do dashboard
- **Design de dashboards** — tema Noite Amazônica 3D, ícones e cross-filter
- **Git e GitHub** — versionamento e apresentação do portfólio

---

## 🚀 Roadmap

- [x] Publicar a captura da capa neste README
- [x] Publicar GIF demonstrativo com foco no mapa 3D e fotos dos módulos
- [ ] Documentar tabelas, relacionamentos e medidas a partir do modelo (PBIP)
- [ ] Ligar os módulos operacionais aos dados reais da empresa (staging)
- [ ] Evoluir alertas e metas por tema e por UF

---

## 👤 Autor

**Anderson Eduardo da Silva**
Engenheiro Polímata em transição para Data Science, Inteligência Artificial e Analytics
Gestor Ambiental · Engenheiro Ambiental e Sanitarista

🔗 [LinkedIn](https://www.linkedin.com/in/anderson-eduardo-da-silva-tec/) · 🐙 [GitHub](https://github.com/andersonsilva93-tec)

---

## 📄 Licença

Central de conformidade — Documentos e Condicionantes: licenças e prazos, condicionantes, outorgas, ETA/ETE e laudos, resíduos e MTR, fiscalização e TAC, regulação e Selo Verde, em estado aguardando dados da empresa (sem números inventados). Licença do autor **Anderson Eduardo da Silva**. Projeto de portfólio publicado para apresentação do trabalho do autor. Reprodução do conteúdo permitida com atribuição e autorização do autor, inclusive para uso comercial. Reprodução sem atribuição ou sem autorização do autor configura plágio e violação de direitos autorais, nos termos da Lei nº 9.610/1998.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:0ea5a4,50:0b4f3a,100:06281f&section=footer" width="100%" alt="" />

*Dados ambientais, leitura territorial e design a serviço da decisão.*

</div>

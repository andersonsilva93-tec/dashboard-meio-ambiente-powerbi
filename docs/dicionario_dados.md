# Dicionário de dados — Dashboard de Meio Ambiente

Fonte: extração somente leitura em 2026-12-31 e relatório publicado. Bases brutas não são publicadas neste repositório. O modelo interno não foi evidenciado na extração; o que falta está marcado como não documentado.

## Fontes e períodos

| Fonte | Tema | Período |
|---|---|---|
| SEEG | Emissões GEE Brasil/UF por setor | 1990–2025 |
| MapBiomas | Cobertura e uso da terra | 1985–2025 |
| INPE/PRODES | Desmatamento e focos | focos 2026 parcial |
| EPE/BEN | Energia | 1970–2025 |
| SINISA | Água e esgoto | 2025 |
| SINIR/SINISA | Resíduos | não detalhado |
| NASA | Material particulado | não detalhado |
| Cartografia temática | Camadas territoriais | não detalhado |

Padrão de leitura do relatório: **Brasil/UF**, com cruzamentos (cross-filter) entre páginas.

## KPIs da Central (2025 / Brasil)

| Indicador | Valor |
|---|---|
| Emissões | 2,06 Bi tCO2e |
| Focos | 136,39 mil |
| Floresta | 505,74 Mi ha |
| Atendimento de água | 84,53% |

## Páginas (18)

Capa, Central de Indicadores, Emissões GEE, Cobertura e Uso da Terra, Desmatamento e Focos, Energia, Água e Esgoto, Resíduos, Cartografia Temática, Documentos e Condicionantes, Descarbonização, Metodologia e Fontes, Cruzamentos por UF, Dinâmica Brasil no Tempo, Índice de Pressão Ambiental, Análises Guiadas, NASA e Material Particulado e Ambiente 3D Integrado.

## Regras de qualidade documentadas

- Focos de 2026 são parciais (não comparar como ano fechado)
- Períodos diferem por fonte — comparar temas respeitando a cobertura de cada base

## Lacunas não evidenciadas

- Tabelas fato e dimensão, colunas e relacionamentos do modelo interno
- Medidas DAX, categorias e fórmulas
- Processo de ETL, Power Query, SQL e Python
- Preencher somente com o modelo (PBIP) em mãos, sem inventar

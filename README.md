# CMA — Centro Inteligente de Monitoramento de Ativos Rodoviários

| Integrante | RM |
|---|---|
| `Ana Julia Alves Dias` | `576930` |

---

## Sumário

1. [Problema e contexto](#1-problema-e-contexto)
2. [Frente 1 - Contexto e problema](#2-frente-1--contexto-e-problema)
3. [Frente 2 - Base técnica e organização dos dados](#3-frente-2--base-técnica-e-organização-dos-dados)
4. [Frente 3 - Arquitetura e inteligência de decisão](#4-frente-3--arquitetura-e-inteligência-de-decisão)
5. [Dados e indicadores](#5-dados-e-indicadores)
6. [Regras de diagnóstico, classificação e priorização](#6-regras-de-diagnóstico-classificação-e-priorização)
7. [Painel operacional](#7-painel-operacional)
8. [Papel da análise computacional e da IA](#8-papel-da-análise-computacional-e-da-ia)
9. [Plano da Sprint 02](#9-plano-da-sprint-02)
10. [Fontes consultadas](#10-fontes-consultadas)

---

## 1. Problema e contexto

A Motiva opera rodovias e sistemas de transporte que dependem de equipamentos tecnológicos: câmeras (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e dispositivos de emergência (Callbox). Esses ativos geram alarmes, registros de funcionamento e históricos de manutenção, mas os dados ficam espalhados em sistemas e planilhas diferentes.

Isso causa dois problemas:

- **Ruído:** um equipamento com muitos alarmes pode não oferecer risco imediato.
- **Risco escondido:** um equipamento "estável" pode estar degradando e comprometer uma operação crítica.

**Pergunta central:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco?

**Minha proposta:** o **CMA**, plataforma que reúne os dados, calcula um **Índice de Saúde (IS, 0–100)**, classifica cada ativo (normal, atenção ou crítica), projeta a tendência de degradação e recomenda uma ação de manutenção combinando **condição + criticidade operacional**.

---

## 2. Frente 1 — Contexto e problema

### 2.1 Equipamentos e importância (Opção A escolhida)

| Equipamento | Função | Problemas comuns | Dados monitoráveis | Consequência da falha |
|---|---|---|---|---|
| **CFTV** (câmeras) | Monitorar o tráfego e detectar incidentes em tempo real | Perda de imagem, lente suja/desfocada, queda de link, falha de energia, travamento | Status online/offline, qualidade de vídeo, latência, temperatura, quedas de energia | Operação "cega": atraso na detecção de acidentes e no acionamento de socorro |
| **PMV** (painéis de mensagem variável) | Informar o usuário (acidentes, obras, clima, desvios) | Pixels/módulos apagados, falha de comunicação, mensagem desatualizada, superaquecimento | Módulos com defeito (%), comunicação, temperatura, última mensagem enviada | Usuário sem informação, risco de acidentes secundários e retenção |
| **SAT** (análise de tráfego) | Contar e classificar veículos, medir velocidade e fluxo | Laço/sensor descalibrado, perda de dados, falha de comunicação | Taxa de leituras válidas, lacunas nos dados, desvio de calibração | Decisões operacionais com dados errados ou ausentes |
| **SCA** (estação meteorológica) | Medir chuva, vento, neblina, temperatura | Sensor travado/descalibrado, leituras fixas ou impossíveis, falha de energia | Variação das leituras, valores fora de faixa, tempo sem atualizar | Alertas climáticos atrasados (neblina, chuva forte) |
| **Callbox** (telefone de emergência) | Permitir que o usuário peça socorro | Bateria baixa, falha de comunicação, falha de painel solar, vandalismo | Tensão da bateria, teste periódico de chamada, status de comunicação | Usuário sem canal de emergência, o impacto mais grave em segurança |

**Contribuição para a segurança e a continuidade:** os equipamentos permitem ver, informar e socorrer. Quando um deles fica indisponível, a operação perde a capacidade de detectar ocorrências, comunicar riscos e atender usuários.

### 2.2 Falhas, sinais e impactos

- **Sinais de falha:** alarmes recorrentes, queda de disponibilidade, comunicação intermitente, leituras fora de padrão, aumento de ocorrências corretivas, tempo longo sem manutenção.
- **Impactos de uma indisponibilidade:** segurança (resposta lenta a acidentes), operação (menos fluidez e informação), financeiro (custo emergencial e possíveis penalidades contratuais) e imagem (percepção do usuário).

### 2.3 Tipos de manutenção

| Aspecto | Corretiva | Preventiva | Preditiva |
|---|---|---|---|
| Quando atua | Depois da falha | Em intervalos fixos (tempo/uso) | Conforme a condição real do ativo |
| Base da decisão | Quebrou, conserta | Calendário | Dados, indicadores e tendência |
| Vantagem | Sem custo de monitorar | Reduz falhas inesperadas | Intervém na hora certa; evita falhas e manutenções desnecessárias |
| Limitação | Indisponibilidade e custo alto | Pode trocar peças ainda boas ou falhar antes do prazo | Exige dados de qualidade e monitoramento contínuo |
| Exemplo | Câmera queimou, troca | Limpar a lente a cada 6 meses | Índice de saúde da câmera caindo, programa inspeção antes de parar |

**Benefício do acompanhamento contínuo:** o CMA permite sair do modo reativo (corretiva) para o preditivo, priorizando onde o risco é maior.

### 2.4 Cenários operacionais (complemento, Opção C)

| Cenário | Exemplo | Dados | Risco | Ação |
|---|---|---|---|---|
| **Normal** | CFTV-014 | 4 alarmes/30 dias, 99,5% disponível, manutenção há 60 dias | Baixo | Monitorar |
| **Atenção** | PMV-007 | 22 alarmes, 96,5% disponível, manutenção atrasada, 1 corretiva | Médio, com tendência de piora | Inspecionar / programar manutenção |
| **Crítica** | CALLBOX-031 | 30 alarmes, 93% disponível, 2 corretivas, manutenção muito atrasada | Alto e com criticidade 5 | Priorizar atendimento |

---

## 3. Frente 2 — Base técnica e organização dos dados

### 3.1 Estruturação dos dados (Opção A escolhida)

**Cadastro do equipamento (dados estáticos):**

| Campo | Descrição | Exemplo |
|---|---|---|
| `id` | Identificador único | `PMV-007` |
| `tipo` | CFTV, PMV, SAT, SCA, CALLBOX | `PMV` |
| `rodovia` / `km` | Localização | `BR-040` / `km 112` |
| `latitude` / `longitude` | Para o mapa | `-16.74`, `-46.87` |
| `data_instalacao` | Para calcular idade | `2020-03-15` |
| `vida_util_anos` | Vida útil de referência | `10` |
| `intervalo_manutencao_dias` | Intervalo recomendado | `180` |
| `criticidade` | 1 (baixa) a 5 (muito alta) | `4` |

**Histórico (dados dinâmicos):**

| Tabela | Campos principais |
|---|---|
| `leituras_diarias` | `id`, `data`, `n_alarmes`, `disponibilidade_pct`, `estado_operacional` |
| `ocorrencias` | `id`, `data`, `tipo_ocorrencia` (alarme / falha), `descricao`, `corretiva` (bool) |
| `manutencoes` | `id`, `data`, `tipo` (corretiva / preventiva), `descricao` |
| `indice_saude` | `id`, `data`, `IS`, `classe`, `prioridade`, `acao` |

**Registro simulado (Python):**

```python
equipamentos = [
    {"id": "CFTV-014", "tipo": "CFTV", "rodovia": "BR-040", "km": 98,
     "criticidade": 3, "idade_anos": 2, "vida_util_anos": 8,
     "intervalo_manut_dias": 180, "dias_desde_manut": 60,
     "alarmes_30d": 4, "disponibilidade_pct": 99.5, "corretivas_90d": 0},
    {"id": "PMV-007", "tipo": "PMV", "rodovia": "BR-040", "km": 112,
     "criticidade": 4, "idade_anos": 6, "vida_util_anos": 10,
     "intervalo_manut_dias": 180, "dias_desde_manut": 200,
     "alarmes_30d": 22, "disponibilidade_pct": 96.5, "corretivas_90d": 1},
    {"id": "CALLBOX-031", "tipo": "CALLBOX", "rodovia": "BR-040", "km": 134,
     "criticidade": 5, "idade_anos": 8, "vida_util_anos": 10,
     "intervalo_manut_dias": 180, "dias_desde_manut": 300,
     "alarmes_30d": 30, "disponibilidade_pct": 93.0, "corretivas_90d": 2},
]
```

**Consulta e atualização:** os registros ficam em uma lista de dicionários (Sprint 02: tabelas SQLite/DataFrames). Atualizar é localizar o registro pelo `id` e alterar os campos; cada nova leitura gera uma linha no histórico.

### 3.2 Busca e ordenação

| Necessidade | Algoritmo | Observação |
|---|---|---|
| Buscar equipamento por `id` | **Busca binária** (lista ordenada por `id`) ou dicionário `id → registro` | Binária: O(log n); dicionário: O(1) em média |
| Filtrar por tipo ou rodovia | **Busca linear** com condição | Simples e suficiente para volumes médios |
| Ranking de piores equipamentos | **Ordenação** por IS crescente (`sorted` / Merge Sort) | Alimenta a lista de prioridades |

### 3.3 Como a lógica de programação é usada

- **Repetição (`for`):** percorre todos os equipamentos e calcula o IS de cada um.
- **Condicionais (`if/elif/else`):** classificam o ativo e aplicam regras de exceção (ex.: offline prolongado).
- **Funções:** `calcular_indice(equip)`, `classificar(indice, equip)`, `prioridade(indice, criticidade)`, `acao_recomendada(score)`.
- **Indicadores agregados:** % de ativos críticos, IS médio por tipo, total de alarmes.

### 3.4 Classificação em fluxograma (Opção B escolhida)

![Fluxograma de classificação](docs/img/fluxograma-classificacao.png)

**Variáveis:** `IS`, `disponibilidade_pct`, `horas_offline`. **Regras:**

1. Se offline por mais de 2 horas **ou** disponibilidade < 90% → **crítica** (regra de exceção).
2. Se `IS < 40` → **crítica**.
3. Se `40 ≤ IS < 70` → **atenção**.
4. Caso contrário (`IS ≥ 70`) → **normal**.

### 3.5 Modelagem do Índice de Saúde (Opção C escolhida)

O índice parte de 100 e desconta **penalidades** (cada uma entre 0 e 100):

```
IS = 100 − ( 0,30·Pa + 0,25·Pd + 0,20·Pm + 0,15·Pr + 0,10·Pv )
```

| Símbolo | Variável | Penalidade (0–100) |
|---|---|---|
| `Pa` | Alarmes nos últimos 30 dias | `min(100, 100 · alarmes / limite)`, com limite = 40 |
| `Pd` | Indisponibilidade | `min(100, (100 − disponibilidade%) · 10)` (disponibilidade de 90% → 100) |
| `Pm` | Atraso de manutenção | `min(100, 100 · dias_desde_manut / (2 · intervalo))` |
| `Pr` | Recorrência de corretivas (90 dias) | `min(100, 25 · corretivas)` |
| `Pv` | Idade em relação à vida útil | `min(100, 100 · idade / vida_util)` |

**Justificativa dos pesos:** alarmes (0,30) e disponibilidade (0,25) refletem a condição atual; manutenção (0,20) e recorrência (0,15) mostram o histórico de cuidado e de falhas; idade (0,10) pesa menos porque um ativo velho bem mantido pode estar saudável. **Os pesos são hipóteses iniciais minhas e serão calibrados na Sprint 02.**

**Aplicação em três equipamentos simulados:**

| Equipamento | Pa | Pd | Pm | Pr | Pv | **IS** | Classe |
|---|---|---|---|---|---|---|---|
| CFTV-014 | 10,0 | 5,0 | 16,7 | 0 | 25,0 | **89,9** | Normal |
| PMV-007 | 55,0 | 35,0 | 55,6 | 25 | 60,0 | **53,9** | Atenção |
| CALLBOX-031 | 75,0 | 70,0 | 83,3 | 50 | 80,0 | **27,8** | Crítica |

Exemplo (PMV-007): `100 − (0,30·55 + 0,25·35 + 0,20·55,6 + 0,15·25 + 0,10·60) = 100 − 46,1 = 53,9`.

---

## 4. Frente 3 — Arquitetura e inteligência de decisão

### 4.1 Arquitetura da solução (Opção C escolhida)

![Arquitetura do CMA](docs/img/arquitetura-cma.png)

| Camada | Responsabilidade |
|---|---|
| **1. Fontes de dados** | Alarmes, ocorrências, manutenções e cadastro (CSV/planilhas; dados simulados na Sprint 02) |
| **2. Ingestão** | Lê os arquivos, valida campos, trata nulos e duplicados |
| **3. Armazenamento** | Cadastro + histórico organizados (SQLite / DataFrames) |
| **4. Indicadores** | Calcula taxa de alarmes, disponibilidade e o Índice de Saúde |
| **5. Diagnóstico** | Classifica em normal, atenção ou crítica |
| **6. Tendência / IA** | Regressão linear sobre o histórico do IS e projeção |
| **7. Priorização** | Combina risco e criticidade e recomenda a ação |
| **8. Registro** | Guarda IS, classe e justificativa para rastreabilidade |
| **9. Painel** | Apresenta tudo ao gestor |

**Fluxo:** os dados entram, são validados e armazenados; os indicadores geram o IS; o diagnóstico classifica; a tendência projeta; a priorização recomenda a ação; o resultado é registrado e exibido no painel.

### 4.2 Regras de diagnóstico e priorização (Opção A escolhida)

Veja a seção [6](#6-regras-de-diagnóstico-classificação-e-priorização), com critérios e exemplos.

### 4.3 Análise de tendências com regressão linear simples (Opção B escolhida)

**Ideia:** ajustar uma reta `IS = a + b · semana` ao histórico de um equipamento. O **coeficiente angular `b`** mostra a velocidade de degradação (negativo = piorando).

**Variáveis:** `x` = semana (1…n); `y` = IS semanal; `b = Σ(x−x̄)(y−ȳ) / Σ(x−x̄)²`; `a = ȳ − b·x̄`.

**Exemplo simulado (PMV-007, 8 semanas):**

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| IS | 84 | 80 | 79 | 74 | 70 | 67 | 62 | 58 |

Resultado: **`IS ≈ 88,5 − 3,71 · semana`** (R² ≈ 0,99).

- Previsão para a semana 9: **≈ 55**.
- O IS cruza **40** (limite crítico) por volta da **semana 13**, ou seja, cerca de 5 semanas depois da última medição.

![Tendência de degradação](docs/img/tendencia-exemplo.png)

**Uso na decisão:** uma queda constante antecipa a necessidade de inspeção **antes** de o ativo se tornar crítico. **Limitação:** assume tendência linear e não captura falhas bruscas (ex.: raio, vandalismo).

### 4.4 Do dado à recomendação

O sistema combina três elementos: **condição** (IS), **risco de falha** (tendência e recorrência) e **criticidade operacional** (importância do ativo). Quanto pior a condição e mais crítico o ativo, maior a prioridade.

---

## 5. Dados e indicadores

| Indicador | Descrição | Uso |
|---|---|---|
| **Índice de Saúde (IS)** | Nota de 0 a 100 | Classificação e ranking |
| Alarmes (30 dias) | Quantidade de alarmes | Penalidade `Pa` |
| Disponibilidade (%) | Tempo operacional / tempo total | Penalidade `Pd` e regra de exceção |
| Dias desde a última manutenção | Atraso frente ao intervalo | Penalidade `Pm` |
| Corretivas (90 dias) | Recorrência de falhas | Penalidade `Pr` |
| Idade / vida útil | Desgaste esperado | Penalidade `Pv` |
| Inclinação da tendência (`b`) | Pontos de IS perdidos por semana | Previsão de degradação |
| Criticidade operacional (1–5) | Importância do ativo na segurança/operação | Priorização |

**Dados:** simulados, conforme permitido pelo desafio, com valores coerentes com cada tipo de equipamento (normal, degradação e crítico). Os campos seguem as sugestões do enunciado (identificação, tipo, localização, estado, alarmes, tempo de funcionamento, manutenção, criticidade e IS).

---

## 6. Regras de diagnóstico, classificação e priorização

### 6.1 Classificação por condição

| Classe | Regra |
|---|---|
| **Normal** | `IS ≥ 70` |
| **Atenção** | `40 ≤ IS < 70` |
| **Crítica** | `IS < 40`, **ou** offline > 2 h, **ou** disponibilidade < 90% |

### 6.2 Criticidade operacional

| Nível | Critério | Exemplo |
|---|---|---|
| 5 | Impacta diretamente o socorro ao usuário | Callbox |
| 4 | Impacta informação de segurança ao usuário | PMV |
| 3 | Impacta monitoramento do tráfego | CFTV, SAT |
| 2 | Impacta apoio à decisão | SCA |

### 6.3 Pontuação de prioridade e ação

```
Prioridade = (100 − IS) × Criticidade / 5      (escala 0–100)
```

| Prioridade | Ação recomendada |
|---|---|
| < 20 | **Monitorar** |
| 20 a 39 | **Inspecionar** |
| 40 a 59 | **Programar manutenção** |
| ≥ 60 | **Priorizar atendimento** |

**Regra adicional:** se a tendência indicar cruzamento do IS < 40 em até 4 semanas, a ação sobe um nível (ex.: de monitorar para inspecionar).

### 6.4 Exemplos

| Equipamento | IS | Classe | Criticidade | Prioridade | Ação |
|---|---|---|---|---|---|
| CFTV-014 | 89,9 | Normal | 3 | 6,0 | Monitorar |
| PMV-007 | 53,9 | Atenção | 4 | 36,9 | Inspecionar (sobe para **programar manutenção** pela tendência: cruza 40 em ~5 semanas) |
| CALLBOX-031 | 27,8 | Crítica | 5 | 72,2 | Priorizar atendimento |

---

## 7. Painel operacional

| Visualização | Conteúdo | Para quem decide |
|---|---|---|
| **KPIs no topo** | Total de ativos, % normal/atenção/crítica, IS médio | Visão geral |
| **Ranking de saúde** | Gráfico de barras ordenado por IS | Comparar equipamentos |
| **Tendência** | Linha do IS ao longo do tempo com reta de regressão e limites 70/40 | Identificar degradação |
| **Mapa** | Ativos por rodovia/km, coloridos por classe | Ver onde atuar |
| **Lista de prioridades** | Tabela com IS, classe, prioridade, ação e justificativa | Programar equipes |
| **Filtros** | Tipo, rodovia, classe, período | Análise detalhada |
| **Detalhe do ativo** | Cadastro, histórico de alarmes/manutenções e cálculo do IS | Rastreabilidade |

---

## 8. Papel da análise computacional e da IA

- **Análise computacional:** automatiza o cálculo dos indicadores, a classificação e o ranking, o que seria inviável de fazer manualmente em muitos ativos.
- **Regressão linear (IA/ML de base):** estima a velocidade de degradação e projeta quando o IS cruzará os limites. É simples e **explicável**.
- **Evolução possível (fora do escopo atual):** detecção de anomalias (ex.: desvio-padrão ou Isolation Forest) e modelos de classificação de falhas, caso haja dados reais suficientes.
- **Princípio:** a IA **apoia** a decisão; a recomendação final é explicada pelas regras e pelos números, e o gestor decide. Toda saída fica registrada para auditoria.
- **Uso de IA no trabalho:** ferramentas de IA foram usadas para apoiar a pesquisa e a organização, mas todas as pesquisas foram revisadas e definidas por mim. Além de auxiliar na criação dos diagramas`

---

## 9. Plano da Sprint 02

| Ordem | Entrega | Tecnologia |
|---|---|---|
| 1 | Gerar dados simulados (cadastro + histórico de ~30 equipamentos, cenários normal/degradação/crítico) | Python, pandas, NumPy |
| 2 | Funções de cálculo do IS, classificação e priorização | Python |
| 3 | Persistência e consultas (busca e ordenação) | SQLite ou CSV + pandas |
| 4 | Regressão linear e projeção de tendência | NumPy / scikit-learn |
| 5 | Painel (KPIs, ranking, tendência, mapa, prioridades) | Streamlit, Plotly, Folium |
| 6 | Testes com cenários, calibração de pesos e limiares | pytest |
| 7 | Documentação, vídeo/demonstração e ajustes finais | GitHub |

**Justificativa:** Python e Streamlit permitem prototipar rápido, com a mesma linguagem das disciplinas; SQLite dispensa servidor; Plotly e Folium cobrem gráficos e mapa.

---

## 10. Fontes consultadas

1. Motiva / FIAP. *Apresentação oficial do Challenge 2026.2 — Motiva.* Material do desafio.
2. ABNT. **NBR 5462** — *Confiabilidade e mantenabilidade* (terminologia de manutenção e falhas).
3. ISO. **ISO 55000** — *Gestão de ativos (visão geral, princípios e terminologia).* https://www.iso.org/standard/55088.html
4. IBM. *IBM Maximo — gestão de ativos e manutenção.* https://www.ibm.com/products/maximo
5. Fiix (Rockwell Automation). *Software de gestão de manutenção (CMMS).* https://fiixsoftware.com
6. UpKeep. *CMMS / gestão de manutenção.* https://www.upkeep.com
7. Python Software Foundation. *Documentação oficial do Python.* https://docs.python.org/3/
8. scikit-learn. *Linear Regression.* https://scikit-learn.org/stable/modules/linear_model.html
9. Streamlit. *Documentação.* https://docs.streamlit.io

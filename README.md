# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

Challenge FIAP e Motiva 2026.2, Ciência da Computação (1CCON), Sprint 01.

Este documento reúne a pesquisa, a definição de dados e indicadores, o algoritmo de classificação e a arquitetura conceitual do Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA). O objetivo desta etapa é fundamentar o problema e o desenho da solução antes da implementação do protótipo na Sprint 02.

## Equipe (Grupo 17)

| Integrante | RM | E-mail |
| :--- | :--- | :--- |
| Felipe de Barros Franco | `[PREENCHER RM]` | felipedebarrosfranco@gmail.com |
| Guilherme Santos | `RM575786` | guilhermesantos3828@gmail.com |

Repositório GitHub: `https://github.com/Guilherme-AVVO/FIAP-Challenge_Motiva`

Opções de aprofundamento escolhidas (uma por frente):
- Frente 1: Opção A (análise de equipamentos rodoviários).
- Frente 2: Opção B (algoritmo e fluxograma de classificação).
- Frente 3: Opção C (arquitetura da solução).

## Sumário

1. [Contexto do desafio e problema central](#1-contexto-do-desafio-e-problema-central)
2. [Frente 1: contexto e problema](#2-frente-1-contexto-e-problema)
3. [Frente 2: base técnica e organização dos dados](#3-frente-2-base-técnica-e-organização-dos-dados)
4. [Frente 3: arquitetura e inteligência de decisão](#4-frente-3-arquitetura-e-inteligência-de-decisão)
5. [Papel da análise computacional e da inteligência artificial](#5-papel-da-análise-computacional-e-da-inteligência-artificial)
6. [Plano de desenvolvimento para a Sprint 02](#6-plano-de-desenvolvimento-para-a-sprint-02)
7. [Referências](#7-referências)

## 1. Contexto do desafio e problema central

A Motiva é a maior empresa de infraestrutura de mobilidade do Brasil, com atuação em rodovias, trens, metrôs e aeroportos. Segundo o material oficial de kickoff da companhia (2026), ela está presente em 13 estados, com 37 ativos e mais de 16 mil colaboradores. No segmento rodoviário, administra mais de 5 mil km de rodovias distribuídos em 13 concessionárias (como Motiva AutoBAn, RioSP, SPVias, Sorocabana, Motiva Pantanal, ViaSul, PRVias e Motiva Minas_SP), ligando 263 cidades em 7 estados. Por essas rodovias passam cerca de 2 milhões de veículos pedagiados por dia, o que corresponde a 1/3 da frota nacional de veículos leves e 50% da frota comercial, em um modal de cargas que impacta 30% do PIB brasileiro.

Para manter a segurança dos motoristas, a fluidez do trânsito e a arrecadação em funcionamento, a operação depende de equipamentos eletroeletrônicos distribuídos em praças de pedágio, pórticos, bases operacionais e margens de rodovia. Ligado aos programas internos de inovação PRIME e MIND da Engenharia de Manutenção, o desafio busca responder à pergunta central:

> "Como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos?"

### O problema observado na operação

A leitura da apresentação oficial de kickoff e das conversas técnicas com a Engenharia de Manutenção da Motiva apontou três gargalos práticos que guiam esta proposta:

1. Dados espalhados em sistemas que não conversam. A operação já monitora equipamentos em campo usando Zabbix ligado a painéis em Grafana, mas esses dados de telemetria e alarmes não se integram ao SAP, onde ficam o cadastro dos equipamentos, as ordens de serviço (OS), o histórico de trocas e os prazos preventivos. Além disso, parte do controle ainda passa por relatórios e planilhas. O CMA precisa juntar essas fontes em um funil único.
2. Alarme isolado sem contexto de risco. Um equipamento pode gerar vários alarmes leves recorrentes sem representar perigo imediato, enquanto outro aparentemente estável pode apresentar sinais graduais de degradação capazes de derrubar uma operação crítica.
3. Desgaste real diferente da especificação de fábrica. A equipe da Motiva relatou no kickoff o caso dos sensores de classificação veicular em praças de pedágio (perfil de borracha com duas lâminas metálicas ligadas a um PLC). Embora especificados em laboratório para cerca de 1 milhão de toques, em campo eles sofrem com sol, chuva, pavimento irregular e frenagens bruscas, falhando muito antes desse limite e em ritmos distintos entre pistas.

## 2. Frente 1: contexto e problema

### 2.1 Equipamentos tecnológicos nas operações rodoviárias

Os ativos eletroeletrônicos descritos pela Motiva se dividem em três grupos principais.

Nos sistemas ITS (Intelligent Transportation Systems), voltados a monitoramento e informação ao usuário, estão cinco equipamentos principais: câmeras de monitoramento (CFTV) do tipo PTZ usadas pelo Centro de Controle Operacional (CCO) para visualizar incidentes e acionar socorro; painéis de mensagens variáveis (PMV), que exibem avisos em LED sobre trânsito, obras e neblina; totens de emergência (Callbox), que permitem comunicação direta e geolocalizada com o CCO sem depender de sinal celular; sistemas analisadores de tráfego (SAT), formados por radares e sensores que coletam volume, velocidade e classificação veicular; e estações meteorológicas automatizadas (SCA), que alertam o CCO sobre mudanças bruscas de clima.

Nos sistemas de arrecadação existem dois modelos: o pedágio tradicional em praças, que mistura cabines manuais e pistas automáticas (AVI via TAG a até 40 km/h) apoiadas por PLCs, cancelas e sensores de classificação no asfalto; e os pórticos Free Flow (sem parada), equipados com antenas UHF RFID e câmeras ANPR/OCR capazes de identificar TAGs e placas a até 120 km/h, eliminando filas e reduzindo emissões de CO2.

Por fim, nos sistemas de pesagem, a concessionária utiliza a Pesagem em Movimento em Alta Velocidade (HS WIM), que emprega sensores de quartzo embutidos no asfalto para pesar caminhões em velocidade de cruzeiro e direcionar ao posto fiscal apenas veículos com indício de sobrepeso.

### 2.2 Falhas, sinais de monitoramento e impactos

Por operarem ao ar livre sob variações climáticas, oscilações elétricas e vibração constante do tráfego, esses equipamentos sofrem falhas de comunicação, energia, hardware, desgaste mecânico e descalibração. Os principais sinais que permitem detectar problemas antes da parada são quedas intermitentes de rede, perda de pacotes, aumento de latência, aquecimento anormal de fontes e gabinetes, oscilação de baterias solares, falhas de pulso em PLCs, deriva de leitura em sensores e reincidência de ordens corretivas no SAP.

Quando um equipamento fica indisponível, o efeito vai da segurança viária ao cumprimento contratual. No caso do CFTV, a equipe da Motiva explicou que o grande número de câmeras gera um volume muito alto de tráfego de vídeo; por isso, as imagens são sobrescritas em janelas curtas (em torno de 15 a 30 dias), sendo arquivadas por períodos longos (como 2 anos) apenas quando ocorre um acidente ou pedido formal. Se uma câmera degrada ou sai do ar sem detecção rápida, o CCO perde visibilidade para acionar socorro e a concessionária pode ficar sem registro de evidências de uma ocorrência.

### 2.3 Manutenção corretiva, preventiva e preditiva

| Tipo | Quando atua | Como funciona | Benefícios | Limitações |
| :--- | :--- | :--- | :--- | :--- |
| Corretiva | Depois da falha | Equipe atua para reparar um equipamento já parado ou degradado | Menor investimento inicial em coleta de dados | Custo emergencial elevado, paradas inesperadas, risco viário e penalidades contratuais |
| Preventiva | Em intervalos fixos | Trocas e revisões seguem o calendário ou os ciclos do fabricante | Reduz falhas súbitas e facilita o agendamento | Substitui peças ainda saudáveis e falha quando o desgaste em campo acelera antes do prazo |
| Preditiva | Conforme a condição real | Monitora continuamente telemetria, alarmes e tendência para agir antes da falha | Reduz paradas não planejadas, estende a vida útil e prioriza ativos críticos | Exige integração entre sistemas, tratamento de dados e regras confiáveis |

Acompanhar continuamente a condição dos ativos também abre caminho para a manutenção proativa e a engenharia de confiabilidade. O material de referência apresentado no kickoff da Motiva cita estudos da US DOE, Deloitte e McKinsey que apontam, em programas maduros de manutenção preditiva, economia de 8% a 12% em relação à preventiva, ganho de 10% a 20% em disponibilidade e redução de 30% a 50% nas paradas não planejadas.

### 2.4 Aprofundamento, Opção A: análise de equipamentos rodoviários

Para aprofundar o entendimento operacional, analisamos cinco equipamentos da malha da Motiva: quatro sistemas ITS previstos no desafio e o sensor de classificação veicular em pedágio, destacado pela engenharia da empresa na reunião de kickoff.

| Equipamento | Função na rodovia | Principais falhas | Dados monitoráveis | Consequências de uma falha |
| :--- | :--- | :--- | :--- | :--- |
| CFTV (Câmera PTZ) | Monitoramento visual da via pelo CCO para detectar acidentes, despachar resgate e gravar ocorrências | Travamento do motor PTZ, perda de pacotes de rede, superaquecimento interno, condensação na lente e queda de fonte PoE ou fibra | Uptime (%), perda de pacotes (%), latência (ms), taxa de quadros (FPS), temperatura interna (°C), status PTZ e reincidência de OS | Pontos cegos no monitoramento do CCO, demora no atendimento a vítimas, perda de gravações para auditoria e impacto em metas regulatórias |
| PMV (Painel de Mensagens Variáveis) | Exibir alertas dinâmicos em LED sobre acidentes, obras, neblina e trânsito | Queima de módulos de LED, falha de fonte chaveada, superaquecimento do gabinete e perda de comunicação (mensagem congelada ou apagada) | Status de link com o CCO, temperatura do gabinete (°C), tensão das fontes, percentual de módulos ativos e alarmes da controladora | Motoristas deixam de receber avisos sobre riscos adiante, aumentando a chance de colisões, além de queda no SLA de informação ao usuário |
| SAT (Analisador de Tráfego) | Coletar volume, velocidade média e classificação dos veículos que passam pelo trecho | Rompimento de laço indutivo no asfalto, descalibração de radar, travamento da unidade de coleta e queda de transmissão | Uptime (%), coerência da contagem horária (leitura zerada ou congelada), taxa de erro de classificação e integridade elétrica do laço | Perda de dados sobre formação de filas e lacunas em relatórios estatísticos exigidos pelas agências reguladoras |
| Callbox (Totem de Emergência) | Oferecer comunicação de voz direta e geolocalizada com o CCO sem depender de sinal celular | Desgaste da bateria ou do painel solar, oxidação de microfone/alto-falante, falha de enlace rádio/fibra e vandalismo | Tensão da bateria (V), corrente de carga solar, testes automáticos de linha (heartbeat e áudio) e sensor de abertura de gabinete | Motorista em pane ou acidente em trecho sem cobertura celular fica sem canal de socorro imediato |
| Sensor de Classificação de Pedágio (PLC) | Contar eixos e classificar veículos (passeio ou comercial) enviando pulsos ao PLC da pista | Fadiga das lâminas metálicas por impacto e frenagem, infiltração de água na borracha, falha intermitente de pulso e dano por pavimento ruim | Contagem acumulada de toques, divergência entre sensor principal e redundante, taxa de pulsos perdidos no PLC e histórico de trocas no SAP | Erro de tarifação (evasão ou cobrança indevida), interdição de pista em horário de pico e formação de filas na praça |

## 3. Frente 2: base técnica e organização dos dados

### 3.1 Cadastro, histórico e indicadores de condição

Para reunir informações técnicas e histórico em um único lugar, cada equipamento monitorado pelo CMA precisa de um cadastro padronizado com quatro grupos de atributos:

- Identificação e localização: `id_ativo` (chave única no CMA), `id_sap` (chave para cruzar com o ERP), `tipo`, `concessionaria`, `rodovia`, `km`, `sentido` e coordenadas (`lat`, `lon`).
- Criticidade e ciclo de vida: `criticidade` operacional em escala de 1 a 5 (considerando segurança viária, arrecadação e redundância), vida útil nominal (`V_nom`) e uso acumulado (`V_uso`, em horas ou toques).
- Condição operacional e ocorrências: disponibilidade nos últimos 30 dias (`U`, em %), alarmes dos últimos 7 dias separados por severidade (`n_leve`, `n_medio`, `n_grave`), desvio percentual de telemetria física em relação à faixa nominal (`D`, em %), quantidade de OS corretivas em 180 dias (`n_corr`) e indicador de preventiva atrasada (`I_atraso`, 0 ou 1).
- Rastreabilidade: origem do dado (`source_id`), data e hora em UTC e indicador de qualidade da leitura.

A partir desses registros, o CMA acompanha quatro indicadores derivados. Os pesos e limiares abaixo são premissas iniciais definidas pelo Grupo 17 para a Sprint 01 e poderão ser calibrados com dados reais da Motiva:

1. Índice de Saúde (`IS`, de 0 a 100): combinação ponderada de cinco subíndices normalizados entre 0 e 100:

$$IS = 0{,}30 \cdot S_{\text{disp}} + 0{,}25 \cdot S_{\text{alarm}} + 0{,}20 \cdot S_{\text{telem}} + 0{,}15 \cdot S_{\text{manut}} + 0{,}10 \cdot S_{\text{vida}}$$

   - `S_disp = clip((U - 80) / 20 * 100, 0, 100)` tem peso 30% porque mede diretamente se o ativo entrega sua função na via; abaixo de 80% de uptime em rodovia, o subíndice zera.
   - `S_alarm = max(0, 100 - 4 * (1*n_leve + 3*n_medio + 7*n_grave))` tem peso 25% e pondera severidade na proporção 1:3:7 para diferenciar ruído leve de falhas graves.
   - `S_telem = max(0, 100 - D)` tem peso 20% para capturar degradação física (temperatura, perda de pacotes ou erro de pulso) antes da parada.
   - `S_manut = max(0, 100 - 20*n_corr - 15*I_atraso)` tem peso 15% e traz para o cálculo a memória de corretivas reincidentes e atrasos preventivos do SAP.
   - `S_vida = max(0, 100 * (1 - V_uso / V_nom))` tem peso 10%, o menor da fórmula, para que a idade nominal oriente o diagnóstico sem se sobrepor à condição medida em campo.

2. Condição operacional: classificação em `Normal`, `Atenção` ou `Crítica`, definida pelo algoritmo da seção 3.4.
3. Tendência de degradação ($\beta_1$): variação média diária do `IS` em pontos por dia nos últimos 15 dias, obtida por regressão linear simples.
4. Score de Prioridade (`SP`, de 0 a 100): combina risco de falha e criticidade para ordenar a fila de manutenção (seção 4.3).

### 3.2 Estruturas de dados, busca e ordenação

Em uma malha com milhares de ativos espalhados por mais de 5 mil km de rodovias, cada consulta no CMA pede uma estrutura e um algoritmo adequados:

| Operação no CMA | Estrutura de dados | Algoritmo | Complexidade | Motivo da escolha |
| :--- | :--- | :--- | :---: | :--- |
| Consultar um ativo pelo código (`id_ativo`) | Tabela hash / dicionário (`dict`) | Acesso direto por chave | $O(1)$ médio | Abre instantaneamente o estado de um equipamento ao clicar no mapa ou ao receber evento do Zabbix |
| Cruzar telemetria (Zabbix) com histórico de OS (SAP) | Dicionário auxiliar indexado por `id_sap` | Hash join | $O(n + m)$ | Evita comparações aninhadas $O(n \cdot m)$ ao consolidar grandes lotes |
| Buscar ativos por trecho (ex.: SP-348, km 60 ao km 80) | Lista ordenada por `km` (ou índice B-Tree) | Busca binária | $O(\log n + k)$ | Encontra o início do trecho em tempo logarítmico e percorre apenas os $k$ ativos daquela faixa |
| Gerar a fila priorizada de atendimento | Lista de diagnósticos ou max-heap | Timsort / Merge Sort ou extração em heap | $O(n \log n)$ / $O(\log n)$ | Ordena do maior para o menor `SP`, usando criticidade e menor `IS` como desempate |
| Guardar os últimos 15 dias do `IS` por ativo | Fila de tamanho fixo (`deque`) | Janela deslizante | $O(1)$ inserção / $O(W)$ cálculo | Mantém só a janela usada na regressão sem varrer todo o histórico anual |

### 3.3 Algoritmos, condicionais, repetições e funções

O processamento do CMA divide a lógica em funções pequenas e independentes (`validar_dados`, `calcular_subindices`, `calcular_is`, `classificar_condicao`, `calcular_prioridade`), o que facilita testes unitários na Sprint 02. Laços de repetição (`for`) percorrem o lote de ativos da janela atual e as séries de 15 dias para somar alarmes e ajustar a tendência. Estruturas condicionais (`if / elif / else`) verificam integridade dos campos, aplicam os limiares das faixas de saúde, disparam regras de guarda quando há falha severa e escolhem a ação de manutenção recomendada.

### 3.4 Aprofundamento, Opção B: algoritmo e fluxograma de classificação

O fluxograma abaixo mostra o fluxo de processamento de um equipamento, da leitura dos dados até a classificação final em Normal, Atenção ou Crítica. Seguindo o padrão visual da FIAP, as saídas `.v.` e `.f.` indicam verdadeiro e falso em cada decisão.

![Fluxograma de classificação da condição operacional dos ativos](docs/images/fluxograma_classificacao.png)

#### Variáveis e regras de decisão

As entradas do algoritmo são `U`, `n_leve`, `n_medio`, `n_grave`, `D`, `n_corr`, `I_atraso` e `V_uso / V_nom`. Primeiro, o processo verifica se o registro está íntegro. Havendo nulos, duplicatas ou valores fisicamente impossíveis (outliers), o algoritmo aplica limpeza controlada e registra a qualidade degradada do dado. Em seguida calcula os cinco subíndices e o `IS` (0 a 100), avaliando três regras em ordem de severidade:

1. Condição Crítica (com regra de guarda / override): se `IS < 50`, ou `U < 85%`, ou `n_grave >= 2`, o ativo recebe classificação **Crítica**. As duas últimas condições evitam que uma média ponderada esconda um problema severo em um equipamento novo com preventiva em dia.
2. Condição Atenção: não sendo crítica, se `IS < 75` ou `n_grave == 1`, o ativo recebe classificação **Atenção**, indicando degradação em andamento.
3. Condição Normal: nos demais casos (`IS >= 75` e `n_grave == 0`), o ativo permanece em **Normal**.

Ao fim do fluxo, o diagnóstico é gravado no histórico de auditoria e segue para a etapa de priorização.

#### Resultados esperados (exemplos simulados na SP-348)

Os três cenários abaixo são dados fictícios criados para testar a coerência das regras em um trecho simulado da Rodovia dos Bandeirantes (SP-348, Motiva AutoBAn):

| Ativo simulado | Entradas principais | IS calculado | Regra acionada | Classificação esperada |
| :--- | :--- | :---: | :--- | :--- |
| `CALL-BAN-066N` (Callbox km 66) | Uptime 99,0%, 5 alarmes leves (0 médios/graves), desvio 7%, 0 OS corretivas, 28% vida útil | 89,30 | `IS >= 75` e `n_grave == 0` | **Normal** (ruído de alarmes leves não dispara alerta) |
| `CFTV-BAN-071N` (Câmera PTZ km 71) | Uptime 91,2%, 2 leves, 2 médios e 1 grave, desvio 40%, 2 OS corretivas, 66% vida útil | 51,20 | `50 <= IS < 75` e `n_grave == 1` | **Atenção** (degradação ativa encaminhada à priorização) |
| `PED-BAN-077P04` (Sensor Pedágio Itupeva P04) | Uptime 88,0%, 2 leves, 3 médios e 2 graves, desvio 58%, 2 OS corretivas, preventiva atrasada | 30,35 | `IS < 50` e `n_grave >= 2` (override) | **Crítica** (alerta imediato ao CCO e PCM) |

## 4. Frente 3: arquitetura e inteligência de decisão

### 4.1 Camadas do CMA e alinhamento à ISO 55001:2024

A proposta do CMA segue as cinco camadas apresentadas no kickoff da Motiva e os requisitos da norma ISO 55001:2024 (Gestão de Ativos), cobrindo os 11 objetivos específicos do desafio:

- Camada 01, Aquisição (ISO 7.6): recebe telemetria, alarmes e OS de sensores, sistemas supervisórios, ERP ou bases simuladas.
- Camada 02, Tratamento (ISO 7.6): valida, limpa, remove duplicatas e outliers, normaliza escalas e consolida o histórico do ativo.
- Camada 03, Modelagem (ISO 7.7): detecta anomalias, calcula subíndices e analisa a tendência de degradação ao longo do tempo.
- Camada 04, Diagnóstico (ISO 6.1): gera o Índice de Saúde (0 a 100), estima o risco de falha e aponta a anomalia provável.
- Camada 05, Decisão (ISO 4.5 e 10.3): combina risco e criticidade operacional, prioriza intervenções, recomenda a ação, atualiza o painel e grava histórico rastreável.

### 4.2 Aprofundamento, Opção C: arquitetura da solução e fluxo de informações

O diagrama abaixo detalha os componentes do CMA, como os silos atuais (Zabbix, SCADA/PLCs e SAP PM) entram em um funil único, o papel de cada camada e o retorno das ordens executadas em campo:

![Arquitetura de referência do CMA em cinco camadas](docs/images/arquitetura_cma.png)

O fluxo de dados percorre cinco etapas sequenciais:

1. Ingestão e identificação (Camada 01): conectores separados coletam alarmes e métricas de rede do Zabbix, pulsos de pedágio/pesagem do SCADA/PLC e cadastro/OS do SAP PM. Na Sprint 02, um conector de arquivos simulados (JSON/CSV) usará o mesmo formato de entrada, permitindo trocar a fonte por APIs reais sem reescrever o restante do sistema. Cada evento recebe origem e data/hora em UTC.
2. Padronização e conciliação (Camada 02): os lotes passam por checagem de campos obrigatórios, remoção de duplicatas, filtro de outliers e cruzamento entre `id_ativo` e `id_sap`, gerando um registro unificado com nota de qualidade do dado.
3. Modelagem de degradação (Camada 03): sobre o registro limpo e a janela dos últimos 15 dias, o sistema calcula os cinco subíndices e ajusta uma regressão linear simples sobre o `IS`, obtendo a velocidade de queda diária ($\beta_1$) e o ajuste ($R^2$). Essa camada fica isolada para receber modelos de Machine Learning e gêmeos digitais simplificados em versões futuras.
4. Diagnóstico (Camada 04): executa o algoritmo de classificação (seção 3.4), consolidando `IS`, condição operacional, risco de falha estimado ($R_f$) e causa provável da anomalia.
5. Decisão, visualização e retroalimentação (Camada 05): calcula o Score de Prioridade (`SP`), ordena a fila de manutenção, define a ação recomendada e publica os dados no Painel Operacional e na tabela de auditoria. Quando o técnico encerra a OS no SAP após o atendimento em campo, o novo histórico volta pela Camada 01 e atualiza a saúde do ativo.

### 4.3 Regras de diagnóstico, classificação e priorização de manutenção

Para que equipamentos de baixa criticidade não tomem a frente de ativos críticos, a Camada 05 calcula o risco de falha estimado ($R_f$) e o Score de Prioridade ($SP$):

$$R_f = \operatorname{clip}\!\left(\frac{100 - IS}{100} + \Delta_{\text{tend}},\; 0,\; 1\right), \quad \Delta_{\text{tend}} = \min\!\big(0{,}20,\; \max(0,\; -0{,}05 \cdot \beta_1)\big)$$

$$SP = R_f \times \left(\frac{C}{5}\right) \times 100$$

Quando a tendência de queda é negativa ($\beta_1 < 0$), o termo $\Delta_{\text{tend}}$ soma até 0,20 ao risco, antecipando a intervenção antes de o `IS` cair para o piso. O `SP` e a condição definem quatro ações operacionais:

| Critério | Ação recomendada | Prazo alvo | Conduta do CCO e PCM |
| :--- | :--- | :---: | :--- |
| `SP < 25` (e não crítica) | Monitorar | Contínuo | Manter acompanhamento automático sem mobilizar equipe |
| `25 <= SP < 50` | Inspecionar | Até 7 dias | Verificação remota ou checagem na próxima ronda do trecho |
| `50 <= SP < 75` | Programar | Até 72 horas | Abrir OS preditiva planejada no SAP em horário de menor tráfego |
| `SP >= 75` (ou Crítica com `C >= 4`) | Priorizar | Até 24 horas | Alerta imediato ao CCO/PCM e abertura de OS prioritária no SAP |

Nos cenários simulados da SP-348, a câmera `CFTV-BAN-071N` (`IS = 51,20`, queda de `-1,49 pts/dia`, criticidade 5) atinge `SP = 56,25` e recebe **Programar (72h)** antes de cruzar o limiar crítico em menos de 2 dias. Já a estação meteorológica `SCA-BAN-083S` (`IS = 73,00`, queda de `-0,40 pts/dia`, criticidade 3) fica com `SP = 17,41` e segue em **Monitorar**, preservando a equipe de campo para o sensor de pedágio `PED-BAN-077P04` (`IS = 30,35`, `SP = 80,92`, **Priorizar**).

### 4.4 Proposta do painel operacional e gerencial

Conforme pedido na apresentação oficial do desafio, o painel do CMA junta três visões principais na mesma tela, apoiadas por indicadores-resumo no topo e pela tabela de fila priorizada na base:

1. Gráfico de tendência com alertas: acompanha o histórico do `IS` por ativo, marca os dias com alarmes graves e traça a reta de projeção até o limiar crítico (`IS = 50`).
2. Índice de Saúde comparativo: barras horizontais ordenadas do pior ao melhor `IS` (0 a 100), permitindo filtrar por concessionária, rodovia e tipo de equipamento.
3. Mapa georreferenciado: posiciona cada ativo na rodovia por quilometragem e coordenadas, destacando pontos críticos para ajudar o PCM a agrupar atendimentos próximos em uma mesma rota.
4. Fila priorizada de decisão: lista os ativos ordenados por `SP` com a recomendação de ação para orientar a abertura de OS no SAP PM.

![Proposta visual do painel operacional do CMA](docs/images/mockup_painel_cma.png)

## 5. Papel da análise computacional e da inteligência artificial

Em infraestrutura rodoviária crítica, os engenheiros precisam auditar o motivo de cada recomendação (cláusula 7.7 da ISO 55001:2024). Por isso, a inteligência do CMA foi planejada em três etapas:

Na primeira etapa (Sprints 01 e 02), o sistema usa regras determinísticas explicáveis para calcular o `IS` e **regressão linear simples** sobre a janela de 15 dias para estimar a taxa de degradação ($\beta_1$) e quantos dias faltam para cruzar o limiar crítico. Como a regressão linear assume queda constante e não prevê falhas súbitas (como raios ou colisões), ela trabalha sempre junto das regras de override e só exibe projeções quando o ajuste é consistente ($R^2 \ge 0{,}70$).

Na segunda etapa (evolução pós-MVP), com histórico consolidado de Zabbix e SAP, podem entrar modelos não supervisionados (como Isolation Forest) para detectar anomalias combinadas em várias variáveis ao mesmo tempo e modelos supervisionados para estimar vida útil remanescente (RUL) considerando clima e volume de tráfego.

Na terceira etapa, conectada ao tema de inovação apresentado pela Motiva no kickoff, a base estruturada do CMA (cadastro digital, telemetria contínua e histórico de degradação) serve de fundação para **gêmeos digitais simplificados** de sistemas críticos, como praças de pedágio. Com essa réplica comportamental, a engenharia consegue simular cenários de estresse (por exemplo, aumento de fluxo para 10 mil veículos por dia sob chuva) sem interferir na operação real.

## 6. Plano de desenvolvimento para a Sprint 02

Na Sprint 02, vamos implementar o protótipo funcional do CMA com foco em clareza, testes automatizados e facilidade de demonstração.

### Tecnologias escolhidas

| Camada | Tecnologia | Motivo da escolha |
| :--- | :--- | :--- |
| Linguagem e motor analítico | Python 3.12+ | Linguagem trabalhada no curso e adequada para modularizar a lógica de diagnóstico |
| Dados e cálculos | Pandas e NumPy | Agilizam limpeza de séries temporais e mantêm transparentes os cálculos de `IS`, regressão e `SP` |
| Persistência | SQLite | Relacional, leve e sem configuração externa; armazena cadastro, telemetria, OS e log de auditoria |
| Painel interativo | Streamlit, Plotly e Folium | Permitem entregar em Python as três visões do painel (tendência, barras comparativas e mapa real) |
| Testes | Pytest | Garante testes automáticos para o `IS`, regras de override, ordenação da fila e regressão linear |

### Sequência de implementação

1. Base de dados e simulador: criar o banco SQLite (`ativos`, `telemetria`, `ordens_sap`, `auditoria`) e um script que gera cenários coerentes para ativos ITS e pedágio na SP-348 (normal, degradação gradual, ruído de alarmes e falha iminente).
2. Tratamento e classificação: codificar em Python a higienização, os cinco subíndices, o cálculo do `IS` e o fluxograma da Frente 2 (Opção B), cobertos por testes em `pytest`.
3. Tendência e priorização: implementar a regressão linear simples (15 dias), o cálculo de `Rf` e `SP`, a ordenação da fila de atendimento e o registro auditável no banco.
4. Painel operacional: montar a interface em Streamlit com filtros, KPIs, gráfico de tendência com alertas (Plotly), saúde comparativa (Plotly), mapa georreferenciado (Folium) e exportação de sugestão de OS.
5. Revisão e documentação final: atualizar o `README.md` com instruções de execução local, capturas reais do protótipo e roteiro de apresentação do Grupo 17.

## 7. Referências

1. MOTIVA; FIAP. *Inovação Aberta FIAP, Challenge 2026.2 Ciência da Computação: Engenharia de Manutenção (Equipamentos e Sistemas), Apresentação Oficial de Kickoff*. São Paulo: Motiva Rodovias e FIAP, 2026.
2. ISO (International Organization for Standardization). *ISO 55001:2024: Asset management, Asset management system, Requirements*. Genebra: ISO/TC 251, 2024. Disponível em: https://www.iso.org/standard/83054.html.
3. U.S. DEPARTMENT OF ENERGY (US DOE). *Operations & Maintenance Best Practices: A Guide to Achieving Operational Efficiency (Release 3.0)*. Pacific Northwest National Laboratory, 2010. Disponível em: https://www.energy.gov/femp/operations-and-maintenance-best-practices-guide.
4. DELOITTE. *Predictive Maintenance and the Smart Factory*. Deloitte Insights, 2017. Disponível em: https://www2.deloitte.com/us/en/insights/focus/industry-4-0/using-predictive-technologies-for-asset-maintenance.html.
5. MCKINSEY & COMPANY. *Establishing the right analytics-based maintenance strategy*. McKinsey Insights. Disponível em: https://www.mckinsey.com/capabilities/operations/our-insights.
6. ZABBIX LLC. *Zabbix Documentation: Monitoring, Triggers and API*. Disponível em: https://www.zabbix.com/documentation/.
7. SAP SE. *SAP S/4HANA Enterprise Asset Management (Plant Maintenance, PM)*. Disponível em: https://help.sap.com/.
8. CORMEN, Thomas H. et al. *Algoritmos: Teoria e Prática*. 3. ed. Rio de Janeiro: Elsevier, 2012.
9. MONTGOMERY, Douglas C.; RUNGER, George C. *Estatística Aplicada e Probabilidade para Engenheiros*. 6. ed. Rio de Janeiro: LTC, 2016.
10. PYTHON SOFTWARE FOUNDATION. *Python 3 Documentation: Data Structures and Standard Library*. Disponível em: https://docs.python.org/3/.
11. STREAMLIT INC.; PLOTLY TECHNOLOGIES. *Streamlit & Plotly Python Documentation*. Disponível em: https://docs.streamlit.io/ e https://plotly.com/python/.

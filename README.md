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

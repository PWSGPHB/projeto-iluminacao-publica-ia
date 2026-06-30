# Sistema Inteligente de Controle da Iluminacao Publica com IA

## 1. Resumo Tecnico

O projeto propoe o desenvolvimento de um sistema inteligente para controle automatizado da iluminacao publica em postes urbanos. A solucao utiliza sensores, comunicacao em rede e algoritmos de inteligencia artificial para ajustar dinamicamente a intensidade luminosa conforme a necessidade real de cada regiao da cidade.

O objetivo principal e reduzir o consumo de energia eletrica, aumentar a eficiencia operacional da iluminacao publica e permitir o monitoramento remoto dos postes. A inteligencia artificial sera responsavel por analisar dados como horario, luminosidade ambiente, fluxo de veiculos e pedestres, historico de consumo e condicoes climaticas, definindo niveis adequados de iluminacao para cada cenario.

## 2. Problema

A iluminacao publica tradicional costuma operar de forma fixa, permanecendo ligada em intensidade maxima durante todo o periodo noturno, independentemente da presenca de pessoas, veiculos ou da real necessidade de iluminacao. Esse modelo gera desperdicio de energia eletrica, aumento dos custos publicos e maior desgaste dos equipamentos.

## 3. Objetivo Geral

Desenvolver um sistema baseado em inteligencia artificial capaz de controlar automaticamente a intensidade da iluminacao publica, reduzindo o consumo de energia sem comprometer a seguranca e a visibilidade em vias urbanas.

## 4. Objetivos Especificos

- Monitorar postes de iluminacao publica em tempo real.
- Coletar dados de luminosidade, movimento, horario e consumo energetico.
- Ajustar automaticamente a intensidade das luminarias.
- Identificar falhas ou consumo anormal nos postes.
- Controlar o tempo de vida de cada luminaria.
- Predizer, por meio de inteligencia artificial, a vida util restante das lampadas.
- Apoiar a manutencao preditiva, indicando quais luminarias devem ser substituidas antes da falha.
- Reduzir custos operacionais com energia e manutencao.
- Criar uma plataforma de acompanhamento para gestores publicos.
- Avaliar a economia de energia obtida apos a implantacao.

## 5. Metodologia Tecnica

O desenvolvimento do projeto sera realizado em etapas, envolvendo levantamento de requisitos, modelagem da solucao, prototipagem, coleta de dados, treinamento dos modelos de inteligencia artificial, integracao do sistema e validacao dos resultados.

### 5.1 Levantamento de Requisitos

Nesta etapa serao definidos os requisitos tecnicos e operacionais do sistema, como quantidade estimada de postes monitorados, tipo de luminaria utilizada, disponibilidade de rede de comunicacao, locais prioritarios para implantacao piloto, criterios minimos de seguranca e indicadores de economia de energia.

### 5.2 Modelagem da Arquitetura

A arquitetura sera projetada para permitir coleta de dados em tempo real, controle remoto das luminarias, armazenamento historico, analise automatica de padroes, geracao de alertas e escalabilidade para diferentes regioes da cidade.

### 5.3 Prototipagem do Dispositivo de Poste

Sera desenvolvido um prototipo eletronico para simular o funcionamento de um poste inteligente, contendo microcontrolador, sensor de luminosidade, sensor de presenca ou movimento, modulo de medicao de corrente eletrica, comunicacao e circuito de controle de intensidade da luminaria.

### 5.4 Coleta e Armazenamento de Dados

Os dados coletados pelos dispositivos serao enviados para uma plataforma central, incluindo identificacao do poste, data e hora, luminosidade ambiente, deteccao de movimento, consumo instantaneo, status da luminaria, intensidade aplicada e localizacao.

### 5.5 Desenvolvimento do Modulo de IA

O modulo de inteligencia artificial sera responsavel por recomendar ou tomar decisoes sobre o nivel ideal de iluminacao, prever periodos de maior e menor movimentacao, detectar consumo fora do padrao, identificar falhas e otimizar o uso de energia por regiao.

### 5.6 Desenvolvimento da Plataforma de Monitoramento

A plataforma permitira visualizar os postes em mapa, acompanhar consumo por poste, rua ou regiao, receber alertas, gerar relatorios de economia, controlar manualmente a intensidade e configurar regras automaticas.

### 5.7 Integracao, Testes e Validacao

Os modulos do sistema serao integrados e testados em ambiente controlado e posteriormente em um piloto. A validacao sera feita comparando o consumo antes e depois da aplicacao do sistema inteligente.

## 6. Arquitetura do Sistema

O sistema sera composto por dispositivos instalados nos postes, uma rede de comunicacao, uma plataforma central de processamento, um modulo de inteligencia artificial e uma interface web de monitoramento.

### 6.1 Modulo Instalado no Poste

Componentes principais:

- Microcontrolador ESP32, STM32 ou equivalente.
- Sensor de luminosidade.
- Sensor de presenca ou movimento.
- Sensor de corrente.
- Modulo de comunicacao.
- Driver de controle para luminaria LED.
- Fonte de alimentacao.
- Firmware embarcado.

Funcoes do modulo:

- Coletar dados em intervalos definidos.
- Enviar leituras para o servidor.
- Receber comandos de intensidade luminosa.
- Aplicar controle automatico local em caso de falha de comunicacao.
- Detectar falhas basicas.

### 6.2 Rede de Comunicacao

Opcoes possiveis:

- LoRaWAN.
- NB-IoT.
- 4G/5G.
- Wi-Fi Mesh.

O protocolo MQTT pode ser utilizado por ser leve, eficiente e adequado para aplicacoes IoT.

Fluxo basico:

```text
Poste inteligente -> Gateway ou rede IoT -> Broker MQTT -> Backend -> Banco de dados / IA / Dashboard
```

### 6.3 Backend

O backend sera responsavel por receber dados dos postes, validar informacoes, armazenar registros, integrar dados externos, enviar comandos, gerenciar usuarios e disponibilizar APIs para o dashboard.

Tecnologias possiveis:

- Python com FastAPI.
- Node.js com NestJS ou Express.
- Java com Spring Boot.
- MQTT para comunicacao IoT.
- API REST para comunicacao com o frontend.

### 6.4 Banco de Dados

Uma escolha inicial recomendada e PostgreSQL com extensoes TimescaleDB e PostGIS.

Dados armazenados:

- Cadastro dos postes.
- Localizacao geografica.
- Historico de luminosidade.
- Historico de movimento.
- Consumo energetico.
- Estado da luminaria.
- Eventos e alertas.
- Comandos enviados.
- Resultados de economia.

### 6.5 Modulo de IA

Funcoes:

- Previsao de fluxo por horario e regiao.
- Definicao automatica do nivel ideal de iluminacao.
- Deteccao de falhas e anomalias.
- Identificacao de postes com consumo fora do padrao.
- Sugestao de politicas de economia por zona urbana.
- Predicao da vida util restante de cada luminaria.
- Priorizacao de manutencao preventiva com base no risco de falha.

### 6.6 Dashboard Web

Funcionalidades:

- Mapa com localizacao dos postes.
- Status em tempo real.
- Consumo por rua, bairro ou regiao.
- Alertas de falhas.
- Historico de consumo.
- Vida util estimada de cada luminaria.
- Alertas de troca preventiva.
- Controle manual de intensidade.
- Configuracao de regras automaticas.
- Relatorios de economia.

## 7. Requisitos Funcionais

- RF01 - Permitir cadastro de postes.
- RF02 - Monitorar postes em tempo real.
- RF03 - Receber dados dos sensores.
- RF04 - Controlar intensidade luminosa.
- RF05 - Utilizar IA para recomendacao ou controle automatico.
- RF06 - Permitir controle manual por usuarios autorizados.
- RF07 - Detectar eventos de movimento.
- RF08 - Detectar falhas de luminaria, sensor ou comunicacao.
- RF09 - Gerar alertas e notificacoes.
- RF10 - Armazenar historico de consumo.
- RF11 - Gerar relatorios de economia.
- RF12 - Permitir configuracao de regras por regiao.
- RF13 - Exibir postes em mapa georreferenciado.
- RF14 - Gerenciar usuarios e perfis de acesso.
- RF15 - Registrar comandos enviados aos postes.
- RF16 - Integrar dados externos, como clima e eventos locais.
- RF17 - Registrar o tempo de operacao acumulado de cada luminaria.
- RF18 - Estimar a vida util restante das lampadas com base em dados historicos e operacionais.
- RF19 - Gerar alertas de manutencao preditiva antes da falha da luminaria.
- RF20 - Classificar luminarias por risco de falha e prioridade de substituicao.

## 8. Requisitos Nao Funcionais

- RNF01 - Alta disponibilidade.
- RNF02 - Escalabilidade para milhares de postes.
- RNF03 - Baixa latencia na resposta a movimento.
- RNF04 - Seguranca da informacao.
- RNF05 - Confiabilidade em modo seguro.
- RNF06 - Interoperabilidade com protocolos IoT.
- RNF07 - Eficiencia energetica.
- RNF08 - Manutenibilidade.
- RNF09 - Usabilidade do dashboard.
- RNF10 - Rastreabilidade das acoes.
- RNF11 - Precisao dos dados.
- RNF12 - Tolerancia a falhas.
- RNF13 - Compatibilidade com luminarias LED dimerizaveis.
- RNF14 - Privacidade dos dados.
- RNF15 - Custo viavel de implantacao.
- RNF16 - Sustentabilidade.

## 9. Regras de Negocio

- RN01 - Durante o periodo noturno, vias publicas nao devem ficar completamente sem iluminacao, exceto em areas autorizadas.
- RN02 - Regioes criticas devem operar com intensidade minima superior.
- RN03 - Ao detectar movimento, o poste e postes proximos devem aumentar a intensidade por um periodo configuravel.
- RN04 - Em caso de falha de comunicacao, o poste deve assumir uma intensidade segura.
- RN05 - Toda alteracao manual deve ser registrada.
- RN06 - A economia de energia deve ser calculada em comparacao com um cenario tradicional de iluminacao fixa.

## 10. Modelagem dos Dados

### 10.1 Entidades Principais

- Regiao.
- Poste.
- Luminaria.
- Sensor.
- Leitura de sensor.
- Consumo de energia.
- Evento de movimento.
- Comando de controle.
- Alerta.
- Usuario.
- Modelo de IA.
- Recomendacao da IA.
- Historico de vida util da luminaria.
- Ordem de manutencao.

### 10.2 Estrutura Sugerida

```text
regiao
- id_regiao
- nome
- tipo_regiao
- nivel_risco
- intensidade_minima
- descricao

poste
- id_poste
- codigo_identificacao
- id_regiao
- rua
- bairro
- latitude
- longitude
- status_operacional
- data_instalacao
- ultima_comunicacao

luminaria
- id_luminaria
- id_poste
- tipo
- potencia_nominal_w
- tecnologia
- dimerizavel
- interface_controle
- fabricante
- vida_util_estimada_horas
- horas_uso_acumuladas
- ciclos_liga_desliga
- data_instalacao
- data_prevista_substituicao
- probabilidade_falha
- vida_util_restante_horas
- status

sensor
- id_sensor
- id_poste
- tipo_sensor
- modelo
- unidade_medida
- status
- data_instalacao

leitura_sensor
- id_leitura
- id_sensor
- id_poste
- tipo_sensor
- valor
- unidade_medida
- data_hora

consumo_energia
- id_consumo
- id_poste
- potencia_instantanea_w
- energia_consumida_kwh
- tensao_v
- corrente_a
- fator_potencia
- data_hora

evento_movimento
- id_evento
- id_poste
- tipo_evento
- intensidade_evento
- duracao_segundos
- data_hora

comando_controle
- id_comando
- id_poste
- origem_comando
- intensidade_anterior
- intensidade_nova
- motivo
- status_execucao
- usuario_responsavel
- data_hora_envio
- data_hora_execucao

alerta
- id_alerta
- id_poste
- tipo_alerta
- severidade
- descricao
- status
- data_hora_abertura
- data_hora_fechamento

usuario
- id_usuario
- nome
- email
- senha_hash
- perfil
- status
- data_criacao

modelo_ia
- id_modelo
- nome
- versao
- tipo_modelo
- data_treinamento
- metrica_desempenho
- status

recomendacao_ia
- id_recomendacao
- id_poste
- id_modelo
- intensidade_recomendada
- confianca_modelo
- motivo_recomendacao
- aplicada
- data_hora

historico_vida_luminaria
- id_historico
- id_luminaria
- id_poste
- horas_uso_periodo
- intensidade_media_periodo
- temperatura_media
- consumo_medio_w
- ciclos_liga_desliga_periodo
- falhas_registradas
- vida_util_restante_estimada_horas
- probabilidade_falha
- data_hora

ordem_manutencao
- id_ordem
- id_luminaria
- id_poste
- tipo_manutencao
- prioridade
- motivo
- status
- data_abertura
- data_prevista_execucao
- data_fechamento
```

### 10.3 Relacionamentos

```text
Regiao 1 -> N Postes
Poste 1 -> 1 Luminaria
Poste 1 -> N Sensores
Poste 1 -> N Leituras de Sensor
Poste 1 -> N Consumos de Energia
Poste 1 -> N Eventos de Movimento
Poste 1 -> N Comandos de Controle
Poste 1 -> N Alertas
Poste 1 -> N Recomendacoes da IA
Poste 1 -> N Historicos de Vida da Luminaria
Luminaria 1 -> N Historicos de Vida da Luminaria
Luminaria 1 -> N Ordens de Manutencao
Modelo IA 1 -> N Recomendacoes da IA
Usuario 1 -> N Comandos Manuais
```

## 11. Modelo Inicial de IA

A estrategia recomendada e iniciar com regras inteligentes, explicaveis e seguras, evoluindo para modelos preditivos conforme o sistema acumular dados reais.

### 11.1 Fase 1 - Regras Inteligentes

Entradas usadas:

- Horario.
- Luminosidade ambiente.
- Movimento detectado.
- Tipo de via.
- Nivel de risco da regiao.
- Status do sensor.
- Status da comunicacao.

Saida principal:

```text
intensidade_luminosa_recomendada
```

Exemplo de regras:

```text
Se ainda houver luz natural suficiente:
    intensidade = 0%

Se for noite e nao houver movimento:
    intensidade = intensidade_minima_da_regiao

Se for noite e houver movimento:
    intensidade = 100% por tempo configurado

Se a regiao for critica:
    intensidade minima = 70%

Se houver falha de comunicacao:
    intensidade = modo_seguro

Se houver falha no sensor de movimento:
    intensidade = intensidade_segura_da_regiao

Se houver consumo anormal:
    gerar alerta e manter intensidade segura
```

### 11.2 Parametros por Tipo de Regiao

```text
Via residencial:
- Intensidade minima: 30%
- Intensidade com movimento: 100%
- Tempo em intensidade maxima: 2 minutos

Avenida principal:
- Intensidade minima: 60%
- Intensidade com movimento: 100%
- Tempo em intensidade maxima: 3 minutos

Regiao critica:
- Intensidade minima: 70%
- Intensidade com movimento: 100%
- Tempo em intensidade maxima: 5 minutos

Praca publica:
- Intensidade minima: 50%
- Intensidade com movimento: 100%
- Tempo em intensidade maxima: 4 minutos
```

### 11.3 Pseudocodigo

```python
def recomendar_intensidade(dados):
    if dados["falha_comunicacao"]:
        return 100, "modo_seguro_comunicacao"

    if dados["falha_sensor"]:
        return dados["intensidade_segura"], "modo_seguro_sensor"

    if dados["luminosidade_lux"] > 100:
        return 0, "luz_natural_suficiente"

    if dados["nivel_risco"] == "alto":
        intensidade_minima = 70
    elif dados["tipo_via"] == "avenida":
        intensidade_minima = 60
    elif dados["tipo_via"] == "praca":
        intensidade_minima = 50
    else:
        intensidade_minima = 30

    if dados["movimento_detectado"]:
        return 100, "movimento_detectado"

    return intensidade_minima, "operacao_economica"
```

### 11.4 Fase 2 - Regras com Aprendizado Estatistico

Apos algumas semanas ou meses de coleta, o sistema pode usar medias historicas e frequencias de eventos para ajustar regras por horario, regiao e tipo de via.

Indicadores uteis:

- Media de movimento por hora.
- Consumo medio por poste.
- Frequencia de alertas.
- Percentual de tempo em 100%.
- Percentual de tempo em baixa intensidade.
- Economia estimada.

### 11.5 Fase 3 - Modelo Preditivo de Movimento

Objetivo:

```text
Prever a probabilidade de movimento em determinado poste ou regiao nos proximos minutos.
```

Entradas:

- Hora do dia.
- Dia da semana.
- Tipo de via.
- Nivel de risco.
- Historico de movimento.
- Luminosidade.
- Clima.
- Eventos locais.
- Feriado.

Saida:

```text
probabilidade_movimento
```

Modelos possiveis:

- Arvore de decisao.
- Random Forest.
- Gradient Boosting.
- Regressao logistica.
- XGBoost.
- LightGBM.

### 11.6 Fase 4 - Deteccao de Anomalias

Objetivo:

```text
Detectar comportamento fora do padrao.
```

Exemplos de anomalias:

- Consumo alto com luminaria em baixa intensidade.
- Consumo zero durante a noite.
- Poste sem comunicacao por muito tempo.
- Sensor de movimento sempre ativo.
- Sensor de luminosidade com valor fixo.
- Luminaria em 100% sem justificativa.

Modelos possiveis:

- Isolation Forest.
- One-Class SVM.
- Regras estatisticas.
- Z-score.
- Media movel.

### 11.7 Fase 5 - Otimizacao da Iluminacao

Em uma etapa avancada, o sistema pode otimizar a iluminacao considerando economia e seguranca simultaneamente.

Objetivo:

```text
Minimizar consumo de energia mantendo iluminacao minima adequada.
```

### 11.8 Fase 6 - Predicao da Vida Util das Lampadas

Nesta fase, a inteligencia artificial sera usada para estimar a vida util restante de cada luminaria e prever o risco de falha antes que a lampada pare de funcionar.

Objetivos:

- Controlar quantas horas cada luminaria ja operou.
- Identificar luminarias com desgaste acelerado.
- Prever a data provavel de substituicao.
- Reduzir manutencoes emergenciais.
- Planejar compras e equipes de manutencao com antecedencia.

Entradas do modelo:

- Horas de uso acumuladas.
- Potencia nominal da luminaria.
- Intensidade media de operacao.
- Quantidade de ciclos liga/desliga.
- Temperatura ambiente ou temperatura do modulo, se disponivel.
- Consumo medio e variacao de consumo.
- Historico de falhas.
- Fabricante e modelo da luminaria.
- Tempo desde a instalacao.
- Condicoes da regiao, como umidade, chuva e vibracao.

Saidas do modelo:

```text
vida_util_restante_horas
probabilidade_falha
data_prevista_substituicao
prioridade_manutencao
```

Exemplo:

```text
Luminaria L-058
Horas de uso acumuladas: 42.000 h
Vida util nominal: 50.000 h
Vida util restante estimada: 5.800 h
Probabilidade de falha nos proximos 60 dias: 72%
Prioridade: alta
```

Modelos possiveis:

- Regressao linear ou regressao random forest para estimar horas restantes.
- Random Forest ou Gradient Boosting para classificar risco de falha.
- Analise de sobrevivencia para estimar tempo ate a falha.
- Modelos estatisticos com media movel e degradacao por consumo.

No MVP, a primeira versao pode usar uma formula simples:

```text
vida_util_restante = vida_util_nominal - horas_uso_acumuladas
```

Depois, o calculo pode ser melhorado com fatores de correcao:

```text
vida_util_ajustada = vida_util_nominal
                      - horas_uso_acumuladas
                      - penalidade_por_temperatura
                      - penalidade_por_ciclos_liga_desliga
                      - penalidade_por_consumo_anormal
```

Exemplo de regra inicial:

```text
Se vida util restante < 10% da vida util nominal:
    gerar alerta de troca preventiva

Se probabilidade de falha > 70%:
    abrir ordem de manutencao com prioridade alta

Se consumo aumentar sem aumento de intensidade:
    marcar luminaria como possivel degradacao
```

## 12. Estrategia Recomendada para o MVP

O MVP deve ser simples e demonstravel.

Escopo sugerido:

- 1 poste simulado ou prototipo com ESP32.
- Sensor de luminosidade.
- Sensor de movimento.
- Controle de intensidade da luz.
- Registro de horas de uso da luminaria.
- Estimativa simples de vida util restante.
- Backend simples.
- Dashboard basico.
- Regras inteligentes de economia.
- Alerta de troca preventiva.
- Relatorio de consumo estimado.

Etapas:

```text
1. Implementar regras inteligentes.
2. Coletar dados reais ou simulados.
3. Gerar relatorios estatisticos.
4. Criar modelo preditivo de movimento.
5. Criar modelo de deteccao de anomalias.
6. Integrar recomendacoes da IA ao controle automatico.
7. Comparar economia obtida com cenario tradicional.
8. Registrar horas de uso e estimar vida util restante das luminarias.
9. Gerar alertas de manutencao preditiva.
```

## 13. Metricas de Avaliacao

- Economia de energia em percentual.
- Tempo medio em intensidade reduzida.
- Tempo de resposta ao movimento.
- Numero de falhas detectadas corretamente.
- Taxa de falsos alertas.
- Precisao na previsao de movimento.
- Precisao na previsao de falha das luminarias.
- Erro medio na estimativa de vida util restante.
- Percentual de manutencoes realizadas antes da falha.
- Reducao de manutencoes emergenciais.
- Reducao do consumo por regiao.
- Satisfacao dos usuarios e gestores.

## 14. Conclusao Tecnica

O projeto deve iniciar com uma abordagem baseada em regras inteligentes, pois ela e simples, confiavel, auditavel e adequada para uma primeira versao funcional. A inteligencia artificial preditiva deve ser adicionada progressivamente, apos a coleta de dados suficientes para aprendizado dos padroes reais de movimentacao, consumo e falhas da cidade.

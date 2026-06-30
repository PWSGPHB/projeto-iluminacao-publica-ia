# Projeto Iluminacao Publica Inteligente com IA

Este projeto propoe um sistema inteligente para reduzir o consumo de energia da iluminacao publica por meio do controle automatico da intensidade das luminarias em postes urbanos.

A solucao combina conceitos de Internet das Coisas, monitoramento remoto, analise de dados e inteligencia artificial para ajustar a iluminacao conforme a necessidade real de cada regiao da cidade, sem comprometer a seguranca publica.

## Objetivo

Desenvolver uma solucao capaz de controlar automaticamente a intensidade da iluminacao publica, reduzir desperdicio de energia, monitorar falhas e prever a vida util das lampadas utilizando inteligencia artificial.

## Problema

Em muitos municipios, a iluminacao publica permanece ligada em intensidade maxima durante toda a noite, independentemente da movimentacao de pessoas e veiculos. Esse modelo gera alto consumo de energia, maior custo operacional e desgaste acelerado das luminarias.

## Solucao Proposta

O sistema proposto utiliza sensores instalados nos postes para coletar dados de luminosidade, movimento, consumo eletrico e estado da luminaria. Esses dados sao enviados para uma plataforma central, onde regras inteligentes e modelos de IA analisam o contexto e definem o nivel ideal de iluminacao.

Exemplos de funcionamento:

- Reduzir a intensidade em ruas com baixa movimentacao durante a madrugada.
- Aumentar a iluminacao quando houver deteccao de pedestres, ciclistas ou veiculos.
- Manter intensidade minima maior em regioes classificadas como criticas.
- Detectar consumo anormal ou falhas de comunicacao.
- Prever a vida util restante das lampadas e gerar alertas de manutencao.

## Principais Funcionalidades

- Monitoramento dos postes em tempo real.
- Controle automatico da intensidade das luminarias.
- Controle manual por operadores autorizados.
- Coleta de dados de sensores.
- Historico de consumo energetico.
- Relatorios de economia.
- Deteccao de falhas e anomalias.
- Previsao de vida util das lampadas.
- Alertas de manutencao preditiva.
- Dashboard para gestores publicos.

## Uso de Inteligencia Artificial

O projeto inicia com uma abordagem baseada em regras inteligentes, por ser simples, explicavel e segura para uma primeira versao funcional.

Com a coleta de dados, a solucao pode evoluir para modelos preditivos capazes de:

- Prever movimentacao por horario e regiao.
- Recomendar o nivel ideal de iluminacao.
- Detectar anomalias no consumo.
- Identificar possiveis falhas em sensores ou luminarias.
- Estimar a vida util restante das lampadas.
- Priorizar manutencoes preventivas.

## Manutencao Preditiva

Uma parte importante do projeto e o controle do ciclo de vida de cada lampada. O sistema registra horas de uso, intensidade media, ciclos liga/desliga, consumo e historico de falhas.

Com esses dados, a IA pode estimar:

- vida util restante da luminaria;
- probabilidade de falha;
- data prevista de substituicao;
- prioridade de manutencao.

Isso ajuda a reduzir manutencoes emergenciais, melhorar o planejamento das equipes tecnicas e evitar que lampadas queimadas permaneçam sem substituicao.

## Arquitetura Geral

```text
Sensores do poste
        |
Microcontrolador
        |
Modulo de comunicacao
        |
MQTT / Gateway IoT
        |
Backend
   |        |
Banco     IA
   |        |
Dashboard web
        |
Gestor publico
```

## Tecnologias Propostas

- ESP32, Arduino ou STM32 para prototipagem.
- Sensores de luminosidade, movimento e corrente.
- MQTT para comunicacao IoT.
- LoRaWAN, NB-IoT, 4G/5G ou Wi-Fi Mesh.
- Python com FastAPI ou Node.js no backend.
- PostgreSQL, TimescaleDB e PostGIS para armazenamento.
- Scikit-learn, TensorFlow ou PyTorch para IA.
- React, Vue, Grafana ou Power BI para visualizacao.

## MVP Sugerido

A primeira versao funcional pode conter:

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

## Metricas de Avaliacao

- Percentual de economia de energia.
- Tempo medio em intensidade reduzida.
- Tempo de resposta ao movimento.
- Precisao na previsao de movimento.
- Precisao na previsao de falhas.
- Erro medio na estimativa de vida util.
- Reducao de manutencoes emergenciais.
- Reducao do consumo por regiao.

## Status do Projeto

Projeto em fase de documentacao tecnica e planejamento do MVP.

O documento completo esta disponivel em:

[documentacao_tecnica.md](documentacao_tecnica.md)

## Proximos Passos

- Definir o escopo exato do prototipo.
- Criar simulacao inicial dos sensores.
- Implementar as primeiras regras inteligentes.
- Criar banco de dados inicial.
- Desenvolver uma API simples para receber leituras.
- Criar dashboard de monitoramento.
- Evoluir para modelo preditivo com dados historicos.


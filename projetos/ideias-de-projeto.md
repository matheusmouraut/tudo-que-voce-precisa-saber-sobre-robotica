# Ideias de projeto

Projetos para fazer depois da trilha básica, organizados por dificuldade.
Todos usam componentes comuns de kit.

## Nível 1 — um sensor e um atuador

| Projeto | Componentes | O que aprende |
|---|---|---|
| Luminária automática | LDR, LED | leitura analógica e limiar |
| Alarme de porta | sensor magnético, buzzer | entrada digital |
| Termômetro de bancada | DHT11, display | leitura por biblioteca |
| Contador de pessoas | sensor infravermelho, display | detectar borda de sinal |
| Cofre com senha | teclado, servo | comparação de sequência |
| Regador com aviso | sensor de umidade de solo, buzzer | calibração de sensor |

## Nível 2 — mais de um sensor, ou decisão composta

| Projeto | Componentes | O que aprende |
|---|---|---|
| Estação meteorológica | DHT11, LDR, display | integrar várias leituras |
| Semáforo com botão de pedestre | LEDs, botão | máquina de estados |
| Sensor de estacionamento | ultrassônico, buzzer, LEDs | escala de alerta |
| Piano de luz | LDRs, buzzer | mapear faixa para frequência |
| Caixa de som com nível | microfone, matriz de LED | processar sinal |
| Fechadura com cartão | leitor RFID, servo | comparar identificador |

## Nível 3 — robôs

| Projeto | Componentes | O que aprende |
|---|---|---|
| Carrinho por Bluetooth | ponte H, HC-05 | comunicação sem fio |
| Seguidor de linha rápido | 5 sensores IR, ponte H | controle proporcional |
| Sumô de robôs | ultrassônico, IR, ponte H | estratégia e estados |
| Braço robótico | 4 servos, potenciômetros | cinemática simples |
| Robô labirinto | ultrassônico, servo, motores | algoritmo de busca |
| Plotter de desenho | 2 motores de passo, servo | coordenadas |

## Nível 4 — conectado

Exige ESP32 no lugar do Arduino.

| Projeto | O que aprende |
|---|---|
| Estação meteorológica online | enviar dados para a nuvem |
| Controle de luz pelo celular | servidor web embarcado |
| Monitor de laboratório | registro contínuo de dados |
| Robô controlado por navegador | página servida pela própria placa |
| Painel de avisos do HUB | buscar dados na internet |

## Escolhendo um projeto

Quatro perguntas antes de começar:

1. Quais componentes já existem no laboratório?
2. Quanto tempo há de verdade?
3. O que acontece se a parte mais difícil não funcionar?
4. Dá para entregar uma versão simples primeiro?

A quarta é a mais importante. Um projeto que funciona pela metade e é
apresentado vale mais que um ambicioso que não liga no dia.

## Estrutura de apresentação

| Etapa | Tempo |
|---|---|
| O que é e para que serve | 30 s |
| Demonstração funcionando | 1 min |
| Como funciona por dentro | 1 min |
| Um problema que apareceu e como foi resolvido | 30 s |
| O que faria diferente | 30 s |

O quarto item é o que mais ensina e o mais pulado.

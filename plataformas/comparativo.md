# Comparativo de placas

Arduino não é a única opção, e nem sempre é a melhor. O que decide é o projeto.

| | Arduino Uno | ESP32 | micro:bit |
|---|---|---|---|
| Processador | 16 MHz, 8 bits | 240 MHz, 32 bits | 64 MHz, 32 bits |
| Memória de programa | 32 KB | 4 MB | 512 KB |
| Memória RAM | 2 KB | 520 KB | 128 KB |
| Pinos de entrada e saída | 14 digitais, 6 analógicos | 34 | 25 |
| Wi-Fi e Bluetooth | não | sim, os dois | Bluetooth |
| Tensão dos pinos | 5 V | 3,3 V | 3 V |
| Sensores embutidos | nenhum | sensor de toque | acelerômetro, bússola, luz, temperatura, botões, matriz de LED |
| Programação | C++ | C++, MicroPython | blocos, MicroPython, JavaScript |
| Preço | baixo | baixo | médio |

## Quando usar cada uma

**Arduino Uno** — aprender eletrônica. Os pinos são 5 V, aguentam engano, a
placa é robusta e existe material em português para tudo. É a melhor escolha
para quem está começando a montar circuitos.

**ESP32** — qualquer coisa conectada. Wi-Fi e Bluetooth vêm de fábrica, e o
processador é quinze vezes mais rápido. Projeto que manda dado para a internet,
servidor web embarcado, automação de casa.

**micro:bit** — primeiros passos em programação, especialmente com crianças.
Já vem com sensores e display, então dá para programar algo interessante sem
montar circuito nenhum. A programação em blocos elimina a barreira da sintaxe.

## A armadilha dos 3,3 V

Arduino trabalha em 5 V. ESP32 e micro:bit, em 3,3 V.

Ligar um sensor de 5 V direto num pino de ESP32 pode danificar a entrada. O
caminho é um divisor de tensão ou um conversor de nível.

No sentido contrário, um sinal de 3,3 V costuma ser lido como `HIGH` por um
Arduino de 5 V, mas sem margem de segurança.

| De | Para | Precisa de conversor |
|---|---|---|
| 5 V | 3,3 V | sim |
| 3,3 V | 5 V | normalmente não, mas é arriscado |

## Memória

Os 2 KB de RAM do Uno acabam rápido. Cada `String` consome memória, e um
programa que usa muitas delas trava sem dar erro claro.

Sintoma de RAM esgotada: o programa reinicia sozinho, ou se comporta de forma
aleatória, sem erro de compilação.

No ESP32 isso praticamente não acontece.

## Migrando de uma para outra

O conceito é o mesmo: `setup()`, `loop()`, `digitalWrite()`, `analogRead()`. O
código do Arduino roda no ESP32 com poucas mudanças.

O que muda:

| Item | Cuidado |
|---|---|
| Numeração dos pinos | não é a mesma |
| Tensão | 5 V contra 3,3 V |
| `analogRead` | ESP32 vai até 4095, não 1023 |
| PWM | ESP32 usa funções próprias |
| Bibliotecas | nem todas são compatíveis |

## Para a trilha do HUB

A capacitação começa no Uno por ser a placa que mais perdoa erro de montagem e
a que tem mais material de apoio.

O passo natural depois é o ESP32, quando os projetos passam a precisar de rede.

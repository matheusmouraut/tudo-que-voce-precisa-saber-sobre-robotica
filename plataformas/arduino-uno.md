# Arduino Uno

A placa da capacitação. Microcontrolador ATmega328P, 16 MHz, pinos de 5 V.

## Por que ela é a escolha para aprender

| Motivo | Detalhe |
|---|---|
| Pinos de 5 V | perdoam engano que destruiria uma placa de 3,3 V |
| Chip removível | se queimar, troca só o chip |
| Material em português | qualquer dúvida já foi respondida |
| Shields | placas de expansão encaixam direto |
| Simulador | o TinkerCAD simula o Uno completo |

## Especificações

| Item | Valor |
|---|---|
| Processador | ATmega328P, 16 MHz |
| Memória de programa | 32 KB, com 0,5 KB usados pelo bootloader |
| RAM | 2 KB |
| EEPROM | 1 KB |
| Pinos digitais | 14, sendo 6 com PWM |
| Entradas analógicas | 6, de 10 bits |
| Corrente por pino | 20 mA |
| Tensão de entrada | 7 a 12 V pelo plug |

## Os 2 KB de RAM

É pouco, e acaba sem avisar.

Cada `String` consome memória, e usar muitas delas em laço leva ao
esgotamento. O sintoma é cruel: o programa compila, envia, roda um pouco e
começa a se comportar de forma aleatória ou reinicia sozinho.

Para economizar:

```cpp
Serial.println(F("texto fixo"));   // guarda o texto na memória de programa
```

O `F()` move a mensagem para a memória de programa, que tem 32 KB em vez de 2.

## Clones

Os clones usam o chip CH340 para falar com o USB, no lugar do chip original.
Funcionam igual, mas exigem o **driver CH340** instalado.

Sem o driver, nenhuma porta aparece na Arduino IDE — e é o problema número um
do primeiro dia de aula.

## Uno, Nano e Mega

| | Uno | Nano | Mega 2560 |
|---|---|---|---|
| Mesmo chip do Uno | — | sim | não, é maior |
| Tamanho | médio | pequeno | grande |
| Pinos digitais | 14 | 14 | 54 |
| Entradas analógicas | 6 | 8 | 16 |
| Memória de programa | 32 KB | 32 KB | 256 KB |
| Encaixa em protoboard | não | sim | não |

O Nano é o mesmo Uno em formato menor, e encaixa direto na protoboard — bom
para o projeto final, quando o circuito vira definitivo.

O Mega entra quando os pinos acabam: um robô com vários sensores, motores e
display chega lá rápido.

## Alimentação

| Forma | Tensão | Observação |
|---|---|---|
| USB | 5 V | limitado pela porta do computador |
| Plug P4 | 7 a 12 V | passa pelo regulador, que esquenta |
| Pino VIN | 7 a 12 V | mesmo caminho do plug |
| Pino 5V | 5 V | direto, **sem proteção** |

Alimentar pelo pino 5V com tensão errada queima a placa na hora. Em caso de
dúvida, use o plug.

## Limites que importam

| Grandeza | Valor |
|---|---|
| Corrente por pino | 20 mA recomendado, 40 mA absoluto |
| Corrente somada | 200 mA |
| Saída 5 V pelo USB | 400 a 500 mA |
| Tensão em pino de entrada | 0 a 5 V |

Esses quatro números explicam por que LED precisa de resistor e por que motor
precisa de driver.

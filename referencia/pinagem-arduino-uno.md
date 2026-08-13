# Pinagem do Arduino Uno

## Pinos digitais

| Pino | Observação |
|---|---|
| 0 (RX) | usado pela serial e pelo USB — evite |
| 1 (TX) | usado pela serial e pelo USB — evite |
| 2 | interrupção externa 0 |
| 3 | **PWM** · interrupção externa 1 |
| 4 | |
| 5 | **PWM** |
| 6 | **PWM** |
| 7 | |
| 8 | |
| 9 | **PWM** |
| 10 | **PWM** · SPI (SS) |
| 11 | **PWM** · SPI (MOSI) |
| 12 | SPI (MISO) |
| 13 | SPI (SCK) · LED embutido na placa |

## Pinos analógicos

| Pino | Observação |
|---|---|
| A0 a A3 | entrada analógica |
| A4 | entrada analógica · **I2C (SDA)** |
| A5 | entrada analógica · **I2C (SCL)** |

Todos os pinos analógicos também funcionam como digitais, se precisar.

## Alimentação

| Pino | Descrição |
|---|---|
| VIN | entrada de 7 a 12 V |
| 5V | saída regulada de 5 V |
| 3.3V | saída de 3,3 V, máximo 50 mA |
| GND | terra (há três pinos GND na placa) |
| RESET | reinicia ao ser levado a `LOW` |

## Limites elétricos

| Grandeza | Valor |
|---|---|
| Corrente por pino | 20 mA recomendado, 40 mA absoluto |
| Corrente somada de todos os pinos | 200 mA |
| Saída 5 V alimentada por USB | ~400 a 500 mA |
| Tensão em pino de entrada | 0 a 5 V |

## Conflitos que pegam de surpresa

| Recurso | Ocupa | Efeito |
|---|---|---|
| `Serial` | pinos 0 e 1 | não use esses pinos para outra coisa |
| `tone()` | temporizador do PWM | atrapalha `analogWrite()` nos pinos 3 e 11 |
| `Servo.h` | temporizador do PWM | atrapalha `analogWrite()` nos pinos 9 e 10 |
| I2C | A4 e A5 | não use como entrada analógica ao mesmo tempo |
| SPI | 10, 11, 12, 13 | idem |

O conflito de `Servo.h` com os pinos 9 e 10 explica muito LED que "parou de
fazer fade" quando o servo entrou no projeto.

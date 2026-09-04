# Alimentação: quando o 5 V do Arduino não basta

O sintoma é sempre parecido: o projeto funciona, você adiciona um motor, e a
placa começa a reiniciar sozinha. Não é bug de código.

## O que o Arduino Uno consegue entregar

| Fonte | Corrente disponível |
|---|---|
| Pino 5 V alimentado por USB | ~400 a 500 mA (limitado pela porta USB) |
| Pino 5 V com fonte no plug | ~800 mA, mas o regulador esquenta |
| Cada pino digital | 20 mA recomendado |
| Todos os pinos somados | 200 mA |

## O que os componentes consomem

| Componente | Consumo típico | Pico |
|---|---|---|
| LED | 15 mA | — |
| Servo SG90 parado | 10 mA | — |
| Servo SG90 girando | 100 a 250 mA | ~700 mA travado |
| Motor DC pequeno | 150 a 300 mA | ~1 A na partida |
| HC-SR04 | 15 mA | — |

Um servo sem carga passa. **Dois servos, ou um servo com carga, não.**

## Por que a placa reinicia

Quando o servo arranca, ele puxa um pico de corrente. A tensão da linha de 5 V
cai por um instante. Se cair abaixo do limite, o microcontrolador entende que
está sendo desligado e reinicia.

O sintoma engana porque parece aleatório e parece software.

## A solução

Fonte externa para os atuadores, mantendo o **GND comum**:

```
Fonte 5V (+) ──── alimentação do servo / driver do motor
Fonte 5V (−) ──┬── GND do servo / driver
               └── GND do Arduino     ← obrigatório
Pino de sinal ─── entrada de controle
```

## O GND comum não é opcional

Sem ele, o Arduino e a fonte externa não têm referência de tensão em comum, e o
sinal enviado pelo pino não significa nada para o outro lado. O circuito fica
naquele estado péssimo de "quase funciona": às vezes responde, às vezes não.

É o fio mais esquecido e o que mais custa tempo de aula.

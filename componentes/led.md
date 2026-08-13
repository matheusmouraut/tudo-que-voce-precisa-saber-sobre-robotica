# LED

Diodo emissor de luz. O componente de saída mais simples que existe, e o
primeiro a queimar quando alguém esquece o resistor.

## Identificação

| Perna | Nome | Como reconhecer |
|---|---|---|
| Longa | ânodo (+) | a mais comprida |
| Curta | cátodo (−) | a mais curta, do lado do chanfro no corpo |

Se as pernas foram cortadas, olhe por dentro: a peça metálica maior é o cátodo.

## Ligação

```
Pino digital ──[ 220Ω ]──▶|── GND
```

O resistor pode ficar antes ou depois do LED. O que não pode é não existir.

## Código mínimo

```cpp
#define LED 8

void setup() {
  pinMode(LED, OUTPUT);
}

void loop() {
  digitalWrite(LED, HIGH);
  delay(500);
  digitalWrite(LED, LOW);
  delay(500);
}
```

## Escolha do resistor

| Cor do LED | Queda de tensão | Resistor em 5 V |
|---|---|---|
| Vermelho | ~1,8 V | 220 Ω |
| Amarelo | ~2,0 V | 220 Ω |
| Verde | ~2,2 V | 220 Ω |
| Azul / branco | ~3,2 V | 150 Ω |

Na prática, 220 Ω serve para todos em uso educacional. O azul fica um pouco
menos brilhante, e ninguém reclama.

## Limites

| Grandeza | Valor |
|---|---|
| Corrente típica | 15 a 20 mA |
| Corrente máxima | 30 mA (encurta a vida útil) |
| Tensão reversa | ~5 V |

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Não acende | polaridade invertida |
| Não acende, polaridade certa | perna na linha errada da protoboard |
| Acende fraquinho | resistor de valor alto demais (10 kΩ em vez de 220 Ω) |
| Acende forte e apaga para sempre | ligado sem resistor |
| Acende sem estar ligado em pino nenhum | fuga por outro caminho no circuito |

## Truque de sala

Queimar um LED sem resistor na frente da turma, uma vez, ensina mais do que
qualquer explicação. Vale o custo do LED.

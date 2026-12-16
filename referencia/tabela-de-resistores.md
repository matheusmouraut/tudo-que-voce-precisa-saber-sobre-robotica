# Tabela de resistores

## O código de cores

Resistores de quatro faixas: dois dígitos, um multiplicador, a tolerância.

| Cor | Dígito | Multiplicador | Tolerância |
|---|---|---|---|
| Preto | 0 | ×1 | — |
| Marrom | 1 | ×10 | ±1 % |
| Vermelho | 2 | ×100 | ±2 % |
| Laranja | 3 | ×1 000 | — |
| Amarelo | 4 | ×10 000 | — |
| Verde | 5 | ×100 000 | ±0,5 % |
| Azul | 6 | ×1 000 000 | ±0,25 % |
| Violeta | 7 | — | ±0,1 % |
| Cinza | 8 | — | — |
| Branco | 9 | — | — |
| Dourado | — | ×0,1 | ±5 % |
| Prata | — | ×0,01 | ±10 % |

A faixa de tolerância fica separada das outras. Segure o resistor com ela à
direita e leia da esquerda para a direita.

## Os valores que mais aparecem

| Valor | Faixas | Usado para |
|---|---|---|
| 220 Ω | vermelho, vermelho, marrom | limitar LED |
| 330 Ω | laranja, laranja, marrom | limitar LED, um pouco mais fraco |
| 1 kΩ | marrom, preto, vermelho | divisor, limitar sinal |
| 4,7 kΩ | amarelo, violeta, vermelho | pull-up de I2C |
| 10 kΩ | marrom, preto, laranja | pull-down, divisor com LDR |
| 100 kΩ | marrom, preto, amarelo | divisor de alta impedância |

**220 Ω e 10 kΩ se confundem.** A diferença está na terceira faixa: marrom
contra laranja.

## Escolhendo o resistor do LED

```
R = (tensão da fonte − queda do LED) ÷ corrente desejada
```

| LED | Queda | Resistor em 5 V |
|---|---|---|
| Vermelho | 1,8 V | 220 Ω |
| Amarelo | 2,0 V | 220 Ω |
| Verde | 2,2 V | 220 Ω |
| Azul | 3,2 V | 150 Ω |
| Branco | 3,2 V | 150 Ω |

Na prática, 220 Ω atende todos em uso didático. O azul fica um pouco menos
brilhante e ninguém reclama.

## Associações

**Em série** — somam:

```
R = R1 + R2
```

**Em paralelo** — o resultado é menor que o menor deles:

```
R = (R1 × R2) ÷ (R1 + R2)
```

Dois de 10 kΩ em paralelo dão 5 kΩ. Dois de 220 Ω em série dão 440 Ω. Útil
quando falta um valor na gaveta.

## Divisor de tensão

```
V_saída = V_entrada × R2 ÷ (R1 + R2)
```

| R1 | R2 | Saída com 5 V na entrada |
|---|---|---|
| 1 kΩ | 1 kΩ | 2,50 V |
| 1 kΩ | 2 kΩ | 3,33 V |
| 2 kΩ | 1 kΩ | 1,67 V |
| 10 kΩ | 10 kΩ | 2,50 V |

A segunda linha é a receita para ligar um sinal de 5 V numa entrada de 3,3 V.

## Potência

```
P = V × I
```

Resistor comum de kit é de 1/4 W. Em 5 V, isso nunca é problema. Com tensões
maiores, confira:

| Tensão sobre o resistor | Resistência mínima para 1/4 W |
|---|---|
| 5 V | 100 Ω |
| 12 V | 576 Ω |
| 24 V | 2,3 kΩ |

Resistor que esquenta a ponto de não dar para encostar está acima da potência.

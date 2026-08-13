# Resistor

Limita corrente. Não tem polaridade — pode ser montado em qualquer sentido.

## Lendo as faixas coloridas

Resistores de 4 faixas: as duas primeiras são dígitos, a terceira é o
multiplicador, a quarta é a tolerância.

| Cor | Dígito | Multiplicador |
|---|---|---|
| Preto | 0 | ×1 |
| Marrom | 1 | ×10 |
| Vermelho | 2 | ×100 |
| Laranja | 3 | ×1.000 |
| Amarelo | 4 | ×10.000 |
| Verde | 5 | ×100.000 |
| Azul | 6 | ×1.000.000 |
| Violeta | 7 | — |
| Cinza | 8 | — |
| Branco | 9 | — |

A faixa de tolerância costuma ser dourada (±5%) e fica separada das outras.

## Os dois valores que resolvem tudo em robótica educacional

| Valor | Faixas | Para quê |
|---|---|---|
| 220 Ω | vermelho, vermelho, marrom | limitar corrente de LED |
| 10 kΩ | marrom, preto, laranja | pull-down e divisor de tensão |

Confundir esses dois é o erro mais frequente. O de 220 Ω tem a terceira faixa
**marrom**; o de 10 kΩ tem a terceira faixa **laranja**.

## Associações

**Em série** — as resistências somam:

```
R = R1 + R2
```

**Em paralelo** — o resultado é menor que o menor deles:

```
R = (R1 × R2) / (R1 + R2)
```

Dois de 10 kΩ em paralelo dão 5 kΩ. Útil quando falta um valor na gaveta.

## Divisor de tensão

O uso mais comum depois de limitar LED. Serve para transformar uma resistência
variável (LDR, termistor) em uma tensão que o Arduino consegue ler:

```
5V ──[ R1 ]──┬── ponto de leitura
             │
           [ R2 ]
             │
            GND
```

```
V_leitura = 5 V × R2 / (R1 + R2)
```

Se R1 é o LDR: mais luz, menos resistência em R1, mais tensão no ponto de
leitura.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| LED muito fraco | usou 10 kΩ no lugar de 220 Ω |
| Leitura analógica sempre no extremo | divisor montado ao contrário |
| Resistor esquentando | valor baixo demais para a tensão aplicada |

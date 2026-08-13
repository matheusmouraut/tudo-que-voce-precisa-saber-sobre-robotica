# Digital e analógico

## A diferença em uma frase

Digital responde **sim ou não**. Analógico responde **quanto**.

| | Digital | Analógico |
|---|---|---|
| Valores possíveis | 2 (`HIGH` / `LOW`) | muitos |
| Exemplo de entrada | botão apertado ou não | quanto de luz tem no ambiente |
| Função de leitura | `digitalRead()` | `analogRead()` |
| Resultado | 0 ou 1 | 0 a 1023 |

## Por que 1023 e não 100 ou 1000

O conversor analógico-digital do Arduino Uno tem **10 bits**. Dez bits
representam 2¹⁰ = 1024 valores diferentes, contados de 0 a 1023.

A conversão para tensão é proporcional:

| Leitura | Tensão no pino |
|---|---|
| 0 | 0 V |
| 512 | ~2,5 V |
| 1023 | 5 V |

## O Arduino não tem saída analógica

Ele tem **PWM** (modulação por largura de pulso): liga e desliga o pino muito
rápido e varia a proporção de tempo ligado.

```
100% ████████████████   analogWrite(pino, 255)
 50% ████    ████       analogWrite(pino, 127)
 25% ██      ██         analogWrite(pino, 64)
```

Um LED nisso parece ter brilho intermediário porque o olho não acompanha o
piscar. Um motor gira mais devagar porque a inércia faz a média.

**Só alguns pinos fazem PWM.** No Uno: 3, 5, 6, 9, 10 e 11 — os marcados com
`~` na placa.

## A pegadinha das escalas

```
analogRead()   devolve  0 .. 1023
analogWrite()  aceita   0 .. 255
```

São escalas diferentes. Passar a leitura direto para a escrita satura o valor.
A ponte é o `map()`:

```cpp
int brilho = map(leitura, 0, 1023, 0, 255);
```

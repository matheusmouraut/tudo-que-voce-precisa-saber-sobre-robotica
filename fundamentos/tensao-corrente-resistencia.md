# Tensão, corrente e resistência

As três grandezas que explicam quase tudo o que acontece num circuito de
robótica educacional.

## A analogia da água

| Elétrica | Água | Unidade |
|---|---|---|
| Tensão | pressão na tubulação | volt (V) |
| Corrente | quantidade de água passando | ampère (A) |
| Resistência | estreitamento do cano | ohm (Ω) |

A tensão **empurra**. A corrente é o que **passa**. A resistência **dificulta**.

## Lei de Ohm

```
V = R × I
```

Rearranjada, ela responde as três perguntas do dia a dia:

| Pergunta | Conta |
|---|---|
| Qual resistor eu preciso? | R = V / I |
| Quanta corrente vai passar? | I = V / R |
| Que tensão vai sobrar? | V = R × I |

## O caso do LED

Um LED vermelho consome cerca de 2 V e aguenta bem uns 15 mA. Ligado nos 5 V do
Arduino sem nada no caminho, ele tenta puxar muito mais que isso e queima.

```
R = (5 V − 2 V) / 0,015 A = 200 Ω
```

Como 200 Ω não é valor comercial, usa-se **220 Ω** — o valor comercial logo
acima. Arredondar para cima é sempre seguro: menos corrente, LED um pouco menos
brilhante, e ninguém queima nada.

## Por que corrente é o que queima

Tensão sozinha não estraga nada. O que aquece e destrói é corrente passando por
onde não deveria. Por isso os limites do Arduino são declarados em corrente:

| Limite | Valor |
|---|---|
| Corrente por pino | 20 mA recomendado (40 mA absoluto) |
| Corrente somada de todos os pinos | 200 mA |

Um servo em movimento puxa centenas de miliampères. Um motor DC puxa mais
ainda. É por isso que eles precisam de fonte própria.

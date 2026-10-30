# Motor DC

Motor de corrente contínua. Liga na tensão, gira. Inverte os fios, gira para o
outro lado.

Diferente do servo, ele não sabe onde está: não existe comando de posição.

## Especificações do motor de kit

| Item | Valor típico |
|---|---|
| Tensão | 3 a 6 V |
| Rotação na saída da redução | 100 a 200 rpm |
| Corrente sem carga | 70 a 150 mA |
| Corrente com carga | 200 a 500 mA |
| Corrente travado | perto de 1 A |
| Redução | 1:48 ou 1:120 |

## A caixa de redução

O motor puro gira a milhares de rotações por minuto com força quase nenhuma. A
caixa de engrenagens troca velocidade por torque:

```
motor:  9000 rpm, torque baixo
          ↓  redução 1:48
saída:   190 rpm, torque 48 vezes maior
```

Redução maior significa mais força e menos velocidade. Para um carrinho de
aula, 1:48 é um bom equilíbrio.

## Nunca ligue direto no pino

O pino do Arduino entrega 20 mA com segurança. O motor consome de dez a
cinquenta vezes mais.

Além da corrente, o motor é uma bobina: ao desligar, devolve um pico de tensão
invertido que danifica o que estiver por perto. O driver protege contra os
dois problemas.

Use sempre uma ponte H ou um transistor com diodo de roda livre.

## A zona morta

Com PWM, o motor não começa a girar em 1. Abaixo de um certo valor a força não
vence o atrito interno e ele apenas zumbe.

| PWM | Comportamento típico |
|---|---|
| 0 a 50 | parado, às vezes zumbindo |
| 60 a 100 | gira devagar, trava com qualquer carga |
| 120 a 200 | faixa útil |
| 255 | velocidade máxima |

Em projeto cuidadoso, o valor mínimo medido vira o novo começo do `map()`.

## Por que dois motores nunca andam igual

Escovas, engrenagens e atrito nunca são idênticos, mesmo em motores do mesmo
lote. O carrinho anda torto por padrão.

As saídas: compensar o PWM de um lado, ou usar sensores para corrigir a
trajetória.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Zumbe mas não gira | PWM na zona morta ou pilha fraca |
| Gira ao contrário do outro | fios invertidos no borne |
| Esquenta muito | travado ou com carga acima do que aguenta |
| Perde força com o tempo | pilhas descarregando |
| Para quando o carrinho sobe uma rampa | torque insuficiente, precisa de redução maior |

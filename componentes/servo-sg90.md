# Servo motor SG90

Motor que vai para um **ângulo** e fica lá. Por dentro tem motor, redução e um
sensor de posição com controlador — o controle já vem pronto.

Não confundir com motor DC comum, que só gira sem parar.

## Especificações

| Item | Valor |
|---|---|
| Tensão | 4,8 a 6 V |
| Torque | ~1,8 kgf·cm em 4,8 V |
| Curso | 0 a 180° (varia de peça para peça) |
| Velocidade | ~0,1 s por 60° |
| Corrente parado | ~10 mA |
| Corrente girando | 100 a 250 mA |
| Corrente travado | até ~700 mA |
| Peso | 9 g |

## Os três fios

| Cor | Função | Onde vai |
|---|---|---|
| Marrom | GND | GND |
| Vermelho | alimentação | 5 V ou fonte externa |
| Laranja | sinal | qualquer pino digital |

Alguns fabricantes usam preto / vermelho / amarelo. A ordem é a mesma.

## Código mínimo

```cpp
#include <Servo.h>

Servo servo;

void setup() {
  servo.attach(6);
  servo.write(90);
}

void loop() {
  servo.write(10);
  delay(1000);
  servo.write(170);
  delay(1000);
}
```

## Por que 10° e 170°, e não 0° e 180°

O curso mecânico real varia entre peças. Mandar para 0° ou 180° faz o servo
forçar contra o batente interno — o barulhinho de "tec" que ele emite ali é
engrenagem sofrendo. Ficar entre 10° e 170° prolonga a vida do componente.

## Alimentação

Um servo sem carga funciona no 5 V do Arduino. **Dois servos, ou um servo com
carga, não.** O pico de corrente derruba a tensão e a placa reinicia — sintoma
que parece bug de software.

Com fonte externa, o GND precisa ser comum:

```
Fonte 5V (+) ──── fio vermelho
Fonte 5V (−) ──┬── fio marrom
               └── GND do Arduino    ← obrigatório
Pino digital ──── fio laranja
```

## Nunca force o braço com a mão

Com o servo energizado, girar o braço à força quebra as engrenagens de plástico.
Para reposicionar o horn, desligue primeiro.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Treme sem parar | alimentação insuficiente |
| Faz "tec" e para | ângulo além do curso mecânico |
| Arduino reinicia quando o servo gira | pico de corrente; use fonte externa |
| Não se mexe | fio de sinal no pino errado, ou `attach()` com outro pino |
| Gira sozinho ao ligar | posição inicial não definida antes do `attach()` |
| Movimento aos trancos | passo grande demais entre posições |

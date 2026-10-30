# Ponte H L298N

Driver de dois motores. Fica entre o Arduino e os motores, resolvendo dois
problemas: a corrente que o pino não entrega e a inversão de sentido.

## Pinos

| Pino | Função |
|---|---|
| ENA | velocidade do motor A — precisa de pino PWM |
| IN1, IN2 | sentido do motor A |
| IN3, IN4 | sentido do motor B |
| ENB | velocidade do motor B — precisa de pino PWM |
| OUT1, OUT2 | motor A |
| OUT3, OUT4 | motor B |
| 12V | positivo da bateria |
| GND | negativo da bateria e GND do Arduino |
| 5V | saída do regulador interno, ou entrada |

## A tabela de controle

| IN1 | IN2 | Motor A |
|---|---|---|
| HIGH | LOW | gira num sentido |
| LOW | HIGH | gira no outro |
| LOW | LOW | livre |
| HIGH | HIGH | travado |

E o `ENA` define a força:

```cpp
digitalWrite(IN1, HIGH);
digitalWrite(IN2, LOW);
analogWrite(ENA, 180);   // 0 a 255
```

## O jumper do 5V

Perto da entrada de alimentação existe um jumper pequeno. Ele liga o regulador
interno, que transforma a tensão da bateria em 5 V.

| Jumper | Situação |
|---|---|
| Colocado | alimentação de 7 a 12 V; o pino 5V vira **saída** |
| Retirado | alimentação acima de 12 V; o pino 5V vira **entrada** |

Ligar 5 V no pino com o jumper colocado queima o regulador. Na dúvida, deixe
como veio e alimente o Arduino pelo USB.

## A queda de tensão

O L298N consome cerca de 2 V do que passa por ele. Com quatro pilhas AA, o
motor recebe por volta de 4 V em vez de 6 V.

É a razão de o carrinho andar mais devagar do que se esperava.

## Alternativas

| Driver | Queda | Corrente | Observação |
|---|---|---|---|
| L298N | ~2 V | 2 A por canal | o mais comum, esquenta |
| TB6612FNG | ~0,1 V | 1,2 A por canal | muito mais eficiente, mesmo preço |
| DRV8833 | baixa | 1,5 A por canal | pequeno, bom para robôs leves |

Para um projeto novo, o TB6612FNG costuma ser a escolha melhor.

## Limites

| Grandeza | Valor |
|---|---|
| Tensão de entrada | 5 a 35 V |
| Corrente por canal | 2 A |
| Potência dissipada | 25 W |

Acima de 1 A contínuo o chip precisa de dissipador. O que vem soldado no módulo
dá conta de motores pequenos.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Motor não responde | GND não comum com o Arduino |
| Só liga e desliga | ENA em pino sem PWM |
| Placa esquenta demais | corrente acima do limite, ou motor travado |
| Regulador queimado | jumper do 5V errado |
| Motor fraco | queda de tensão somada a pilhas gastas |

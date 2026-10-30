# Motor de passo

Gira em passos discretos, não continuamente. Cada pulso move o eixo um ângulo
fixo e conhecido.

É o motor de impressora 3D, de scanner e de qualquer coisa que precise de
posição exata sem sensor de realimentação.

## Comparando com os outros motores

| | Motor DC | Servo | Motor de passo |
|---|---|---|---|
| Controle | liga e desliga | ângulo de 0 a 180 | passos contados |
| Sabe a posição | não | sim, internamente | sim, por contagem |
| Volta completa | sim | não | sim |
| Torque parado | nenhum | alto | alto |
| Precisão | nenhuma | média | alta |

## O 28BYJ-48 com driver ULN2003

É o conjunto que vem nos kits. Motor pequeno, 5 V, com driver em placa própria.

| Item | Valor |
|---|---|
| Tensão | 5 V |
| Passos por volta do motor | 32 |
| Redução interna | 1:64 |
| Passos por volta do eixo | 2048 |
| Corrente | 200 a 300 mA |

Dois mil e quarenta e oito passos por volta significa resolução de 0,18 grau.

## Ligação

| Driver ULN2003 | Para |
|---|---|
| IN1 | pino 8 |
| IN2 | pino 9 |
| IN3 | pino 10 |
| IN4 | pino 11 |
| VCC e GND | fonte de 5 V, com GND comum |

São quatro pinos, o que já é bastante. Em projeto com vários motores de passo,
os pinos acabam rápido.

## Código

A biblioteca `Stepper` já vem com a Arduino IDE.

```cpp
#include <Stepper.h>

#define PASSOS_POR_VOLTA 2048

// A ordem 8, 10, 9, 11 não é engano: é a sequência correta
// das bobinas para este motor.
Stepper motor(PASSOS_POR_VOLTA, 8, 10, 9, 11);

void setup() {
  motor.setSpeed(10);   // rotações por minuto
}

void loop() {
  motor.step(PASSOS_POR_VOLTA);    // uma volta completa
  delay(1000);
  motor.step(-PASSOS_POR_VOLTA);   // volta no sentido contrário
  delay(1000);
}
```

## A ordem das bobinas

O `8, 10, 9, 11` do exemplo parece erro de digitação, mas não é. A sequência de
acionamento das bobinas deste motor exige essa ordem.

Se o motor vibrar no lugar em vez de girar, a ordem dos pinos é o primeiro
suspeito.

## Ele consome mesmo parado

Diferente do motor DC, o motor de passo mantém corrente nas bobinas para
segurar a posição. Ele esquenta parado, e isso é normal.

Em projeto a bateria, isso pesa. Para economizar, desligue as bobinas quando
não precisar de torque.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Vibra no lugar | ordem dos pinos errada |
| Gira com força fraca | alimentação insuficiente |
| Perde passos | velocidade alta demais para a carga |
| Esquenta parado | normal — as bobinas seguram a posição |
| Gira pouco e trava | `setSpeed` acima do que o motor aguenta |

# Push-button

Botão de pressão momentâneo. Fecha o contato enquanto está apertado.

## O detalhe que confunde todo mundo

O botão de 4 pernas tem, na verdade, **dois pares já ligados por dentro**. As
pernas opostas duas a duas são o mesmo ponto elétrico.

```
1 ──┐        ┌── 2        1 e 3 já são ligados
    │  ┌──┐  │            2 e 4 já são ligados
    └──┤  ├──┘            o botão liga o par 1-3 ao par 2-4
3 ──┘  └──┘  └── 4
```

Se o botão parece estar sempre pressionado, ele está girado 90° na protoboard.
Gire-o.

## O pino flutuante

Um pino de entrada sem nada ligado **flutua**: capta ruído do ambiente e lê ora
`HIGH`, ora `LOW`, sem ninguém encostar. Todo botão precisa de um resistor que
defina o estado de repouso.

**Pull-down** (repouso em `LOW`, apertado vai para `HIGH`):

```
5V ──┤ botão ├──┬── pino
                │
              [10kΩ]
                │
               GND
```

**Pull-up interno** (repouso em `HIGH`, apertado vai para `LOW`) — dispensa o
resistor externo:

```cpp
pinMode(BOTAO, INPUT_PULLUP);
```

```
GND ──┤ botão ├──── pino
```

Atenção: com `INPUT_PULLUP` a lógica **inverte**. Apertado lê `LOW`.

## Código mínimo

```cpp
#define BOTAO 2
#define LED   8

void setup() {
  pinMode(BOTAO, INPUT);   // com pull-down externo de 10k
  pinMode(LED, OUTPUT);
}

void loop() {
  digitalWrite(LED, digitalRead(BOTAO));
}
```

## Bounce

O contato metálico do botão vibra por alguns milissegundos ao fechar. O Arduino
é rápido o bastante para ler isso como vários apertos. Se você quer contar
apertos, precisa tratar:

```cpp
if (digitalRead(BOTAO) == HIGH) {
  delay(50);                          // espera o contato assentar
  if (digitalRead(BOTAO) == HIGH) {
    // aqui é um aperto de verdade
  }
}
```

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Estado muda sozinho | falta o resistor de pull-down ou pull-up |
| Sempre lê apertado | botão girado 90° |
| Um aperto conta como vários | bounce sem tratamento |
| Lógica invertida | usou `INPUT_PULLUP` e não inverteu o teste |

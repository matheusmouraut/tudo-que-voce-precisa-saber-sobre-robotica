# Leitura analógica e PWM

## Leitura

```cpp
int valor = analogRead(A0);   // 0 a 1023
```

Pino analógico não precisa de `pinMode()` para leitura. O Arduino Uno tem seis:
A0 a A5.

## Escrita (PWM)

```cpp
analogWrite(9, 127);          // 0 a 255
```

Só funciona nos pinos com `~`: **3, 5, 6, 9, 10 e 11** no Uno.

Não é tensão analógica de verdade — é o pino ligando e desligando rápido, e o
que muda é a proporção do tempo ligado.

## As duas escalas não são iguais

```
analogRead()   →  0 .. 1023
analogWrite()  →  0 .. 255
```

Por isso existe o `map()`:

```cpp
int leitura = analogRead(A0);                 // 0..1023
int brilho  = map(leitura, 0, 1023, 0, 255);  // 0..255
analogWrite(9, brilho);
```

## `map()` na prática

```cpp
map(valor, de_min, de_max, para_min, para_max)
```

| Uso | Chamada |
|---|---|
| Leitura para PWM | `map(v, 0, 1023, 0, 255)` |
| Leitura para ângulo de servo | `map(v, 0, 1023, 0, 180)` |
| Leitura para porcentagem | `map(v, 0, 1023, 0, 100)` |
| Invertendo o sentido | `map(v, 0, 1023, 255, 0)` |

`map()` **não limita** o resultado. Se a entrada sair da faixa declarada, a
saída também sai. Para garantir os limites:

```cpp
int seguro = constrain(map(v, 0, 1023, 0, 180), 0, 180);
```

## Suavizando leituras

Sensores analógicos oscilam. Uma média simples resolve a maior parte dos casos:

```cpp
int lerMedia(int pino) {
  long soma = 0;
  for (int i = 0; i < 10; i++) {
    soma += analogRead(pino);
    delay(2);
  }
  return soma / 10;
}
```

## Cuidado com o temporizador

A função `tone()` usa o mesmo temporizador do PWM dos pinos **3 e 11**. Com o
buzzer tocando, `analogWrite()` nesses pinos não funciona corretamente. Se um
LED com fade parou de funcionar depois que o som entrou no projeto, é isso.

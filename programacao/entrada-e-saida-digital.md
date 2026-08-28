# Entrada e saída digital

Digital significa dois estados possíveis: `HIGH` (5 V) e `LOW` (0 V).

## Saída

```cpp
pinMode(LED, OUTPUT);
digitalWrite(LED, HIGH);   // 5 V no pino
digitalWrite(LED, LOW);    // 0 V no pino
```

O pino consegue fornecer 20 mA com segurança. Acima disso, precisa de um
transistor ou driver no meio.

## Entrada

```cpp
pinMode(BOTAO, INPUT);
int estado = digitalRead(BOTAO);   // HIGH ou LOW
```

Um pino de entrada **nunca pode ficar solto**. Sem um resistor definindo o
estado de repouso, ele capta ruído e alterna sozinho.

| Modo | Repouso | Apertado | Resistor externo |
|---|---|---|---|
| `INPUT` com pull-down | `LOW` | `HIGH` | 10 kΩ para GND |
| `INPUT_PULLUP` | `HIGH` | `LOW` | nenhum |

## Condições

```cpp
if (digitalRead(BOTAO) == HIGH) {
  digitalWrite(LED, HIGH);
} else {
  digitalWrite(LED, LOW);
}
```

Isso cabe em uma linha, já que `digitalRead()` devolve exatamente o que
`digitalWrite()` espera:

```cpp
digitalWrite(LED, digitalRead(BOTAO));
```

## Alternar com um botão

Acender enquanto aperta é fácil. Alternar a cada aperto exige detectar a
**transição**, não o estado:

```cpp
#define BOTAO 2
#define LED   8

bool ligado = false;
bool estadoAnterior = LOW;

void loop() {
  bool estadoAtual = digitalRead(BOTAO);

  // só age no momento em que muda de solto para apertado
  if (estadoAtual == HIGH && estadoAnterior == LOW) {
    ligado = !ligado;
    digitalWrite(LED, ligado);
    delay(50);              // trata o bounce do contato
  }

  estadoAnterior = estadoAtual;
}
```

Esse padrão — guardar o estado anterior e comparar — resolve a maior parte dos
problemas de "o botão dispara várias vezes".

# Estrutura de um sketch

Todo programa de Arduino tem duas funções obrigatórias. Só isso.

```cpp
void setup() {
  // roda UMA vez, quando a placa liga ou é resetada
}

void loop() {
  // roda infinitamente, do começo ao fim, de novo e de novo
}
```

## O que vai em cada uma

| `setup()` | `loop()` |
|---|---|
| `pinMode()` | leitura de sensores |
| `Serial.begin()` | decisões |
| `servo.attach()` | acionamento de saídas |
| posição inicial dos atuadores | |

Regra prática: **configuração** no `setup()`, **comportamento** no `loop()`.

## A anatomia completa

```cpp
/*
 * Comentário de cabeçalho: o que este sketch faz.
 */

#include <Servo.h>          // bibliotecas

#define LED 8               // pinagem e constantes
#define TEMPO 500

Servo servo;                // variáveis globais
int contador = 0;

void setup() {
  pinMode(LED, OUTPUT);
}

void loop() {
  digitalWrite(LED, HIGH);
  delay(TEMPO);
  digitalWrite(LED, LOW);
  delay(TEMPO);
}

void minhaFuncao() {        // funções próprias
  // ...
}
```

## Por que pinagem em `#define` no topo

```cpp
#define LED 8               // bom
digitalWrite(8, HIGH);      // ruim
```

Quando o fio muda de pino — e ele muda —, você altera uma linha em vez de
caçar o número oito espalhado por todo o código. E o nome diz o que aquilo é.

## `delay()` e o problema que ele cria

`delay()` **para o programa inteiro**. Nada é lido, nada responde.

```cpp
void loop() {
  digitalWrite(LED, HIGH);
  delay(5000);              // durante 5 segundos o botão não funciona
  digitalWrite(LED, LOW);
  delay(5000);
}
```

Para projetos que precisam fazer duas coisas ao mesmo tempo, usa-se `millis()`:

```cpp
unsigned long ultimaVez = 0;

void loop() {
  if (millis() - ultimaVez >= 1000) {
    ultimaVez = millis();
    // isto acontece a cada segundo, sem travar o resto
  }

  // aqui o botão continua sendo lido normalmente
}
```

Em aula, `delay()` é aceitável no começo. A partir do momento em que o projeto
tem sensor e atuador ao mesmo tempo, `millis()` deixa de ser opcional.

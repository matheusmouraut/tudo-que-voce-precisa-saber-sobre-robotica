# `millis()` e `delay()`

O `delay()` é o primeiro comando de tempo que todo mundo aprende, e o primeiro
que vira problema.

## O que o `delay()` faz

Para o programa inteiro.

```cpp
void loop() {
  digitalWrite(LED, HIGH);
  delay(5000);              // durante 5 segundos nada mais acontece
  digitalWrite(LED, LOW);
  delay(5000);
}
```

Nesses dez segundos o Arduino não lê sensor, não responde a botão, não faz
nada. Ele está parado esperando.

Para um LED piscando, tudo bem. Para um robô que precisa reagir, não.

## O que o `millis()` faz

Devolve quantos milissegundos se passaram desde que a placa ligou. Ele não
para nada — só informa a hora.

```cpp
unsigned long agora = millis();
```

## O padrão que substitui o `delay()`

```cpp
unsigned long ultimaVez = 0;
const unsigned long INTERVALO = 1000;

void loop() {
  if (millis() - ultimaVez >= INTERVALO) {
    ultimaVez = millis();

    // isto acontece a cada 1 segundo
    digitalWrite(LED, !digitalRead(LED));
  }

  // e aqui o botão continua sendo lido, sem interrupção
  if (digitalRead(BOTAO) == HIGH) {
    // responde na hora
  }
}
```

A ideia: em vez de esperar, o programa **verifica se já passou tempo
suficiente** e segue em frente.

## Duas coisas ao mesmo tempo

É aqui que o `millis()` mostra o valor. Dois LEDs piscando em ritmos
diferentes, no mesmo programa:

```cpp
unsigned long tempoA = 0;
unsigned long tempoB = 0;

void loop() {
  if (millis() - tempoA >= 500) {
    tempoA = millis();
    digitalWrite(LED_A, !digitalRead(LED_A));
  }

  if (millis() - tempoB >= 1300) {
    tempoB = millis();
    digitalWrite(LED_B, !digitalRead(LED_B));
  }
}
```

Com `delay()` isso seria impossível sem contas complicadas.

## Por que `unsigned long`

O `millis()` devolve um número que cresce sem parar. Em 49 dias ele passa de
quatro bilhões e volta a zero.

| Tipo | Limite | Tempo até estourar |
|---|---|---|
| `int` | 32 767 | 33 segundos |
| `long` | 2 bilhões | 24 dias |
| `unsigned long` | 4 bilhões | 49 dias |

Guardar `millis()` num `int` quebra o programa em menos de um minuto.

## O retorno a zero não é problema

A subtração `millis() - ultimaVez` continua funcionando mesmo quando o contador
volta a zero, por causa de como a aritmética sem sinal funciona.

Por isso o padrão é sempre **subtrair**, nunca comparar direto:

```cpp
if (millis() - ultimaVez >= INTERVALO)   // certo
if (millis() >= ultimaVez + INTERVALO)   // quebra a cada 49 dias
```

## Quando o `delay()` ainda serve

| Situação | Vale usar |
|---|---|
| Esperar um servo chegar na posição | sim |
| Esperar o eco de um sensor assentar | sim |
| Pausa curta de alguns milissegundos | sim |
| Controlar o ritmo do programa inteiro | não |
| Qualquer coisa acima de 100 ms com sensor ativo | não |

A regra prática: `delay()` curto, para o hardware assentar, tudo bem.
`delay()` longo, para marcar tempo, troque por `millis()`.

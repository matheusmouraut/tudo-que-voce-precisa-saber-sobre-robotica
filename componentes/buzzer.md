# Buzzer

Emissor sonoro. Existem dois tipos, e escolher o errado estraga a aula.

| Tipo | Como identificar | O que faz |
|---|---|---|
| **Ativo** | tem oscilador interno; costuma vir lacrado com adesivo | apita numa frequência fixa |
| **Passivo** | parte de baixo aberta, mostra a bobina | toca qualquer frequência |

**Para tocar notas, precisa ser o passivo.** O ativo só sabe apitar.

## Ligação

```
Pino digital ──── (+) do buzzer
GND ───────────── (−) do buzzer
```

O buzzer passivo geralmente não tem polaridade marcada e funciona nos dois
sentidos. O ativo tem, e o lado positivo vem indicado.

## Código mínimo

```cpp
#define BUZZER 11

void setup() {
  pinMode(BUZZER, OUTPUT);
}

void loop() {
  tone(BUZZER, 440);    // lá 440 Hz
  delay(500);
  noTone(BUZZER);
  delay(500);
}
```

## Notas musicais

| Nota | Frequência (Hz) |
|---|---|
| dó | 262 |
| ré | 294 |
| mi | 330 |
| fá | 349 |
| sol | 392 |
| lá | 440 |
| si | 494 |
| dó (oitava acima) | 523 |

Dobrar a frequência sobe uma oitava. Metade desce uma oitava.

## Detalhe importante

A função `tone()` usa um temporizador interno que também controla o PWM dos
pinos **3 e 11** no Arduino Uno. Enquanto o buzzer está tocando, o
`analogWrite()` nesses dois pinos não funciona direito.

Se o seu LED com fade parou de funcionar depois que você adicionou som, é isso.
Mude o LED para outro pino PWM.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Só faz um clique | buzzer ativo, precisa do passivo |
| Não para de tocar | falta `noTone()` |
| Som muito baixo | tensão insuficiente, ou buzzer sem caixa acústica |
| PWM de outro pino parou | conflito de temporizador com `tone()` |

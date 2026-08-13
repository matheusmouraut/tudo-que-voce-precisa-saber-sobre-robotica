# Potenciômetro

Resistor variável de três pernas. É a entrada analógica mais previsível que
existe — por isso é o melhor componente para ensinar `analogRead()`.

## As três pernas

| Perna | Função |
|---|---|
| Uma das pontas | 5 V |
| **Meio** | saída da leitura, vai para um pino analógico |
| Outra ponta | GND |

Inverter as duas pontas não estraga nada: só inverte o sentido de giro.

A do meio é sempre a leitura. Ligar a leitura numa ponta é o erro que faz o
valor pular direto de 0 para 1023.

## Ligação

```
        5V
         │
     ┌───┴───┐
     │  POT  │── meio ── A0
     └───┬───┘
        GND
```

## Código mínimo

```cpp
#define POT A0

void setup() {
  Serial.begin(9600);
}

void loop() {
  Serial.println(analogRead(POT));   // 0 a 1023
  delay(100);
}
```

## Convertendo a leitura

```cpp
int brilho = map(analogRead(POT), 0, 1023, 0, 255);    // para PWM
int angulo = map(analogRead(POT), 0, 1023, 0, 180);    // para servo
```

## Linear ou logarítmico

| Tipo | Marcação | Uso |
|---|---|---|
| Linear | B10K | controle geral, é o que se usa em robótica |
| Logarítmico | A10K | volume de áudio |

Para projetos educacionais, sempre linear.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Valor pula de 0 para 1023 sem meio-termo | leitura ligada numa ponta, não no meio |
| Não chega em 0 nem em 1023 | pontas não estão em 5 V e GND de verdade |
| Leitura tremida no meio do curso | potenciômetro sujo ou desgastado |
| Sentido de giro invertido | inverta as duas pernas das pontas |

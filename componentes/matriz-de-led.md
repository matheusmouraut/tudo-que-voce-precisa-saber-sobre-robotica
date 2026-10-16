# Matriz de LED 8x8 com MAX7219

Sessenta e quatro LEDs em oito linhas e oito colunas. O chip MAX7219 controla
todos eles usando apenas três pinos do Arduino.

## Por que o chip é necessário

Sessenta e quatro LEDs ligados direto precisariam de 64 pinos. O Arduino Uno
tem 13.

O MAX7219 resolve isso acendendo uma linha de cada vez, muito rápido. O olho
não percebe e enxerga a imagem inteira acesa.

## Ligação

| Pino do módulo | Para |
|---|---|
| VCC | 5 V |
| GND | GND |
| DIN | pino 11 |
| CS | pino 10 |
| CLK | pino 13 |

Os módulos podem ser ligados em cadeia: o DOUT de um vai no DIN do próximo.
Quatro módulos em fila formam um painel de rolagem de texto.

## Código

Com a biblioteca `LedControl`:

```cpp
#include <LedControl.h>

// (DIN, CLK, CS, quantidade de módulos)
LedControl matriz = LedControl(11, 13, 10, 1);

void setup() {
  matriz.shutdown(0, false);   // tira do modo de descanso
  matriz.setIntensity(0, 8);   // brilho de 0 a 15
  matriz.clearDisplay(0);
}

void loop() {
  // Acende a diagonal
  for (int i = 0; i < 8; i++) {
    matriz.setLed(0, i, i, true);
    delay(200);
  }
  delay(1000);
  matriz.clearDisplay(0);
}
```

| Comando | O que faz |
|---|---|
| `setLed(modulo, linha, coluna, ligado)` | acende um LED |
| `setRow(modulo, linha, bytes)` | acende uma linha inteira |
| `setIntensity(modulo, 0 a 15)` | brilho |
| `clearDisplay(modulo)` | apaga tudo |

## Desenhando

Cada linha é um byte: oito bits, oito LEDs.

```cpp
byte carinha[8] = {
  B00111100,
  B01000010,
  B10100101,
  B10000001,
  B10100101,
  B10011001,
  B01000010,
  B00111100
};

for (int i = 0; i < 8; i++) {
  matriz.setRow(0, i, carinha[i]);
}
```

Escrever o desenho assim, em binário, deixa a figura visível no próprio código.
É uma das atividades que mais engajam em sala.

## Brilho e consumo

Com todos os LEDs acesos no brilho máximo, o módulo passa de 300 mA. Alimentar
pelo pino de 5 V do Arduino, nesse caso, derruba a placa.

Para texto e figuras simples, o brilho 8 é suficiente e consome bem menos.

## Aplicações

| Projeto | O que faz |
|---|---|
| Painel de texto rolante | avisos no laboratório |
| Expressão do robô | olhos e boca que mudam |
| Jogo da cobrinha | com dois potenciômetros |
| Relógio | com quatro módulos em cadeia |
| Nível sonoro | barras que sobem com o som |

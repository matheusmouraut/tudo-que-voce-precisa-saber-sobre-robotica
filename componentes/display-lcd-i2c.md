# Display LCD 16x2 com I2C

Dezesseis colunas, duas linhas. O display mais usado em projeto didático.

O módulo I2C soldado atrás reduz os dezesseis pinos do LCD para quatro fios.

## Ligação

| Pino | Para |
|---|---|
| VCC | 5 V |
| GND | GND |
| SDA | A4 (no Arduino Uno) |
| SCL | A5 (no Arduino Uno) |

No Uno, SDA e SCL são fixos. Em outras placas mudam: no Mega são 20 e 21, no
ESP32 costumam ser 21 e 22.

## Endereço

| Valor | Frequência |
|---|---|
| `0x27` | a maioria dos módulos |
| `0x3F` | alguns módulos |

Tela acesa e vazia quase sempre é endereço errado. Troque um pelo outro.

Para descobrir com certeza, use um sketch de varredura I2C — ele imprime no
Monitor Serial os endereços que responderam.

## Comandos

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Texto");
}
```

| Comando | O que faz |
|---|---|
| `lcd.init()` | prepara o display |
| `lcd.backlight()` / `noBacklight()` | luz de fundo |
| `lcd.setCursor(coluna, linha)` | posiciona o cursor |
| `lcd.print(x)` | escreve |
| `lcd.clear()` | apaga a tela |
| `lcd.createChar(n, bytes)` | cria um caractere próprio |

As duas contagens começam em zero: `setCursor(0, 1)` é o início da segunda
linha.

## O contraste

Há um parafuso azul atrás do módulo. Vem desregulado de fábrica com frequência.

| Sintoma | Ação |
|---|---|
| Tela toda escura | girar para um lado |
| Tela toda clara | girar para o outro |
| Só quadrados aparecem | ajustar até o texto surgir |

Ajuste o contraste antes de procurar erro no código.

## O lixo na tela

O display escreve por cima, não apaga. Se o valor cai de 100 para 99, o zero
antigo fica e a tela mostra 990.

Duas saídas: escrever espaços no fim do `print`, ou chamar `lcd.clear()`. A
primeira é melhor — o `clear()` faz a tela piscar a cada atualização.

## Acentos

O display não mostra acentos. Escreva sem eles.

Para caracteres próprios, o `createChar()` permite desenhar até oito símbolos
de 5 por 8 pixels — útil para barras de progresso e ícones.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Tela acesa e vazia | endereço errado |
| Tela escura ou com quadrados | contraste |
| Erro ao compilar | biblioteca não instalada |
| Nada funciona | SDA e SCL trocados |
| Funciona na bancada, falha no robô | fios de I2C longos demais |

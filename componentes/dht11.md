# Sensor de temperatura e umidade DHT11

Mede temperatura e umidade do ar e entrega os dois valores já prontos, em um
único fio de dados.

## Especificações

| Grandeza | Faixa | Precisão |
|---|---|---|
| Temperatura | 0 a 50 °C | ±2 °C |
| Umidade | 20 a 90 % | ±5 % |
| Leituras por segundo | 1 | — |

O DHT22 é o irmão mais preciso: mede de −40 a 80 °C com ±0,5 °C, e custa mais.

## Ligação

| Pino | Para |
|---|---|
| VCC | 5 V |
| DATA | qualquer pino digital |
| GND | GND |

O sensor avulso precisa de um resistor de 10 kΩ entre VCC e DATA. Os módulos
em placa já trazem esse resistor soldado.

## Código

Precisa da biblioteca `DHT sensor library`, da Adafruit.

```cpp
#include <DHT.h>

#define PINO_DHT 2
#define TIPO_DHT DHT11

DHT dht(PINO_DHT, TIPO_DHT);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  float temperatura = dht.readTemperature();
  float umidade = dht.readHumidity();

  if (isnan(temperatura) || isnan(umidade)) {
    Serial.println("Falha na leitura");
    return;
  }

  Serial.print(temperatura);
  Serial.print(" C   ");
  Serial.print(umidade);
  Serial.println(" %");

  delay(2000);
}
```

## Uma leitura a cada dois segundos

O sensor é lento. Pedir leitura mais rápido que isso devolve valor repetido ou
erro.

O `delay(2000)` não é exagero: é o mínimo.

## O `isnan`

Quando a leitura falha, o sensor devolve `NaN` — "não é um número". Usar esse
valor numa conta estraga todo o resto.

A verificação com `isnan()` deve estar em todo código que usa o DHT.

## Aplicações

| Projeto | O que faz |
|---|---|
| Estação meteorológica | mostra temperatura e umidade no display |
| Estufa automatizada | liga a ventilação acima de um limite |
| Monitor de laboratório | registra as condições ao longo do dia |
| Sensor de conforto | avisa quando o ar está seco demais |

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Leitura sempre `NaN` | fio de dados no pino errado, ou falta o resistor |
| Valores repetidos | leitura pedida rápido demais |
| Erro ao compilar | biblioteca não instalada |
| Temperatura alta demais | sensor perto de algo que esquenta |
| Umidade travada em 99 % | sensor molhado, precisa secar |

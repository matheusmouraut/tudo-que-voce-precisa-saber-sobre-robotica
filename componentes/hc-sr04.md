# Sensor ultrassônico HC-SR04

Mede distância por tempo de voo: emite um pulso ultrassônico, espera o eco
voltar e cronometra.

## Especificações

| Item | Valor |
|---|---|
| Tensão | 5 V |
| Corrente | ~15 mA |
| Alcance | 2 cm a 4 m |
| Precisão | ±3 mm em condições boas |
| Ângulo de detecção | ~15° |
| Frequência | 40 kHz |

## Os quatro pinos

| Pino | Função |
|---|---|
| VCC | 5 V |
| Trig | você envia o pulso de disparo |
| Echo | ele devolve o pulso de resposta |
| GND | terra |

Trocar Trig e Echo é o erro mais comum, e o sintoma é distância sempre 0.
Mnemônico: **Trig é você que fala, Echo é ele que responde**.

## Como o tempo vira distância

```
distância = (tempo × velocidade_do_som) / 2
```

Divide por 2 porque o som percorreu o caminho de ida **e** de volta.

Com o tempo em microssegundos e o som a ~343 m/s (20 °C), a conta vira:

```
distância_cm = tempo_us / 58
```

## Código mínimo

```cpp
#define TRIG 9
#define ECHO 10

void setup() {
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  long duracao = pulseIn(ECHO, HIGH, 25000);
  long cm = duracao / 58;

  Serial.println(cm);
  delay(200);
}
```

O terceiro parâmetro do `pulseIn()` é o timeout. Sem ele, o programa congela
quando nenhum eco volta.

## O que o sensor não enxerga

Isso não é defeito — é física, e rende uma das melhores discussões da aula:

| Situação | Por quê |
|---|---|
| Pano, espuma, cortina | o material absorve o ultrassom |
| Superfície muito inclinada | o eco reflete para o lado e não volta |
| Objeto muito pequeno e distante | o eco fica fraco demais |
| Objeto a menos de 2 cm | o eco volta antes do sensor terminar de emitir |

## Efeito da temperatura

A velocidade do som muda com a temperatura. O fator 58 vale para ~20 °C. Numa
sala a 30 °C o erro chega a cerca de 2%. Para uso educacional, ignorar é
aceitável — mas é um ótimo desafio avançado corrigir.

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Sempre 0 | Trig e Echo trocados |
| Sempre o valor máximo | nenhum eco válido; alvo absorvente ou inclinado |
| Leituras pulando muito | eco de parede lateral, ou sensor ainda em movimento |
| Programa congela | `pulseIn()` sem timeout |
| Bom de perto, ruim de longe | acima de ~3 m o eco enfraquece |

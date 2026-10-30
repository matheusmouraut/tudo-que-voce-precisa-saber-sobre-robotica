# Ruído e aterramento

Projeto que funciona na bancada e falha quando o motor liga. Sensor que lê
certo sozinho e enlouquece no robô montado. Quase sempre é um destes dois
problemas.

## O GND comum

Toda fonte de alimentação do circuito precisa ter o negativo ligado ao GND do
Arduino.

```
Pilhas (−) ──┬── GND da ponte H
             └── GND do Arduino      ← este fio
```

Sem ele, os dois lados não compartilham referência de tensão. O sinal que o
pino manda como "5 V" não significa nada para o outro lado, porque "zero" é
outro ponto.

O sintoma engana: o circuito fica naquele estado de "às vezes funciona", e
ninguém suspeita de um fio que parece dispensável.

É o erro número um em projeto com motor.

## Ruído de motor

O motor é uma bobina. Ao ligar, desligar e inverter, ele devolve picos de
tensão para o circuito. Esses picos atravessam a alimentação e chegam nos
sensores.

| Sintoma | Causa provável |
|---|---|
| Arduino reinicia quando o motor parte | queda de tensão no pico de corrente |
| Leitura do sensor pula com o motor ligado | ruído na linha de alimentação |
| Servo treme quando o carrinho anda | os dois acima juntos |

## O que resolve

**Alimentação separada.** Motores numa fonte, eletrônica em outra, com GND
comum. É a solução mais eficaz.

**Capacitor de desacoplamento.** Um capacitor de 100 nF entre VCC e GND, o mais
perto possível do componente, filtra o ruído de alta frequência. Em módulos de
sensor vale a pena.

**Capacitor no motor.** Um de 100 nF entre os terminais do motor reduz o ruído
na origem.

**Fios curtos e juntos.** Fio comprido vira antena. O fio de sinal e o de GND
devem correr lado a lado.

**Separar o chicote.** Fios de motor longe de fios de sensor. Quando precisam
se cruzar, que seja em ângulo reto.

## Comprimento dos fios

| Sinal | Comprimento razoável |
|---|---|
| I2C | até cerca de 1 m |
| Analógico | o mais curto possível |
| Digital | alguns metros |
| Alimentação de motor | curto, com fio grosso |

I2C instável no robô montado, que funcionava na bancada, costuma ser fio longo
demais.

## Queda de tensão no fio

Fio fino e longo tem resistência. Com corrente alta, sobra menos tensão na
ponta.

Para motores, use fio mais grosso e o mais curto possível. Um carrinho que anda
devagar com pilhas novas pode estar perdendo tensão no próprio chicote.

## Diagnóstico

Quando algo funciona sozinho e falha montado, teste nesta ordem:

1. O GND está comum entre todas as fontes?
2. Desligando os motores, o sensor volta a ler certo?
3. Com fonte separada, o problema some?
4. Encurtando os fios do sensor, melhora?

Quatro perguntas resolvem a maioria dos casos.

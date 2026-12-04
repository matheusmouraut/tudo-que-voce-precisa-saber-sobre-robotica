# micro:bit

Placa pensada para ensino. Vem com sensores e display embutidos, então é
possível programar algo que funciona sem montar circuito nenhum.

## O que já vem na placa

| Recurso | Detalhe |
|---|---|
| Matriz de LED | 5 por 5, vermelha |
| Botões | A e B |
| Acelerômetro | detecta movimento e inclinação |
| Bússola | magnetômetro |
| Sensor de temperatura | do próprio chip |
| Sensor de luz | usando a matriz de LED |
| Bluetooth | BLE |
| Rádio | comunicação entre micro:bits |
| Microfone e alto-falante | na versão 2 |

A versão 2 ainda tem um botão sensível ao toque no logo.

## Formas de programar

| Ambiente | Para quem |
|---|---|
| MakeCode (blocos) | primeiro contato, crianças |
| MakeCode (JavaScript) | transição para texto |
| Python Editor | quem já programa |
| Arduino IDE | quem vem do Arduino |

O MakeCode roda no navegador, tem simulador embutido e não exige instalação.
Para uma oficina de uma tarde, é imbatível.

## Enviando o programa

A placa aparece como um pendrive. O programa é um arquivo `.hex` que você
arrasta para dentro. Não tem botão de upload, não tem driver, não tem porta
errada.

É a parte que mais economiza tempo numa turma grande.

## Primeiro programa em Python

```python
from microbit import *

while True:
    if button_a.was_pressed():
        display.show(Image.HAPPY)
    if button_b.was_pressed():
        display.show(Image.SAD)
    sleep(100)
```

## O rádio entre placas

Duas micro:bits conversam sem configuração nenhuma:

```python
from microbit import *
import radio

radio.on()
radio.config(group=1)

while True:
    if button_a.was_pressed():
        radio.send('oi')

    mensagem = radio.receive()
    if mensagem:
        display.scroll(mensagem)
```

Projeto de duas placas trocando mensagem é possível no primeiro dia de aula —
algo que com Arduino exigiria módulos extras.

## Os pinos

| Pino | Uso |
|---|---|
| 0, 1, 2 | grandes, com furo para jacaré, analógicos |
| 3, 4, 6, 7, 9, 10 | compartilhados com a matriz de LED |
| 5, 11 | compartilhados com os botões |
| 3V, GND | alimentação |

Os três pinos grandes aceitam garra jacaré, o que dispensa solda e protoboard
nas primeiras atividades.

**Os pinos são 3 V.** Sensor de 5 V exige conversor.

## Quando escolher micro:bit

| Situação | Por quê |
|---|---|
| Turma do fundamental | blocos e sensores prontos |
| Oficina de poucas horas | nada para instalar |
| Foco em lógica, não em circuito | já funciona sozinha |
| Muitos alunos e pouco kit | a placa é o projeto |

## Quando ela não basta

| Situação | Por quê |
|---|---|
| Ensinar eletrônica | quase não se monta circuito |
| Motores e cargas | precisa de placa de expansão |
| Projeto com muitos pinos | só três são de uso livre |
| Memória para programa grande | menos que o ESP32 |

Na trilha do HUB, micro:bit é a porta de entrada do fundamental, e Arduino o
passo seguinte.

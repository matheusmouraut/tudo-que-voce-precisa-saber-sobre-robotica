# Módulo Bluetooth HC-05

Faz o Arduino conversar com um celular ou computador sem fio. Do ponto de vista
do código, é exatamente igual à comunicação serial pelo cabo.

## Ligação

| Pino do módulo | Para |
|---|---|
| VCC | 5 V |
| GND | GND |
| TX | pino RX do Arduino |
| RX | pino TX do Arduino, **através de um divisor de tensão** |

**TX vai no RX e RX vai no TX.** Ligar direto, nome com nome, não funciona.

## O divisor de tensão no RX

O módulo alimenta em 5 V, mas o pino RX dele trabalha em **3,3 V**. Mandar 5 V
direto danifica a entrada com o tempo.

```
Arduino TX ──[1kΩ]──┬── RX do módulo
                     │
                   [2kΩ]
                     │
                    GND
```

Muito projeto funciona sem isso por um tempo e depois falha sem explicação.

## Não use os pinos 0 e 1

Os pinos 0 e 1 do Arduino Uno são os da serial do USB. Com o módulo ligado
neles, não dá para enviar código nem usar o Monitor Serial.

Use a biblioteca `SoftwareSerial` em outros dois pinos:

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bluetooth(10, 11);   // RX, TX

void setup() {
  Serial.begin(9600);
  bluetooth.begin(9600);
}

void loop() {
  if (bluetooth.available()) {
    char comando = bluetooth.read();
    Serial.println(comando);
  }
}
```

Assim o Monitor Serial continua livre para depuração.

## Conectando pela primeira vez

1. Alimente o módulo — o LED pisca rápido
2. No celular, procure dispositivos Bluetooth
3. Pareie com `HC-05`
4. A senha de fábrica é `1234` ou `0000`
5. Abra um aplicativo de terminal Bluetooth e conecte

Depois de conectado, o LED passa a piscar devagar.

## HC-05 e HC-06

| | HC-05 | HC-06 |
|---|---|---|
| Função | mestre ou escravo | só escravo |
| Pode iniciar conexão | sim | não |
| Botão de modo AT | sim | não |
| Preço | um pouco maior | menor |

Para controlar um robô pelo celular, o HC-06 basta. O HC-05 é necessário
quando dois Arduinos precisam conversar entre si.

## Comandos AT

Segurando o botão do módulo ao ligar, ele entra em modo de configuração, em
38400 baud. Nesse modo dá para mudar nome, senha e velocidade.

| Comando | O que faz |
|---|---|
| `AT` | responde `OK` se está no modo certo |
| `AT+NAME=RoboHub` | muda o nome que aparece no celular |
| `AT+PSWD=4321` | muda a senha |
| `AT+UART=9600,0,0` | muda a velocidade |

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Não aparece no celular | módulo sem alimentação |
| Pareia mas não recebe nada | TX e RX ligados direto, sem cruzar |
| Caracteres estranhos | velocidade diferente nos dois lados |
| Não consegue enviar código ao Arduino | módulo nos pinos 0 e 1 |
| Funciona e depois para | RX sem divisor, entrada danificada |

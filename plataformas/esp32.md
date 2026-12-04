# ESP32

Microcontrolador com Wi-Fi e Bluetooth integrados, processador de 240 MHz e
preço parecido com o de um Arduino Uno.

É o passo seguinte quando o projeto precisa de conexão.

## Especificações

| Item | Valor |
|---|---|
| Processador | dois núcleos de 240 MHz |
| RAM | 520 KB |
| Memória de programa | 4 MB |
| Wi-Fi | 802.11 b/g/n |
| Bluetooth | clássico e BLE |
| Pinos | 34 de uso geral |
| Entradas analógicas | 18, de 12 bits |
| Tensão dos pinos | 3,3 V |

## A diferença que mais pega

**Os pinos são 3,3 V.** Sensor de 5 V ligado direto pode danificar a entrada.

E a leitura analógica vai de 0 a **4095**, não de 0 a 1023:

```cpp
int leitura = analogRead(34);        // 0 a 4095
int porcento = map(leitura, 0, 4095, 0, 100);
```

Copiar código de Arduino sem ajustar esse número dá leitura errada.

## Pinos com restrição

Nem todos os 34 pinos servem para tudo:

| Pinos | Restrição |
|---|---|
| 34 a 39 | só entrada, sem resistor interno |
| 6 a 11 | usados pela memória, não usar |
| 0, 2, 12, 15 | afetam a inicialização |
| 32 a 39 | entradas analógicas que funcionam com Wi-Fi ligado |

As entradas analógicas de 0 a 19 param de funcionar quando o Wi-Fi está ativo.
É uma pegadinha conhecida.

## Preparando a Arduino IDE

1. **Arquivo → Preferências**
2. Em "URLs adicionais", cole:
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
3. **Ferramentas → Placa → Gerenciador de placas**
4. Procure por `esp32` e instale
5. Escolha a placa, normalmente `ESP32 Dev Module`

## Conectando no Wi-Fi

```cpp
#include <WiFi.h>

const char* rede = "NomeDaRede";
const char* senha = "senha";

void setup() {
  Serial.begin(115200);
  WiFi.begin(rede, senha);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.print("Conectado. IP: ");
  Serial.println(WiFi.localIP());
}

void loop() {
}
```

O endereço que aparece é o do ESP32 na rede. Com ele dá para abrir uma página
servida pela própria placa.

## PWM

O ESP32 não usa `analogWrite()`. O controle é por canal:

```cpp
ledcSetup(0, 5000, 8);      // canal 0, 5 kHz, resolução de 8 bits
ledcAttachPin(18, 0);       // liga o pino 18 ao canal 0
ledcWrite(0, 128);          // valor de 0 a 255
```

Em versões mais novas do núcleo, `analogWrite()` passou a existir por
compatibilidade, mas o controle por canal continua sendo o caminho certo.

## O que ele permite que o Uno não permite

| Projeto | Por quê |
|---|---|
| Página web servida pela placa | Wi-Fi integrado |
| Enviar dados para a nuvem | Wi-Fi |
| Controle pelo celular sem módulo extra | Bluetooth integrado |
| Processar som ou imagem simples | processador e RAM |
| Várias tarefas em paralelo | dois núcleos |

## O que o Uno faz melhor

| Situação | Por quê |
|---|---|
| Aprender eletrônica | pinos de 5 V perdoam engano |
| Aula com iniciantes | menos armadilhas de pino |
| Shields prontos | ecossistema maior |
| Depuração simples | menos camadas entre código e hardware |

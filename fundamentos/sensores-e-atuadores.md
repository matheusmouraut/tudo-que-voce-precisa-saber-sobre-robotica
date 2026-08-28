# Sensores e atuadores

Duas categorias que dividem quase tudo o que se liga a um microcontrolador.

| | Sensor | Atuador |
|---|---|---|
| O que faz | transforma grandeza física em sinal elétrico | transforma sinal elétrico em ação física |
| Direção | mundo → placa | placa → mundo |
| Comandos | `digitalRead`, `analogRead` | `digitalWrite`, `analogWrite`, `tone` |
| Exemplos | botão, LDR, ultrassônico, DHT11 | LED, buzzer, servo, motor, relé |

## O ciclo

Todo projeto de robótica, do mais simples ao mais complexo, é o mesmo ciclo:

```
sensor  →  decisão  →  atuador
 (ler)     (comparar)    (agir)
```

Uma luminária automática: LDR, `if`, LED.
Um robô autônomo: ultrassônico, máquina de estados, motores.

A diferença entre os dois está na complexidade da decisão, não na estrutura.

## Tipos de saída de sensor

| Tipo | O que entrega | Como ler |
|---|---|---|
| Digital | ligado ou desligado | `digitalRead()` |
| Analógico | valor de 0 a 1023 | `analogRead()` |
| Pulso | largura proporcional à medida | `pulseIn()` |
| Serial | texto ou bytes | `Serial.read()` |
| I2C / SPI | dados por protocolo | biblioteca própria |

Um mesmo fenômeno pode ser medido pelos cinco. Presença, por exemplo: um botão
(digital), um LDR (analógico), um ultrassônico (pulso) ou um módulo de câmera
(serial).

## Calibração

Todo sensor analógico precisa ser calibrado no local de uso. Não existe valor
universal, porque a leitura depende do componente, do circuito e do ambiente.

O procedimento é sempre o mesmo:

1. Ler com o Monitor Serial aberto
2. Anotar o valor em cada situação extrema
3. Escolher o limiar entre eles
4. Repetir se o ambiente mudar

Pular esse passo é a causa mais comum de projeto que funciona na bancada e
falha na apresentação.

## Histerese

Quando a leitura fica exatamente no limiar, ela oscila e a saída fica piscando.

A solução é usar dois limiares, um para ligar e outro para desligar:

```cpp
if (valor < 300) ligado = true;
if (valor > 400) ligado = false;
```

Aparece em termostato, boia de caixa d'água e praticamente todo controle
automático.

## Todo sensor tem erro

| Fonte do erro | Exemplo |
|---|---|
| Precisão do componente | DHT11 erra ±2 °C |
| Condição ambiente | temperatura altera a velocidade do som |
| Material do alvo | tecido absorve ultrassom |
| Ruído elétrico | motor ligado perto do fio do sensor |
| Montagem | sensor na altura errada |

Comparar a medida do sensor com um instrumento conhecido — uma trena, um
termômetro — é um exercício que ensina mais que qualquer explicação.

## Atuadores e corrente

A regra que se repete em todo projeto:

| Atuador | Consumo | Vai direto no pino |
|---|---|---|
| LED com resistor | 15 mA | sim |
| Buzzer | 30 mA | sim |
| Servo pequeno | 100 a 250 mA | só um, sem carga |
| Motor DC | 200 a 500 mA | nunca |
| Relé | 70 mA na bobina | módulo sim, relé puro não |

Acima de 20 mA, precisa de driver, transistor ou módulo com alimentação
própria.

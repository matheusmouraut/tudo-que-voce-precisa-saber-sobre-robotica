# LDR (sensor de luz)

Resistor dependente de luz. A resistência dele cai quando recebe luz.

| Condição | Resistência aproximada |
|---|---|
| Escuro total | 1 MΩ ou mais |
| Ambiente iluminado | 5 a 20 kΩ |
| Luz forte direta | menos de 1 kΩ |

Não tem polaridade.

## Ligação

Sozinho o LDR não produz tensão — ele precisa de um divisor:

```
5V ──[ LDR ]──┬── A0
              │
            [10kΩ]
              │
             GND
```

Nessa configuração, **mais luz = leitura maior**. Invertendo LDR e resistor, a
lógica também inverte.

## Código mínimo

```cpp
#define LDR A0

void setup() {
  Serial.begin(9600);
}

void loop() {
  Serial.println(analogRead(LDR));
  delay(200);
}
```

## Calibração é obrigatória

Não existe "valor certo" universal. A leitura depende do LDR, do resistor, da
iluminação da sala e até da posição da janela. O procedimento:

1. Rode o sketch de leitura com o Monitor Serial aberto
2. Anote a leitura com a luz normal do ambiente
3. Anote com a mão cobrindo o sensor
4. O limiar fica entre os dois

Um limiar que funciona de manhã pode falhar à tarde. Isso não é defeito — é uma
das melhores discussões que a aula rende.

## Histerese

Quando a luz fica bem no limiar, a leitura oscila e a saída fica piscando. A
solução é usar dois limiares diferentes:

```cpp
if (luz < 300) ligado = true;    // acende quando fica bem escuro
if (luz > 400) ligado = false;   // só apaga quando fica bem claro
```

## O que costuma dar errado

| Sintoma | Causa |
|---|---|
| Sempre lê perto de 1023 ou de 0 | divisor montado errado |
| Saída piscando no limiar | falta histerese |
| Funciona de manhã e falha à tarde | limiar calibrado para outra condição de luz |
| Leitura muda quando a mão chega perto | sombra da própria mão, e não defeito |

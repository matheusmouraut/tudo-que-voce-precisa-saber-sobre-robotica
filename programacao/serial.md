# Comunicação serial

A serial é a janela para dentro do Arduino. Sem ela, depurar é adivinhação.

## Abrindo

```cpp
void setup() {
  Serial.begin(9600);   // 9600 bits por segundo
}
```

O número precisa ser **o mesmo** no código e no Monitor Serial. Se aparecerem
caracteres estranhos na tela, é isso.

## Enviando

```cpp
Serial.print("Distancia: ");    // sem quebra de linha
Serial.print(valor);
Serial.println(" cm");          // com quebra de linha
```

## Depurando com serial

O padrão que resolve quase todo problema de sensor:

```cpp
void loop() {
  int leitura = analogRead(A0);

  Serial.print("Leitura: ");
  Serial.print(leitura);
  Serial.print("  |  Limiar: ");
  Serial.print(LIMIAR);
  Serial.print("  |  Saida: ");
  Serial.println(leitura < LIMIAR ? "LIGADA" : "desligada");

  delay(200);
}
```

Mostrar a leitura, o critério e a decisão na mesma linha transforma "não está
funcionando" em "ah, o limiar está errado".

## Enviando dados para outro programa

Para que um visualizador, um script ou uma planilha leia os dados, use um
formato simples e constante — uma linha por medida, valores separados por
vírgula:

```cpp
Serial.print(angulo);
Serial.print(",");
Serial.println(distancia);
```

Saída:

```
15,120
16,118
17,45
```

Esse formato é lido por praticamente qualquer coisa, sem biblioteca nenhuma.

## Recebendo comandos

```cpp
void loop() {
  if (Serial.available() > 0) {
    char comando = Serial.read();

    if (comando == 'a') digitalWrite(LED, HIGH);
    if (comando == 'd') digitalWrite(LED, LOW);
  }
}
```

## Uma porta, um programa

O Monitor Serial da IDE e qualquer outro programa (navegador, Processing,
Python) **não podem** usar a porta ao mesmo tempo. Feche o Monitor antes de
conectar por outro caminho — é o motivo nº 1 de "não conecta".

## Velocidades comuns

| Baud | Quando usar |
|---|---|
| 9600 | padrão para aula, suficiente para texto |
| 115200 | muitos dados por segundo, como varredura de radar |

Velocidade maior não é sempre melhor: cabo ruim ou longo aumenta erro de
transmissão.

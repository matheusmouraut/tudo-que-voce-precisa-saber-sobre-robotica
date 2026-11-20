# Sensor infravermelho refletivo TCRT5000

Um LED infravermelho e um fototransistor lado a lado, num corpo só. Aponta para
uma superfície e mede quanta luz voltou.

É o sensor do seguidor de linha e do contador de voltas.

## Como funciona

| Superfície | Luz refletida | Leitura |
|---|---|---|
| Branca, fosca | muita | valor baixo |
| Preta, fosca | pouca | valor alto |
| Espelhada | depende do ângulo | imprevisível |

A direção da leitura muda de módulo para módulo. Meça antes de assumir.

## Ligação

| Pino do módulo | Para |
|---|---|
| VCC | 5 V |
| GND | GND |
| A0 | pino analógico (leitura de 0 a 1023) |
| D0 | pino digital (0 ou 1, conforme o potenciômetro da placa) |

A saída analógica dá mais informação e deixa o limiar no código, onde é fácil
ajustar. A digital depende de uma chave de fenda.

## Distância de trabalho

| Altura do chão | Resultado |
|---|---|
| Menos de 2 mm | raspa e suja a lente |
| 3 a 8 mm | faixa ideal |
| Acima de 10 mm | a diferença entre claro e escuro some |

Se branco e preto derem leituras parecidas, ajuste a altura antes de qualquer
outra coisa.

## Calibrar é obrigatório

O limiar depende do sensor, da altura, do papel, da fita e da iluminação.
Mudou de sala, mede de novo.

1. Monitor Serial aberto
2. Passar sobre o branco e anotar
3. Passar sobre o preto e anotar
4. Escolher um número no meio

## Luz ambiente

O infravermelho reduz a interferência, mas não elimina. Sol direto e lâmpada
incandescente próxima ainda atrapalham.

Papel brilhante reflete o teto e confunde o sensor. Use fosco.

## Quantos sensores usar

| Quantidade | O que dá para fazer |
|---|---|
| 1 | detectar presença, contar voltas |
| 2 | seguir linha com correção simples |
| 3 | seguir linha com centro definido |
| 5 ou mais | seguir linha em alta velocidade, com controle proporcional |

Dois sensores bastam para uma pista de aula com curvas abertas.

## Outros usos

| Aplicação | Como |
|---|---|
| Contador de voltas | marca preta na roda |
| Detector de borda de mesa | aponta para baixo na quina |
| Encoder simples | disco preto e branco no eixo |
| Fim de curso sem contato | superfície refletiva no ponto de parada |

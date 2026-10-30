# Motores e transmissão

Escolher o motor errado é o erro mais caro de um projeto mecânico: descobre-se
tarde, quando tudo já está montado.

## Os três tipos

| | Motor DC | Servo | Motor de passo |
|---|---|---|---|
| Controle | liga e desliga | ângulo | passos contados |
| Sabe onde está | não | sim | sim, por contagem |
| Volta completa | sim | não | sim |
| Torque parado | nenhum | alto | alto |
| Precisão | nenhuma | média | alta |
| Custo | baixo | baixo | médio |
| Usar para | rodas, hélices | braço, direção | posicionamento preciso |

## Torque e velocidade

Todo motor troca um pelo outro. A caixa de redução é quem faz essa troca:

```
redução 1:48  →  48 vezes mais força, 48 vezes mais devagar
```

| O projeto precisa | Redução |
|---|---|
| Velocidade | baixa, 1:20 |
| Equilíbrio para carrinho | 1:48 |
| Força para subir rampa | alta, 1:120 |

## Calculando o torque necessário

Para um carrinho:

```
torque = (peso total × raio da roda) ÷ número de rodas motrizes
```

Um carrinho de 500 g com rodas de 65 mm precisa de cerca de 0,8 kgf·cm por roda
para andar em piso plano. Em rampa, bem mais.

O motor amarelo de kit entrega por volta de 1,5 kgf·cm — folga confortável.

## Tipos de transmissão

| Tipo | Vantagem | Desvantagem |
|---|---|---|
| Direta | simples, sem perda | sem ajuste de velocidade |
| Engrenagens | troca torque por velocidade | folga entre dentes, ruído |
| Correia | silenciosa, absorve choque | escorrega, estica |
| Corrente | não escorrega | pesada, precisa de lubrificação |
| Parafuso sem-fim | redução enorme num estágio | não gira ao contrário |

O parafuso sem-fim tem uma propriedade útil: a carga não consegue girar o motor
de volta. Serve para elevador e braço que precisa segurar peso parado.

## A folga entre dentes

Engrenagem tem folga. Ao inverter o sentido, o motor gira um pouco antes de a
saída se mover.

Em impressão 3D isso é pior, porque o dente sai com imprecisão. Para projeto
que precisa de posição exata, prefira correia ou acione sempre no mesmo
sentido.

## Rodas

| Diâmetro | Efeito |
|---|---|
| Pequena | mais força, menos velocidade |
| Grande | mais velocidade, menos força, passa melhor por obstáculo |

O material da superfície importa tanto quanto o diâmetro. Roda de plástico
duro patina; com anel de borracha ou TPU, agarra.

## Configurações de chassi

| Configuração | Como vira | Observação |
|---|---|---|
| Duas rodas e uma roda boba | diferença de velocidade | a mais comum, simples |
| Quatro rodas motrizes | diferença entre os lados | mais tração, patina na curva |
| Esteira | diferença entre os lados | passa por terreno irregular |
| Direção tipo carro | roda da frente gira | realista, mas não gira no lugar |

Para robô de aula, duas rodas motrizes e uma roda boba resolve quase tudo e é
o que permite girar no próprio eixo.

## Centro de massa

Bateria é a peça mais pesada. Posicione-a entre as rodas motrizes e o mais
baixo possível.

Bateria alta e atrás faz o carrinho empinar na partida e perder tração.

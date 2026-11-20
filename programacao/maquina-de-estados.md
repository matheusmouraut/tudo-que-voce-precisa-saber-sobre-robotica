# Máquina de estados

Forma de organizar um programa em que o comportamento depende do que o sistema
está fazendo no momento, e não apenas da leitura atual.

## O problema que ela resolve

Um robô que segue linha funciona com `if` simples: olha, decide, age, esquece.

Um robô que desvia de obstáculo não. Desviar tem etapas — parar, olhar para um
lado, olhar para o outro, escolher, virar — e cada etapa leva tempo.

Sem estados, isso vira `if` dentro de `if` dentro de `if`, e fica impossível de
ler.

## Os elementos

| Elemento | O que é |
|---|---|
| Estado | o que o sistema está fazendo agora |
| Transição | o que faz ele mudar de estado |
| Ação | o que ele executa em cada estado |

## Exemplo: um semáforo

| Estado | Ação | Vai para | Quando |
|---|---|---|---|
| Verde | acende verde | Amarelo | passam 10 s |
| Amarelo | acende amarelo | Vermelho | passam 3 s |
| Vermelho | acende vermelho | Verde | passam 10 s |

```
Verde ──▶ Amarelo ──▶ Vermelho ──┐
  ▲                              │
  └──────────────────────────────┘
```

## No código

```cpp
#define VERDE    0
#define AMARELO  1
#define VERMELHO 2

int estado = VERDE;
unsigned long entrouNoEstado = 0;

void loop() {
  unsigned long agora = millis();

  switch (estado) {

    case VERDE:
      acender(LED_VERDE);
      if (agora - entrouNoEstado >= 10000) {
        estado = AMARELO;
        entrouNoEstado = agora;
      }
      break;

    case AMARELO:
      acender(LED_AMARELO);
      if (agora - entrouNoEstado >= 3000) {
        estado = VERMELHO;
        entrouNoEstado = agora;
      }
      break;

    case VERMELHO:
      acender(LED_VERMELHO);
      if (agora - entrouNoEstado >= 10000) {
        estado = VERDE;
        entrouNoEstado = agora;
      }
      break;
  }

  // Fora do switch, o programa continua livre para fazer outras coisas:
  // ler o botão de pedestre, por exemplo.
}
```

Repare: nenhum `delay()`. O `loop()` roda milhares de vezes por segundo e o
programa continua respondendo.

## Desenhe antes de programar

A parte mais importante acontece no papel: liste os estados, liste o que faz
mudar de um para outro, desenhe as setas.

Um diagrama de quatro caixas evita um código de duzentas linhas emaranhado.

## Onde isso aparece

| Sistema | Estados |
|---|---|
| Máquina de lavar | enchendo, lavando, enxaguando, centrifugando |
| Catraca | travada, liberada |
| Robô autônomo | andando, parado, olhando, virando |
| Elevador | parado, subindo, descendo, portas abertas |
| Videogame | menu, jogando, pausado, fim |

É o mesmo conceito que estrutura controladores industriais, protocolos de rede
e interfaces de usuário.

## Quando não precisa

Sistema com uma decisão só e ação imediata não precisa de estados. Um sensor de
presença que acende uma luz é um `if`.

Máquina de estados entra quando o comportamento tem **etapas que levam tempo**
ou quando a resposta depende do que veio antes.

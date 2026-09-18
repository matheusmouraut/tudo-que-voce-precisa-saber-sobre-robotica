# Processing

Ambiente de programação voltado para gráficos: desenho, animação e visualização
de dados. Roda no computador, não na placa.

É o par natural do Arduino quando o projeto precisa mostrar alguma coisa numa
tela — um gráfico de temperatura, um radar, um painel de instrumentos.

## Por que ele se parece com o Arduino IDE

Porque veio antes. A IDE do Arduino foi construída a partir do Processing, e as
duas mantêm a mesma estrutura:

| Arduino | Processing | Quando roda |
|---|---|---|
| `setup()` | `setup()` | uma vez, no início |
| `loop()` | `draw()` | repetidamente |

Quem sabe usar um, se vira no outro.

## Instalando

[processing.org/download](https://processing.org/download)

O arquivo vem compactado e não precisa de instalação: descompacte numa pasta e
abra o executável.

## Regra das pastas

O arquivo principal é `.pde` e precisa estar dentro de uma pasta **com o mesmo
nome**:

```
sonar/
└── sonar.pde
```

Se os nomes não baterem, o Processing pergunta se você quer mover o arquivo
para uma pasta nova. Arquivos extras que o programa usa — fontes, imagens,
sons — ficam nessa mesma pasta.

## Comandos básicos de desenho

| Comando | O que faz |
|---|---|
| `size(largura, altura)` | define o tamanho da janela |
| `background(r, g, b)` | pinta o fundo |
| `fill(r, g, b)` | cor de preenchimento |
| `stroke(r, g, b)` | cor da linha |
| `strokeWeight(n)` | espessura da linha |
| `line(x1, y1, x2, y2)` | desenha uma linha |
| `rect(x, y, largura, altura)` | desenha um retângulo |
| `ellipse(x, y, largura, altura)` | desenha uma elipse |
| `arc(x, y, l, a, início, fim)` | desenha um arco |
| `text("texto", x, y)` | escreve na tela |

As cores usam três números de 0 a 255: vermelho, verde e azul.

## O sistema de coordenadas

A origem fica no **canto superior esquerdo**, e o eixo Y cresce para **baixo**.

```
(0,0) ─────────────▶ X
  │
  │      ● (100, 80)
  │
  ▼
  Y
```

É diferente do plano cartesiano da matemática, e essa é a primeira coisa que
confunde quem está começando.

Para mudar a origem de lugar, use `translate()`:

```java
translate(width/2, height);   // origem passa para o meio da base da tela
```

## Lendo dados do Arduino

```java
import processing.serial.*;

Serial porta;

void setup() {
  size(800, 600);
  porta = new Serial(this, "COM4", 9600);
  porta.bufferUntil('.');
}

void serialEvent(Serial porta) {
  String dados = porta.readStringUntil('.');
  // separa e converte os números aqui
}
```

Três pontos importantes:

**A velocidade precisa ser a mesma** declarada no `Serial.begin()` do Arduino.

**O nome da porta** aparece na Arduino IDE, em Ferramentas → Porta. O atalho
`Serial.list()[0]` usa a primeira porta encontrada, que nem sempre é a certa.

**Uma porta, um programa.** Se o Monitor Serial da Arduino IDE estiver aberto,
o Processing não consegue abrir a porta e mostra `Port busy`.

## Combinando com o Arduino

O padrão que funciona: o Arduino envia texto simples, com marcas de separação
combinadas entre os dois lados.

```cpp
Serial.print(angulo);
Serial.print(",");
Serial.print(distancia);
Serial.print(".");
```

Resultado no cabo:

```
45,30.46,29.47,31.
```

A vírgula separa os dois números, o ponto marca o fim de uma leitura. Do outro
lado, o Processing usa essas mesmas marcas para separar os valores.

Formato simples é melhor que formato esperto: qualquer programa consegue ler, e
dá para conferir a olho no Monitor Serial.

# Estruturas de controle

São os comandos que decidem o que o programa faz e quantas vezes faz.

## `if` — decidir

```cpp
if (distancia < 20) {
  parar();
} else {
  andar();
}
```

Com mais de duas saídas, encadeia:

```cpp
if (luz < 300) {
  // escuro
} else if (luz < 700) {
  // meia-luz
} else {
  // claro
}
```

A ordem importa: o programa testa de cima para baixo e para no primeiro que der
certo.

## Comparações

| Símbolo | Significado |
|---|---|
| `==` | igual |
| `!=` | diferente |
| `>` `<` | maior, menor |
| `>=` `<=` | maior ou igual, menor ou igual |

**`==` é comparação, `=` é atribuição.** Escrever `if (x = 5)` não compara:
coloca 5 dentro de `x` e o teste sempre dá verdadeiro. É o erro clássico.

## Operadores lógicos

| Símbolo | Significado | Verdadeiro quando |
|---|---|---|
| `&&` | e | os dois lados são verdade |
| `\|\|` | ou | pelo menos um é verdade |
| `!` | não | inverte |

```cpp
if (botaoApertado && !portaAberta) {
  // só entra se o botão está apertado E a porta não está aberta
}
```

## `for` — repetir um número conhecido de vezes

```cpp
for (int i = 0; i < 10; i++) {
//       ↑        ↑      ↑
//    começa    até    passo
  Serial.println(i);
}
```

Imprime de 0 a 9. Para contar ao contrário:

```cpp
for (int i = 10; i > 0; i--) {
```

E para ir de dois em dois, `i += 2`.

## `while` — repetir enquanto algo for verdade

```cpp
while (digitalRead(BOTAO) == LOW) {
  // fica preso aqui até alguém apertar
}
```

**Cuidado:** se a condição nunca mudar, o programa trava. `while` sem saída é
uma das causas mais comuns de Arduino que "parou do nada".

## `switch` — muitos casos do mesmo valor

```cpp
switch (comando) {
  case 'f':
    frente();
    break;
  case 't':
    tras();
    break;
  default:
    parar();
}
```

Mais legível que oito `else if` encadeados. O `break` é obrigatório: sem ele, a
execução continua no caso seguinte.

## `break` e `continue`

| Comando | O que faz |
|---|---|
| `break` | sai do laço na hora |
| `continue` | pula para a próxima volta |

```cpp
for (int i = 0; i < 100; i++) {
  if (distancia() < 10) break;   // achou obstáculo, para de procurar
}
```

## Funções

Quando um trecho se repete, ele vira função:

```cpp
void frente() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  analogWrite(ENA, 180);
}
```

E passa a ser chamado pelo nome. O código do `loop()` fica legível:

```cpp
void loop() {
  frente();
  delay(1000);
  parar();
}
```

Função que devolve valor declara o tipo no lugar do `void`:

```cpp
int somar(int a, int b) {
  return a + b;
}
```

## O erro de escopo

Variável criada dentro de um bloco só existe ali dentro:

```cpp
void loop() {
  if (true) {
    int x = 5;
  }
  Serial.println(x);   // erro: x não existe mais aqui
}
```

A mensagem do compilador é `'x' was not declared in this scope`.

# Relé

Interruptor acionado eletricamente. Um sinal fraco do Arduino fecha um contato
que suporta corrente e tensão muito maiores.

É o componente que liga uma lâmpada de 127 V a partir de um pino de 5 V.

## Como funciona

Dentro há uma bobina e um contato mecânico. Quando a bobina recebe corrente,
cria um campo magnético que puxa o contato e fecha o circuito.

Os dois lados são **eletricamente isolados**: o Arduino não tem contato com a
tensão que está sendo chaveada.

## Os três terminais de saída

| Terminal | Nome | O que é |
|---|---|---|
| COM | comum | o terminal central |
| NO | normalmente aberto | fechado só quando o relé é acionado |
| NC | normalmente fechado | aberto só quando o relé é acionado |

Para ligar uma carga quando o Arduino manda, use COM e NO.

## Ligação do módulo

| Pino | Para |
|---|---|
| VCC | 5 V |
| GND | GND |
| IN | qualquer pino digital |

```cpp
#define PINO_RELE 7

void setup() {
  pinMode(PINO_RELE, OUTPUT);
}

void loop() {
  digitalWrite(PINO_RELE, HIGH);
  delay(2000);
  digitalWrite(PINO_RELE, LOW);
  delay(2000);
}
```

## A lógica invertida

A maioria dos módulos é acionada em nível **baixo**: `LOW` liga, `HIGH`
desliga. É o contrário do que parece.

Se o relé vier ligado assim que o Arduino inicia, inverta a lógica no código.

## Segurança

**Tensão de rede exige cuidado real.** Até aqui, todo o material do curso
trabalha em 5 V, onde não há risco de choque. Com relé e rede elétrica, há.

| Regra | Por quê |
|---|---|
| Nunca mexer com o circuito energizado | choque |
| Isolar todos os terminais de alta tensão | contato acidental |
| Caixa fechada, nunca na protoboard aberta | fio solto na rede é perigoso |
| Conferir a corrente da carga antes | relé queima e pode pegar fogo |
| Trabalho de rede sempre com supervisão | não é atividade para aluno sozinho |

Em atividade escolar, prefira chavear cargas de baixa tensão: lâmpada de 12 V,
fita de LED, bomba d'água pequena.

## Limites

| Grandeza | Valor típico do módulo de kit |
|---|---|
| Tensão de controle | 5 V |
| Corrente da bobina | 70 mA |
| Contato | 10 A em 250 V ou 10 A em 30 V |

Os 70 mA da bobina já são mais do que um pino entrega, e por isso o módulo tem
transistor próprio. Relé sem módulo precisa de transistor e diodo.

## Quando não usar relé

| Situação | Melhor opção |
|---|---|
| Controlar brilho ou velocidade | transistor ou ponte H com PWM |
| Chavear muitas vezes por segundo | transistor ou relé de estado sólido |
| Espaço muito pequeno | MOSFET |

O relé tem peça mecânica: faz barulho, desgasta e é lento para chaveamento
rápido.

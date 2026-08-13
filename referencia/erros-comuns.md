# Erros comuns

Organizado por sintoma, porque é assim que o problema aparece.

## Nada acontece

| Sintoma | Causa provável | Solução |
|---|---|---|
| Placa não acende | cabo USB só de carga | troque o cabo |
| Nenhuma porta na IDE | driver CH340 ausente (placa clone) | instale o driver |
| `avrdude: stk500_getsync()` | placa ou porta errada | confira Ferramentas → Placa e → Porta |
| Upload trava | porta ocupada por outro programa | feche o Monitor Serial e o outro programa |
| Código sobe mas nada funciona | GND não está comum | leve o GND do Arduino à trilha `−` |

## Comportamento errático

| Sintoma | Causa provável | Solução |
|---|---|---|
| Entrada muda de estado sozinha | pino flutuando | resistor de pull-down, ou `INPUT_PULLUP` |
| Placa reinicia sozinha | pico de corrente de motor ou servo | fonte externa com GND comum |
| Um aperto conta como vários | bounce do contato | trate com delay ou comparando com o estado anterior |
| Leitura analógica tremendo | ruído normal do sensor | média de várias leituras |
| Saída piscando no limiar | leitura oscilando na fronteira | histerese: dois limiares diferentes |

## Componente específico

| Sintoma | Causa provável | Solução |
|---|---|---|
| LED não acende | polaridade invertida | perna longa para o resistor |
| LED queimou na hora | ligado sem resistor | sempre 220 Ω |
| Servo tremendo | alimentação insuficiente | fonte externa |
| Servo faz "tec" | ângulo além do curso | limite entre 10° e 170° |
| HC-SR04 sempre 0 | Trig e Echo trocados | Trig é você que fala |
| Buzzer só faz clique | buzzer ativo em vez de passivo | troque o componente |
| Potenciômetro pula 0 → 1023 | leitura ligada numa ponta | use a perna do meio |

## Código

| Sintoma | Causa provável | Solução |
|---|---|---|
| Serial com caracteres estranhos | baud rate diferente | iguale código e Monitor |
| Programa congela | `pulseIn()` sem timeout | adicione o terceiro parâmetro |
| Sensor não responde durante a espera | `delay()` travando tudo | use `millis()` |
| PWM parou de funcionar | conflito com `tone()` ou `Servo.h` | mude para outro pino PWM |
| Valor estourando a faixa | `map()` não limita | use `constrain()` junto |

## O erro que ninguém confessa

Fio no pino errado por uma casa. Antes de qualquer diagnóstico elaborado,
confira a montagem fio por fio, contando os furos com o dedo.

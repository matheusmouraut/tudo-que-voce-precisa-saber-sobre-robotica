# Checklist de montagem

Antes de energizar qualquer circuito, cinco minutos aqui economizam meia hora
de diagnóstico.

## Antes de ligar o USB

- [ ] GND do Arduino está na trilha negativa da protoboard
- [ ] Toda fonte externa tem o negativo ligado ao mesmo GND
- [ ] Todo LED tem resistor
- [ ] Componentes polarizados estão no sentido certo
- [ ] Nenhuma perna de componente encosta na perna de outro
- [ ] Nenhum fio está uma casa deslocado
- [ ] Motor ou servo com carga não está no 5 V do Arduino

## Polaridade

| Componente | Como identificar |
|---|---|
| LED | perna longa é o positivo |
| Capacitor eletrolítico | faixa clara marca o negativo |
| Motor DC | não tem; inverter só muda o sentido |
| Módulos em placa | sempre marcado VCC e GND |
| Bateria | marcado no suporte |

LED invertido não acende e não queima. Capacitor invertido estufa e pode
estourar.

## Conferindo a protoboard

As colunas de cinco furos da área central são ligadas na vertical. O canal do
meio separa os dois lados.

As trilhas das bordas são ligadas na horizontal, ao longo da placa inteira.

| Erro | Consequência |
|---|---|
| Dois componentes na mesma coluna sem querer | curto |
| Achar que a linha inteira é ligada | circuito não fecha |
| Perna mal encaixada | contato intermitente |

Contato intermitente é o pior tipo de erro: funciona, para, volta, e ninguém
confia mais em nada.

## Depois de energizar

- [ ] Nenhum componente esquentando
- [ ] Nenhum cheiro de queimado
- [ ] O LED de alimentação da placa acendeu
- [ ] A porta apareceu na Arduino IDE

Qualquer componente quente demais para encostar: desligue na hora e confira a
montagem.

## Antes de culpar o código

Nesta ordem:

1. Conferir fio por fio contra a lista de ligações, contando os furos
2. Abrir o Monitor Serial e ver se o sensor está lendo
3. Testar o componente sozinho, com um código mínimo
4. Trocar o componente por outro
5. Só então olhar a lógica do programa

A maior parte dos problemas morre no passo 1.

## Diagnóstico por etapas

Nunca monte tudo de uma vez num projeto novo.

```
componente A sozinho  →  funciona?
componente B sozinho  →  funciona?
A e B juntos          →  se falhar, o problema está na junção
```

Com quatro componentes montados de uma vez, há quinze combinações possíveis de
erro. Um de cada vez reduz para uma.

## Antes da aula

- [ ] Todos os códigos rodados numa bancada de teste
- [ ] Componentes separados em saquinho por bancada
- [ ] Pilhas conferidas
- [ ] Uma bancada montada e funcionando, de reserva
- [ ] Peças 3D impressas

A bancada de reserva é o que salva o aluno que trava sem solução: ele migra,
continua a aula e você diagnostica depois.

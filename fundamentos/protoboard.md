# Como funciona a protoboard

A protoboard é uma placa cheia de furos com molas metálicas por dentro que
conectam alguns furos entre si. Entender **quais** é metade dos erros de
montagem resolvidos.

## As duas regiões

**Trilhas de alimentação** (as bordas, marcadas com `+` e `−`): ligadas na
horizontal, ao longo de toda a placa.

**Área central**: ligada na **vertical**, em grupos de cinco furos. O canal do
meio separa os dois lados: `a-b-c-d-e` de um lado, `f-g-h-i-j` do outro, e eles
**não** se conectam.

```
+  ─────────────────────────────
−  ─────────────────────────────
   │││││ │││││ │││││
   abcde                          ← cada coluna de 5 é um nó
   ═════════════════════════      ← canal central: separa
   fghij
   │││││ │││││ │││││
−  ─────────────────────────────
+  ─────────────────────────────
```

## O canal do meio existe por um motivo

Circuitos integrados (como o L293D ou um 555) são montados **a cavalo** sobre o
canal. Assim cada perna do chip fica num nó independente. Se não houvesse o
canal, todas as pernas de um lado estariam curto-circuitadas.

## Erros mais comuns

| Erro | O que acontece |
|---|---|
| Dois componentes na mesma coluna sem querer | curto ou comportamento estranho |
| Achar que a linha `a-j` toda é conectada | o circuito simplesmente não fecha |
| Esquecer de levar o GND do Arduino para a trilha `−` | nada funciona, e não é óbvio por quê |
| Perna do componente mal encaixada | contato intermitente, o pior tipo de erro |

## Verificando com multímetro

No modo continuidade, o multímetro apita quando dois pontos estão conectados.
Encostar as pontas em dois furos da mesma coluna e ouvir o apito é a forma mais
rápida de convencer alguém de como a placa funciona.

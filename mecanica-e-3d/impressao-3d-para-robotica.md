# Impressão 3D para robótica

A impressora resolve o que o kit não traz: suporte de sensor, chassi, berço de
servo, caixa de projeto.

## Parâmetros para peça de robótica

| Parâmetro | Valor | Por quê |
|---|---|---|
| Altura de camada | 0,2 mm | equilíbrio entre tempo e acabamento |
| Preenchimento | 15 a 20 % | suficiente para peça que não sofre esforço |
| Perímetros | 3 | resistência vem mais das paredes que do preenchimento |
| Suporte | evitar | projete a peça para não precisar |
| Material | PLA | fácil de imprimir, rígido o bastante |

Para peça que sofre esforço — braço, engrenagem, suporte de motor —, suba o
preenchimento para 40 % e os perímetros para 4.

## Materiais

| Material | Vantagem | Desvantagem |
|---|---|---|
| PLA | fácil, rígido, barato | amolece a 60 °C, quebradiço |
| PETG | resistente, aguenta calor | exige ajuste fino |
| ABS | aguenta calor | cheiro forte, empena, exige câmara fechada |
| TPU | flexível | imprime devagar |

Para robótica educacional, PLA resolve quase tudo. TPU entra para pneus e
amortecedores.

## Folga para encaixe

Peça impressa não sai na medida exata. Projete com folga:

| Encaixe | Folga |
|---|---|
| Furo para parafuso M3 | 3,4 mm |
| Eixo que precisa girar | 0,4 mm de folga no diâmetro |
| Peça que encaixa por pressão | 0,1 a 0,2 mm |
| Encaixe deslizante | 0,3 mm |

Furo de 3 mm para parafuso M3 sai apertado. Sempre acrescente.

## Orientação na mesa

A peça é mais fraca **entre as camadas**. Oriente de forma que o esforço fique
no sentido das camadas, não perpendicular a elas.

Um suporte em L impresso em pé quebra no canto. Deitado, aguanta muito mais.

## Dimensões de componentes comuns

| Componente | Dimensões | Fixação |
|---|---|---|
| Servo SG90 | 22,8 × 12,2 × 22,5 mm | furos a 27,8 mm entre centros |
| HC-SR04 | 45 × 20 × 15 mm | transdutores de 16 mm, 26 mm entre centros |
| Arduino Uno | 68,6 × 53,4 mm | 4 furos, padrão conhecido |
| Motor amarelo com redução | 70 × 22 × 18 mm | 2 furos M3 |
| Ponte H L298N | 43 × 43 mm | furos a 37 mm |
| Suporte 4 pilhas AA | 58 × 58 × 15 mm | fita dupla face |

## Tempo de impressão

| Peça | Tempo aproximado |
|---|---|
| Suporte de sensor | 20 a 30 min |
| Base de servo | 1 h a 1 h 30 |
| Chassi de carrinho | 2 a 4 h |
| Caixa de projeto | 3 a 5 h |

**Imprima na véspera.** Começar no dia da aula não dá certo.

## Segurança

| Regra | Por quê |
|---|---|
| Não encostar no bico nem na mesa | 200 °C e 60 °C |
| Não deixar imprimindo sozinha fora do horário | risco de incêndio |
| Remover a peça com a mesa fria | evita quebrar e queimar |
| Ambiente ventilado | partículas finas |

## Onde buscar modelos prontos

Repositórios públicos de modelos 3D têm chassis, suportes e caixas prontos para
os componentes mais comuns. Antes de desenhar do zero, vale procurar.

Confira a licença antes de usar em material publicado.

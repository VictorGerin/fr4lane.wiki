Com `--layers 2` não há planos internos. Os sinais continuam em F.Cu (horizontais) e B.Cu (verticais), como na de 4 camadas, e a alimentação vira uma grade de cobre desenhada pelo placement:

- um trilho de VDD acima e um de GND abaixo de cada fileira (F.Cu, 0,8 mm). As células já têm a parte ligada ao VDD em cima (PMOS, resistores de pull-up) e a ligada ao GND embaixo (NMOS, emissores);
- troncos verticais de 1 mm na B.Cu dos dois lados da lógica, ligados aos trilhos por vias e aos pinos VDD/GND dos conectores;
- o roteador liga cada pad de alimentação ao trilho mais próximo, negociando espaço junto com os sinais;
- a verificação (passo 5/6) confere de verdade a conectividade de VDD e GND, já que não há plano para supor.

Os canais entre fileiras ficam 2,5 mm mais largos para caber os trilhos, e a família pode pedir mais folga entre componentes (`"part_gap_2layer"` no `library.json`; a CMOS usa 1,0 mm, porque no SOT-23 o pino da fonte do PMOS fica do lado oposto ao trilho de VDD). A placa sai uns 10 a 25 % maior que a de 4 camadas.

| | 4 camadas | 2 camadas |
|---|---|---|
| `counter4`, RTL | 169 x 117 mm | 177 x 135 mm |
| `demo_top`, RTL, sem floorplan | 204 x 356 mm | 215 x 383 mm |

Os trilhos de 0,8 mm levam cerca de 2 A em cobre de 1 oz, folga suficiente para as placas deste tamanho. Para projetos com muitas centenas de portas RTL (5 mA por porta com saída em 0), vale conferir a corrente total.

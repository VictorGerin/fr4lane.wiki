A verificação de cada rodada (o [cellcheck](Bibliotecas-de-células#verificações-automáticas-da-biblioteca)) simula as montagens das células com **chaves ideais**: o transistor vira uma chave e toda saída tem o mesmo atraso. Isso prova que as ligações e a função de cada `.sp` estão certas, mas não diz nada sobre tempo, níveis de tensão ou corridas internas. O `pcbflow-cellsim` fecha essa lacuna: simula cada célula no **ngspice**, como circuito de verdade, com o modelo SPICE do transistor e nos cantos de pior caso da família.

Hoje só a família RTL (BC548 + resistores) tem modelos SPICE. Os netlists, os vetores de teste e os gráficos de cada célula ficam no repositório, em [`docs/cellsim/rtl`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/rtl), para qualquer pessoa repetir a simulação sem o pcbflow.

## Como rodar

```sh
# Windows (MSYS2): pacman -S mingw-w64-ucrt-x86_64-ngspice     Debian/Ubuntu: sudo apt install ngspice
pcbflow-cellsim --lib rtl                               # todas as células, nos 4 cantos
pcbflow-cellsim --lib rtl --cells DFF NAND2             # só algumas
pcbflow-cellsim --lib rtl --export docs/cellsim/rtl     # também grava netlists, gráficos e README
```

O relatório sai em `build/cellsim/<família>/report.md`. O ngspice é procurado no PATH, na instalação do MSYS2 ou em `PCBFLOW_NGSPICE`.

## O que é simulado

| Tipo de célula | Teste |
|---|---|
| Combinacional | Todas as combinações de entrada. Confere o nível da saída e o que a porta seguinte entende dele, e mede o atraso. |
| Flip-flop | Uma sequência de dados nas bordas do clock e o clear assíncrono. Mede clock → Q, o menor período que funciona, o hold e o setup. |
| Latch | Transparente com o enable ligado e travado com ele desligado. Mede D → Q. |

Duas escolhas tornam o teste mais duro que o uso normal:

- **As entradas chegam no nível de pior caso:** o alto é o `voh_min` da família (1,5 V) e o baixo é 2 Vce(sat) (0,4 V), não 5 V e 0 V.
- **Cada saída leva o fan-out máximo:** o `max_fanout` da célula, limitado ao que o [drive em pior caso](Bibliotecas-de-células#fan-out-drive-em-pior-caso-variantes-e-buffers) aguenta, em cargas de referência (`INV.A`).

### Modelo e cantos

O modelo do BC548B é o da biblioteca `standard.bjt` do LTspice (Gummel-Poon, `mfg=Fairchild`), em `pcbflow/lib/rtl/spice/BC548B.lib`. Ele é da faixa B (β = 250). A família é dimensionada com β mínimo de 110, para aceitar qualquer BC548, e os cantos trocam o β:

| Canto | VDD | Temperatura | Resistores | β | Para quê |
|---|---:|---:|---|---:|---|
| típico | 5,00 V | 27 °C | nominais | 250 | referência |
| lento | 4,75 V | 0 °C | +5 % | 110 | atrasos maiores |
| rápido | 5,25 V | 70 °C | −5 % | 450 | saturação mais funda (o transistor demora mais para desligar) |
| quente | 4,75 V | 70 °C | +5 % | 110 | Vbe baixo: menor margem do nível 0 |

Os cantos ficam em `"spice"` no `library.json` da família: VDD, temperatura, escala dos resistores (`pull_up` para os ligados ao VDD, `base` para os outros) e parâmetros do modelo.

## Resultados da família RTL

As 12 células passam nos 4 cantos.

| Célula | Atraso (típico) | Atraso (pior canto) |
|---|---:|---:|
| INV, NOR2, NOR3 | 237 ns | 303 ns (lento) |
| NAND2 | 347 ns | 465 ns (lento) |
| TBUF | 323 ns | 462 ns (lento) |
| BUF | 402 ns | 473 ns (lento) |
| AND2, AND2_X2 | 547 ns | 699 ns (lento) |
| DLAT (D → Q) | 616 ns | 680 ns (lento) |

| Flip-flop | clock → Q | Menor período | Hold | Setup |
|---|---|---|---|---|
| DFF e DFFR | 510 a 681 ns | 2 µs (500 kHz) | até 300 a 500 ns (lento) | < 10 ns |

A tabela completa, por canto, está em [resultados.md](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/rtl/resultados.md).

**O que a simulação mostrou:**

- **O DFFR tinha um nó que, para o SPICE, era outro.** O reset (`R`) e o reset invertido (`r`) diferiam só na caixa. Para o pcbflow são nós diferentes, e as placas estavam certas. Mas o SPICE não diferencia maiúsculas, e num simulador o inversor do reset ficava com a entrada ligada na saída. O nó virou `rn`, e a biblioteca agora recusa nós que só diferem na caixa.
- **O NAND2 tem pouca margem no canto lento.** Com as duas entradas em 1,5 V, β = 110 e 0 °C, os dois NPN empilhados não saturam bem e o 0 da saída fica em 0,59 V. A porta seguinte ainda entende 0 (a carga fica em 4,74 V), então é um aviso, não uma falha.
- **O hold do DFF é menor que o clock → Q.** O hold chega a 500 ns no canto lento, e o clock → Q mínimo é de 510 ns. Um flip-flop ligado direto em outro funciona, mas a folga é pequena. A diferença de chegada do clock entre os flip-flops (por exemplo, por buffers diferentes em placas diferentes de uma pilha) não pode passar de umas centenas de ns.
- **Um circuito RTL desse tipo roda na casa das centenas de kHz.** Cada célula sozinha aguenta um clock de 500 kHz, e uma ALU com dezenas de portas em série fica mais lenta. É bem acima do que o computador do Ben Eater usa (de alguns Hz a alguns kHz).

## Reproduzir uma célula

Cada `<CÉLULA>.cir` em [`docs/cellsim/rtl`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/rtl) é um netlist do ngspice completo: o modelo do transistor, os subcircuitos da célula e das cargas, as fontes com os vetores de teste e as medidas. O cabeçalho explica cada vetor e o valor esperado da medida:

```
* vetores de teste (medida: valor esperado):
*   0-20 µs  A=0 B=0  ->  s_Y_0: Y=1
*   20-40 µs  A=0 B=1  ->  s_Y_1: Y=1
*   40-60 µs  A=1 B=0  ->  s_Y_2: Y=1
*   60-80 µs  A=1 B=1  ->  s_Y_3: Y=0
```

```sh
ngspice -b NAND2.cir      # imprime as medidas (s_Y_0 = 3.1, ...) e grava NAND2.dat com as formas de onda
```

Os netlists publicados são o teste funcional no canto típico. Os outros cantos e as varreduras de período, hold e setup saem do `pcbflow-cellsim`.

## Formas de onda (canto típico)

Saídas em vermelho, com as faixas de 0 (≤ 0,5 V) e 1 (≥ 1,5 V) tracejadas.

### DFF

![DFF](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/DFF.png)

### DFFR (com o clear assíncrono no fim)

![DFFR](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/DFFR.png)

### DLAT

![DLAT](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/DLAT.png)

### NAND2

![NAND2](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/NAND2.png)

### NOR2

![NOR2](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/NOR2.png)

### TBUF (driver de barramento, com a terminação)

![TBUF](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/TBUF.png)

As outras células (INV, NOR3, BUF, AND2, AND2_X2, PULLUP) estão no [README da pasta](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/rtl).

## Limites

- **Modelo de faixa B, com β trocado nos cantos.** O resto do modelo é o mesmo em todos os cantos. Outro fabricante de BC548 pode ter capacitâncias e tempos de armazenamento diferentes.
- **Sem parasitas da placa.** As trilhas e a capacitância entre elas ficam de fora; a carga é só a das entradas das portas.
- **Hold e setup em grade.** A varredura usa uma grade de tempos, e o resultado é um intervalo.
- **A prova final é física.** Montar uma célula com BC548 de verdade e comparar com estas formas de onda.

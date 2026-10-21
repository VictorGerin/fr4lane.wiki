A verificação de cada rodada (o [cellcheck](Bibliotecas-de-células#verificações-automáticas-da-biblioteca)) simula as montagens das células com **chaves ideais**: o transistor (ou o relé) vira uma chave e toda saída tem o mesmo atraso. Isso prova que as ligações e a função de cada `.sp` estão certas, mas não diz nada sobre tempo, níveis de tensão ou corridas internas. O `pcbflow-cellsim` fecha essa lacuna: simula cada célula, e circuitos inteiros, no **ngspice**, como circuito de verdade, com o modelo SPICE dos componentes e nos cantos de pior caso de cada família.

Os netlists, os vetores de teste, os CSVs completos e os gráficos ficam no repositório, em [`docs/cellsim`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim), para qualquer pessoa repetir a simulação sem o pcbflow.

| Família | Células | Somador de 4 bits (`add4`) | Máquina de estados (`tanque`) | Material |
|---|---|---|---|---|
| RTL (BC548 + resistores) | 12 de 12 OK nos 4 cantos | 512 combinações OK; caminho crítico de 1,8 a 1,9 µs | 17 vetores OK nos 4 cantos; caminho crítico de 834 a 892 ns | [`docs/cellsim/rtl`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/rtl) |
| DTL (diodos 1N4148 + BC548 + resistores) | 13 de 13 OK nos 4 cantos | — | 17 vetores OK nos 4 cantos; caminho crítico de 294 a 385 ns | [`docs/cellsim/dtl`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/dtl) |
| CMOS (2N7002 + BSS84) | 11 de 11 OK nos 3 cantos | 512 combinações OK; caminho crítico de 223 a 791 ns | 17 vetores OK nos 3 cantos; caminho crítico de 104 a 350 ns | [`docs/cellsim/cmos`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/cmos) |
| CTL (núcleos de ferrite + BC548) | 12 de 12 OK nos 4 cantos | — | 17 vetores OK nos 4 cantos; caminho crítico de 1,36 a 1,97 µs | [`docs/cellsim/ctl`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/ctl) |
| CDL (núcleos de ferrite + diodos 1N4148, sem transistores) | 12 de 12 OK nos 4 cantos | — | 17 vetores OK nos 4 cantos; caminho crítico de 542 a 585 ns | [`docs/cellsim/cdl`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/cdl) |
| Válvulas termiônicas a vácuo (`JAN-6418` + resistores) | 12 de 12 OK nos 4 cantos | — | 17 vetores OK nos 4 cantos; caminho crítico de 1,62 a 1,76 µs | [`docs/cellsim/tube`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/tube) |
| Relés (SPDT de 5 V) | 12 de 12 OK nos 4 cantos | 512 combinações OK nos 4 cantos; caminho crítico de 43 a 44,9 ms | 17 vetores OK nos 4 cantos; caminho crítico de 18,8 a 20,1 ms | [`docs/cellsim/relay`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/relay) |

## Como rodar

```sh
# Windows (MSYS2): pacman -S mingw-w64-ucrt-x86_64-ngspice     Debian/Ubuntu: sudo apt install ngspice
pcbflow-cellsim --lib rtl                                          # todas as células, em todos os cantos
pcbflow-cellsim --lib cmos --cells DFF NAND2                       # só algumas
pcbflow-cellsim --lib rtl --export docs/cellsim/rtl                # também grava netlists, gráficos e README
pcbflow-cellsim --lib cmos --design add4 --src examples/demo/demo_top.v --shuffle   # um circuito combinacional
pcbflow-cellsim --lib rtl --design tanque --src examples/tanque/tanque.v            # uma máquina de estados
```

O relatório sai em `build/cellsim/<família>/report.md` (e, com `--export` ou `--csv`, os dados de todos os vetores e cantos saem em `<circuito>.csv`). O ngspice é procurado no PATH, na instalação do MSYS2 ou em `PCBFLOW_NGSPICE`.

## O que é simulado

| Teste | O que faz |
|---|---|
| Combinacional | Todas as combinações de entrada. Confere o nível da saída e o que a porta seguinte entende dele, e mede o atraso. |
| Flip-flop | Uma sequência de dados nas bordas do clock e o clear assíncrono. Mede clock → Q, o menor período que funciona, o hold e o setup. |
| Latch | Transparente com o enable ligado e travado com ele desligado. Mede D → Q. |
| Circuito (`--design`) | O Verilog passa pelo pcbflow (síntese, sizing e buffers) e cada célula vira uma instância no ngspice. Suporta circuitos combinacionais e sequenciais (máquinas de estados, contadores, registradores), conferindo cada vetor contra a lógica do netlist e medindo o caminho crítico com as cargas reais entre as portas. |

Duas escolhas tornam o teste mais duro que o uso normal:

- **As entradas chegam no nível de pior caso:** na RTL, 1,5 V e 0,4 V; na CMOS, 90 % e 10 % do VDD.
- **Cada saída de célula leva o fan-out máximo,** em cargas de referência (a entrada de um inversor).

## Modelos e cantos

Cada família declara em `"spice"` no `library.json` os modelos, os cantos, os níveis lógicos e a escala de tempo dos testes.

### RTL

O modelo do BC548B é o da biblioteca `standard.bjt` do LTspice (Gummel-Poon, `mfg=Fairchild`), em `pcbflow/lib/rtl/spice/BC548B.lib`. Ele é da faixa B (β = 250). A família é dimensionada com β mínimo de 110, para aceitar qualquer BC548, e os cantos trocam o β:

| Canto | VDD | Temperatura | Resistores | β | Para quê |
|---|---:|---:|---|---:|---|
| típico | 5,00 V | 27 °C | nominais | 250 | referência |
| lento | 4,75 V | 0 °C | +5 % | 110 | atrasos maiores |
| rápido | 5,25 V | 70 °C | −5 % | 450 | saturação mais funda (o transistor demora mais para desligar) |
| quente | 4,75 V | 70 °C | +5 % | 110 | Vbe baixo: menor margem do nível 0 |

### DTL (Diode-Transistor Logic — diodos 1N4148 + BC548 + resistores)

A família `dtl` combina o modelo SPICE do diodo rápido `1N4148` da Nexperia (`pcbflow/lib/dtl/spice/1N4148.lib`) com o modelo Gummel-Poon do `BC548B` (`pcbflow/lib/dtl/spice/BC548B.lib`), nos mesmos 4 cantos de processo, tensão e temperatura da RTL:

- **Porta `NAND` DTL clássica (série 930 / IBM 1401):** as entradas ligam aos catodos dos diodos `D1`, `D2`, `D3` (cujo anodo comum `d1` vai ao `VDD` por `R1 = 4,7 kΩ`), seguidos de dois diodos de deslocamento de nível em série (`DS1` e `DS2`, que elevam o limiar de condução para $2 V_D + V_{BE} \approx 2{,}0\text{ V}$), um resistor de descarga rápida de base (`RB = 10 kΩ` ao `GND`) e **1 único transistor NPN `BC548`** (`RL = 1,5 kΩ`);
- **Sem empilhamento de transistores:** diferentemente da RTL (que empilha 2 NPNs em série na `NAND2` e não suporta `NAND3`), na DTL tanto a `NAND2` quanto a `NAND3` usam apenas **1 transistor NPN**, mantendo $V_{\text{OL}} \approx 0{,}08\text{ V}$ e reduzindo pela metade o número de transistores em flip-flops (`DFF` e `DFFR` estilo 7474 usam apenas 6 NPNs).

### CMOS

O 2N7002 e o BSS84 vêm da lista de modelos de MOSFETs da Diodes Incorporated (nível 1, L = W = 100 µm), em `pcbflow/lib/cmos/spice/`. Os cantos levam o limiar de cada transistor aos extremos da faixa da ficha (2N7002 de 1,0 a 2,5 V; BSS84 de −0,8 a −2,0 V):

| Canto | VDD | Temperatura | Limiar 2N7002 / BSS84 |
|---|---:|---:|---|
| típico | 5,00 V | 27 °C | 2,5 V / −1,6 V (o do modelo) |
| lento | 4,75 V | 70 °C | 2,5 V / −2,0 V |
| rápido | 5,25 V | 0 °C | 1,0 V / −0,8 V |

### Relés

Um relé é mecânico e não tem modelo SPICE de fabricante. O pcbflow usa um modelo comportamental a partir da ficha do Omron G5V-1, um relé SPDT de sinal com bobina de 30 mA, como o da família, sempre do lado do pior caso:

- **Bobina:** 167 Ω, com a escala dela por canto (tolerância de ±10 % e +0,39 %/°C do cobre) e constante de tempo magnética/mecânica (RC de 0,4 ms);
- **Atraca e solta pela corrente:** atraca com 21,8 mA (80 % da tensão nominal no limite superior de +10 % da bobina: 4 V / 183,7 Ω) e solta abaixo de 2,7 mA (10 %, o mínimo);
- **Tempo, contato e bounce:** os contatos mudam ~5 ms depois (o tempo máximo de operação e de liberação), fecham com 0,1 Ω e apresentam repique mecânico aleatório (*contact bounce* de ~0,4 a 0,8 ms sorteado por instância via `unif`).

O diodo de supressão é o 1N4148 da Nexperia.

### CTL (Core-Transistor Logic — núcleos toroidais de ferrite + BC548)

A família `ctl` modela um núcleo toroidal de ferrite de laço retangular (`pcbflow/lib/ctl/spice/FERRITE.lib`) acoplado ao modelo Gummel-Poon do transistor regenerador `BC548B`:

- **Enrolamentos e força magnetomotriz (FMM):** cada toroide possui dois enrolamentos de entrada positivos (`W1` e `W2`, $+N$ espiras) e um enrolamento de inibição/polarização em sentido oposto (`WB`, $-N$ espiras), com resistência CC de 10 Ω escalada por `kcore`. A FMM líquida é $I_{\text{mmf}} = I(W_1) + I(W_2) - I(W_B)$;
- **Inércia magnética e laço de histerese:** a comutação das paredes de domínio magnético (tempo de chaveamento de Peaker $\tau_{\text{sw}} \approx 120\text{ ns}$) alimenta uma chave controlada por histerese com limiar coercivo $I_c = 0{,}12\text{ mA} \pm 0{,}02\text{ mA}$ escalado por `kic` conforme a temperatura do ferrite (a coercividade sobe a 0 °C no canto lento e cai a 70 °C nos cantos rápido e quente);
- **Lógica de limiar magnético (`NAND2` com 1 núcleo e 1 NPN):** enquanto na porta `NOR2` qualquer entrada alta vence o limiar coercivo, na `NAND2` o enrolamento `WB` recebe uma corrente de polarização de `VDD` (via resistor de 13,3 kΩ) que cancela magneticamente o fluxo de uma única entrada alta ($I_{\text{mmf}} < I_c$). O núcleo só comuta quando `A=1` e `B=1` coincidem ($I_{\text{mmf}} = 2 I_0 - I_{\text{bias}} > I_c$), realizando a porta `NAND2` com um único núcleo toroidal e um único transistor NPN (sem empilhar transistores em série).

### CDL (Core-Diode Logic — núcleos toroidais de ferrite + diodos 1N4148, sem transistores)

A família `cdl` modela o estágio magnético de amplificação toroidal (`pcbflow/lib/cdl/spice/MAGAMP.lib`) acoplado aos diodos `1N4148` da Nexperia (`pcbflow/lib/cdl/spice/1N4148.lib`), sem transistores:

- **Isolamento unidirecional por diodos e lógica em um único núcleo:** cada entrada passa por um diodo `1N4148` em série que bloqueia correntes reversas entre entradas e enrolamentos. Isso permite construir em **um único núcleo toroidal** tanto a porta `OR2` (diodos somando corrente em `W1`), quanto a `INV`/`NOR2`/`NOR3` (polarização constante de `VDD` em `W1` via `RB=10 kΩ` e inibição magnética por diodos no enrolamento reverso `WB` via `R1=3,3 kΩ`), quanto a `AND2` (coincidência de corrente nas entradas `W1` e `W2` via `6,8 kΩ` contra polarização de inibição em `WB` via `10 kΩ`);
- **Regeneração magnética:** quando a força magnetomotriz líquida supera o limiar coercivo ($I_c = 0{,}14\text{ mA} \pm 0{,}02\text{ mA}$ após $\tau_{\text{sw}} \approx 120\text{ ns}$), a saída `S` fornece $V_{\text{OH}} \approx 4{,}2\text{ V}$ sobre a carga resistiva `RL = 2,2 kΩ`; quando o núcleo é inibido/resetado, `RL` leva a saída a $0{,}00\text{ V}$.

### Válvulas termiônicas a vácuo (`JAN-6418`)

A família `tube` modela a válvula subminiatura Raytheon `JAN-6418` (`pcbflow/lib/tube/spice/JAN6418.lib`) em regime de chaveamento e carga espacial:

- **Lei de Child-Langmuir (potência $3/2$):** a corrente eletrônica no vácuo entre catodo (`K`) e placa/anodo (`P`) segue $I_P \propto \max(0,\, V_{GK}\cdot k_\mu - V_{\text{corte}} + V_{PK}/\mu)^{3/2}$ com fator de amplificação $\mu = 25$, resistência de escoamento de grade (*grid-leak*) $R_{gk} = 220\text{ k}\Omega$ e condução de grade positiva no vácuo ($R_S = 150\text{ k}\Omega$);
- **Capacitâncias intereletródicas da ficha técnica e efeito Miller:** inclui as três capacitâncias físicas entre os eletrodos ($C_{gk} = 2{,}8\text{ pF}$, $C_{pk} = 2{,}0\text{ pF}$ e a capacitância Miller placa-grade $C_{gp} = 2{,}2\text{ pF}$), além da variação da perveância/emissão catódica nos cantos (`kgm = 0,8` no canto lento simulando queda de emissão do filamento, e `kgm = 1,25` no canto rápido).

## Resultados

### RTL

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

**O que a simulação mostrou na RTL:**

- **O DFFR tinha um nó que, para o SPICE, era outro.** O reset (`R`) e o reset invertido (`r`) diferiam só na caixa. Para o pcbflow são nós diferentes, e as placas estavam certas. Mas o SPICE não diferencia maiúsculas, e num simulador o inversor do reset ficava com a entrada ligada na saída. O nó virou `rn`, e a biblioteca agora recusa nós que só diferem na caixa.
- **O NAND2 tem pouca margem no canto lento.** Com as duas entradas em 1,5 V, β = 110 e 0 °C, os dois NPN empilhados não saturam bem e o 0 da saída fica em 0,59 V. A porta seguinte ainda entende 0, então é um aviso, não uma falha.
- **O hold do DFF é menor que o clock → Q, mas com pouca folga.** O hold chega a 500 ns no canto lento, e o clock → Q mínimo é de 510 ns. A diferença de chegada do clock entre flip-flops vizinhos não pode passar de algumas centenas de ns.
- **Um circuito RTL desse tipo roda na casa das centenas de kHz.** Cada célula aguenta 500 kHz, e o somador de 4 bits leva até 1,9 µs. É bem acima do que o computador do Ben Eater usa.

### DTL (diodos 1N4148 + BC548)

As 13 células passam nos 4 cantos (típico, lento, rápido e quente).

| Célula | Atraso (típico) | Atraso (pior canto) |
|---|---:|---:|
| NAND3, NAND2, INV (1 NPN) | 109 a 112 ns | 155 ns (rápido) |
| BUF, AND2 (2 NPNs) | 142 a 143 ns | 184 ns (rápido) |
| XOR2 (4 NPNs) | 156 ns | 183 ns (rápido) |
| NOR2, NOR3 (1 NPN) | 161 a 167 ns | 246 a 251 ns (rápido) |
| OR2 (2 NPNs), DLAT (4 NPNs) | 236 a 243 ns | 261 a 277 ns (rápido) |
| XNOR2 (5 NPNs) | 265 ns | 317 ns (rápido) |

| Flip-flop | clock → Q | Menor período | Hold | Setup |
|---|---|---|---|---|
| DFF e DFFR (6 NPNs) | 115 a 188 ns | 500 ns (2 MHz) a 1 µs (rápido) | < 10 ns | 50 a 200 ns |

**O que a simulação mostrou na DTL:**

- **É ~3× mais rápida que a RTL usando o mesmo transistor BC548.** O resistor de pull-down de base (`RB = 10 kΩ`) escoa rapidamente a carga armazenada na junção base-emissor quando os diodos de entrada puxam o nó `d1` para baixo: a `NAND2` cai de 347 ns (RTL) para **112 ns** (DTL).
- **Zero problema de hold nos flip-flops (< 10 ns em todos os cantos) e metade dos transistores.** Como a DTL permite `NAND3` de um único transistor, o `DFFR` usa a topologia clássica de 6 portas do 7474 (apenas 6 transistores NPN, contra 15 na RTL) e captura com `hold < 10 ns` e `clock → Q` de 115 a 188 ns.

### CMOS

As 11 células passam nos 3 cantos.

| Célula | Atraso (típico) | Atraso (lento) |
|---|---:|---:|
| NAND2 | 61 ns | 73 ns |
| INV, OAI21 | 81 ns | 137 ns |
| NAND3, BUF | 74 a 94 ns | 113 ns |
| DLAT (D → Q) | 128 ns | 190 ns |
| AOI21, NOR2 | 180 a 184 ns | 302 a 308 ns |
| NOR3 | 308 ns | 518 ns |

| Flip-flop | clock → Q | Menor período | Hold | Setup |
|---|---|---|---|---|
| DFF e DFFR | 29 a 158 ns | 200 ns (rápido) a 500 ns (lento) | < 0,5 ns | até 50 a 100 ns (lento) |

**O que a simulação mostrou na CMOS:**

- **As portas NOR são as mais lentas.** Os BSS84 (canal P) em série têm bem mais resistência que os 2N7002, e o NOR3 empilha três deles: chega a 518 ns no canto lento, sete vezes o NAND2.
- **O flip-flop não tem problema de hold.** O dado pode mudar logo depois da borda; o cuidado é o setup, de até 100 ns no canto lento.
- **É de 3 a 4 vezes mais rápida que a RTL.** O somador de 4 bits leva de 223 a 791 ns.

### Relés

As 12 células passam nos 4 cantos (típico, lento, quente e rápido).

| Célula | Atraso (típico) | Atraso (quente) |
|---|---:|---:|
| INV, BUF, AND2, NAND2, OR2, NOR2, DLAT | 4,95 ms | 5,10 ms |
| XOR2, XNOR2, MUX2 | 4,56 a 4,57 ms | 5,10 ms |

| Flip-flop | clock → Q | Menor período | Hold | Setup |
|---|---|---|---|---|
| DFF e DFFR | 9,28 a 10,5 ms | 30 ms (33 Hz) | até 3 a 5 ms | < 500 µs |

**O que a simulação mostrou nos relés:**

- **Limiar de corrente e aquecimento da bobina.** A ficha do Omron G5V-1 garante atracamento com 80 % da tensão nominal (4,0 V) mesmo com a bobina no limite de +10 % (183,7 Ω), o que corresponde a 21,8 mA de ampère-espiras mínimos. No canto quente (VDD = 4,75 V e bobina a 50 °C com +10 % de tolerância, 203 Ω), a bobina recebe 23,4 mA — suficiente para atracar com ~1,6 mA de folga.
- **Cada célula leva o tempo de um relé (~5 ms), com repique (*bounce*) nos contatos.** O DFF, com dois relés em série no caminho, leva ~10 ms.
- **O flip-flop de relés tem hold de 3 a 5 ms e roda a 33 Hz.** O hold é menor que o clock → Q (~10 ms), evitando captura na mesma borda.

### CTL (núcleos toroidais de ferrite + BC548)

As 12 células passam nos 4 cantos (típico, lento, rápido e quente).

| Célula | Atraso (típico) | Atraso (pior canto) |
|---|---:|---:|
| NAND2 | 308 ns | 470 ns (rápido) |
| INV | 418 ns | 610 ns (rápido) |
| AND2, BUF | 531 a 556 ns | 700 a 702 ns (rápido) |
| NOR3, NOR2, XOR2 | 622 a 670 ns | 753 a 890 ns (rápido) |
| OR2 | 796 ns | 980 ns (rápido) |
| DLAT (D → Q), XNOR2 | 1,10 a 1,11 µs | 1,35 a 1,38 µs (rápido) |

| Flip-flop | clock → Q | Menor período | Hold | Setup |
|---|---|---|---|---|
| DFF e DFFR | 581 ns a 1,39 µs | 5 µs (200 kHz) | 10 a 200 ns | < 10 a 100 ns |

**O que a simulação mostrou na CTL:**

- **O canto rápido (70 °C, β = 450, coercividade reduzida) tem o maior atraso de desligamento.** Com β alto e corrente coerciva menor a 70 °C, o núcleo permanece acima do limiar por mais tempo na transição de descida da FMM e o BC548 satura mais fundo, levando a porta `NOR2` a 890 ns (contra 476 ns a 0 °C).
- **A `NAND2` por coincidência de corrente é a porta mais rápida da família (308 ns no típico).** Como o enrolamento de polarização `WB` já aplica uma força magnetomotriz reversa constante ($-I_{\text{bias}}$), assim que uma das entradas cai para 0 o fluxo líquido fica imediatamente negativo, acelerando a reversão magnética do toroide e o corte do transistor.
- **Excelente margem de hold nos flip-flops (10 a 200 ns vs. clock → Q mínimo de 581 ns).** A inércia magnética dos núcleos toroidais filtra glitches curtos e garante que `clock → Q` seja várias vezes maior que o tempo de hold.

### CDL (núcleos toroidais de ferrite + diodos 1N4148, sem transistores)

As 12 células passam nos 4 cantos (típico, lento, rápido e quente).

| Célula | Atraso (típico) | Atraso (pior canto) |
|---|---:|---:|
| AND2 (1 núcleo) | 63 ns | 64 ns (quente) |
| INV, NOR2, NOR3 (1 núcleo) | 122 a 126 ns | 132 a 136 ns (quente) |
| BUF, OR2 (1 núcleo) | 162 a 193 ns | 190 a 199 ns (rápido) |
| NAND2 (2 núcleos) | 186 ns | 200 ns (quente) |
| XNOR2 (3 núcleos) | 224 ns | 265 ns (rápido) |
| XOR2 (4 núcleos) | 318 ns | 347 ns (quente) |
| DLAT (D → Q, 5 núcleos) | 375 ns | 383 ns (quente) |

| Flip-flop | clock → Q | Menor período | Hold | Setup |
|---|---|---|---|---|
| DFF e DFFR | 244 a 407 ns | 1 µs (1 MHz) | 50 a 100 ns | < 10 ns |

**O que a simulação mostrou na CDL:**

- **Sem o armazenamento de carga de saturação de um BJT, a comutação depende apenas do domínio magnético e da recuperação reversa de 3,5 ns do 1N4148.** Por isso, as portas de um único núcleo (`AND2`, `INV`, `NOR2`, `NOR3`, `OR2`) comutam em 63 a 193 ns e os flip-flops operam até 1 MHz (período de 1 µs) nos 4 cantos.
- **Compacidade magnética:** como a `OR2`, a `AND2` e a `NOR3` usam apenas 1 núcleo cada (com isolamento pelos diodos `1N4148`), a porta `XNOR2` inteira usa apenas 3 núcleos (`AND2 + NOR2 + OR2`) e o `DFFR` usa 8 núcleos.

### Válvulas termiônicas a vácuo (`JAN-6418`)

As 12 células passam nos 4 cantos (típico, lento, rápido e quente).

| Célula | Atraso (típico) | Atraso (pior canto) |
|---|---:|---:|
| NAND2 (2 válvulas em série) | 251 ns | 269 ns (quente) |
| INV (1 válvula) | 367 ns | 371 ns (rápido) |
| NOR2, NOR3 (2 e 3 válvulas em paralelo) | 390 a 401 ns | 396 a 408 ns (rápido) |
| AND2, BUF, OR2 | 582 a 631 ns | 611 a 638 ns (lento) |
| XNOR2, XOR2 (8 válvulas) | 745 a 772 ns | 777 a 817 ns (lento) |
| DLAT (D → Q, 9 válvulas) | 1,08 µs | 1,11 µs (lento) |

| Flip-flop | clock → Q | Menor período | Hold | Setup |
|---|---|---|---|---|
| DFF (14 válvulas) e DFFR (17 válvulas) | 699 ns a 1,14 µs | 5 µs (200 kHz) | 100 a 200 ns | < 10 ns |

**O que a simulação mostrou nas válvulas termiônicas:**

- **O efeito Miller ($C_{gp} = 2{,}2\text{ pF}$) e o resistor de placa (`RL = 10 kΩ`) definem a velocidade na casa de centenas de nanossegundos.** Assim como nos computadores valvulados de 1ª geração (IBM 604 / 701, que operavam de 50 a 200 kHz), as capacitâncias intereletródicas somadas às 4 cargas de grade (`47 kΩ`) levam um inversor a ~367 ns e permitem que os flip-flops `DFF`/`DFFR` rodem com folga a **200 kHz** (período de 5 µs).
- **Insensibilidade à temperatura ambiente, mas sensível à emissão do filamento (`kgm`).** Ao contrário dos semicondutores (cujo $\beta$ e $V_{BE}$ variam fortemente entre 0 °C e 70 °C), no vácuo o atraso varia menos de 8 % entre os cantos, dependendo principalmente da perveância catódica (`kgm`).

## Circuito combinacional inteiro: somador de 4 bits (`add4`)

O `add4` do exemplo [`demo_top`](Exemplo-completo) (4 somadores completos em cascata) passa pelo pcbflow como qualquer projeto. Depois, as 512 combinações de `a`, `b` e `ci` rodam no ngspice com o netlist inteiro (36 células: 204 componentes na RTL e 144 na CMOS; 20 células e 80 componentes nos relés), em lotes (64 vetores, 8 nos relés), e os resultados completos saem em `add4.csv`.

| Família | Cantos | Sem convergir | Caminho crítico | Dados |
|---|---|---:|---|---|
| RTL | 4 de 4 OK | 0 % | 1,76 µs (típico) a 1,91 µs (quente) | [`add4.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/rtl/add4.csv) |
| CMOS | 3 de 3 OK | 0 % | 223 ns (rápido) a 791 ns (lento) | [`add4.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/cmos/add4.csv) |
| Relés | 4 de 4 OK | 0 % | 43 ms (típico) a 44,9 ms (quente) | [`add4.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/relay/add4.csv) |

O pior caso é sempre um bit alto da soma (`s[3]` ou `co`), quando o carry atravessa os quatro somadores. Nos gráficos aparecem também os **glitches** da propagação do carry (e o **bounce** mecânico nos relés): pontas curtas nas saídas quando várias entradas mudam ao mesmo tempo. É o comportamento real do circuito, e o motivo de só se ler a saída depois do caminho crítico.

### RTL (os primeiros 32 vetores embaralhados)

![add4 RTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/add4.png)

### CMOS (os primeiros 32 vetores embaralhados)

![add4 CMOS](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cmos/add4.png)

### Relés (os primeiros 8 vetores embaralhados)

![add4 relés](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/relay/add4.png)

## Circuito sequencial inteiro: máquina de estados (`tanque`)

O módulo [`tanque`](https://github.com/VictorGerin/pcbflow/blob/main/examples/tanque/tanque.v) controla uma bomba d'água a partir de dois sensores de nível (`nivel_baixo` e `nivel_alto`), percorrendo em ciclo 4 estados codificados em 2 flip-flops `DFFR` (`VAZIO = 00`, `ENCHENDO = 01`, `CHEIO = 10` e `ESVAZIANDO = 11`) e acionando a saída `bomba` durante o estado `ENCHENDO`.

Na simulação analógica com `--design tanque`, o `pcbflow-cellsim` sintetiza a máquina de estados completa (flip-flops `DFFR` + portas combinacionais de transição e saída) e aplica uma sequência de 17 vetores começando pelo reset assíncrono (`rst_n = 0`) seguido de pulsos de `clk` que percorrem todas as combinações dos sensores e transições de estado:

| Família | Células / Componentes | Cantos | Caminho crítico (`clk` → `bomba` / `estado`) | Dados e Resumo |
|---|---|---|---|---|
| RTL | 21 células (2 `DFFR`, 11 `NAND2`, 4 `INV`, 2 `AND2`, 2 `NOR2`) / 177 componentes | 4 de 4 OK | 834 ns (típico) a 892 ns (quente) | [`tanque.md`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/rtl/tanque.md) · [`tanque.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/rtl/tanque.csv) |
| DTL | 18 células (2 `BUF`, 2 `DFFR`, 4 `INV`, 2 `NAND2`, 5 `NAND3`, 1 `NOR2`, 2 `XOR2`) / 292 componentes (36 NPN, 147 diodos, 109 R) | 4 de 4 OK | 294 ns (lento) a 385 ns (rápido) | [`tanque.md`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/dtl/tanque.md) · [`tanque.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/dtl/tanque.csv) |
| CMOS | 21 células / 152 componentes | 3 de 3 OK | 104 ns (rápido) a 350 ns (lento) | [`tanque.md`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/cmos/tanque.md) · [`tanque.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/cmos/tanque.csv) |
| CTL | 17 células (2 `DFFR`, 4 `INV`, 2 `NAND2`, 3 `NOR2`, 3 `NOR3`, 1 `OR2`, 2 `XOR2`) / 201 componentes | 4 de 4 OK | 1,36 µs (lento) a 1,97 µs (rápido) | [`tanque.md`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/ctl/tanque.md) · [`tanque.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/ctl/tanque.csv) |
| CDL | 15 células (1 `AND2`, 2 `DFFR`, 3 `INV`, 2 `NOR2`, 4 `NOR3`, 1 `OR2`, 2 `XNOR2`) / 201 componentes (33 núcleos, 69 diodos, 99 R) | 4 de 4 OK | 542 ns (rápido) a 585 ns (lento) | [`tanque.md`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/cdl/tanque.md) · [`tanque.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/cdl/tanque.csv) |
| Válvulas (`tube`) | 19 células (2 `DFFR`, 4 `INV`, 4 `NAND2`, 3 `NOR2`, 3 `NOR3`, 2 `OR2`, 1 `XOR2`) / 188 componentes (75 válvulas `JAN-6418`, 113 R) | 4 de 4 OK | 1,62 µs (rápido) a 1,76 µs (lento) | [`tanque.md`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/tube/tanque.md) · [`tanque.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/tube/tanque.csv) |
| Relés | 15 células / 64 componentes | 4 de 4 OK | 18,8 ms (rápido) a 20,1 ms (quente) | [`tanque.md`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/relay/tanque.md) · [`tanque.csv`](https://github.com/VictorGerin/pcbflow/blob/main/docs/cellsim/relay/tanque.csv) |

### Máquina de estados `tanque` — RTL

![tanque RTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/tanque.png)

### Máquina de estados `tanque` — DTL (diodos 1N4148 + BC548)

![tanque DTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/dtl/tanque.png)

### Máquina de estados `tanque` — CMOS

![tanque CMOS](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cmos/tanque.png)

### Máquina de estados `tanque` — CTL (núcleos de ferrite + BC548)

![tanque CTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/ctl/tanque.png)

### Máquina de estados `tanque` — CDL (núcleos de ferrite + diodos 1N4148, sem transistores)

![tanque CDL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cdl/tanque.png)

### Máquina de estados `tanque` — Válvulas Termiônicas a Vácuo (`JAN-6418`)

![tanque tube](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/tube/tanque.png)

### Máquina de estados `tanque` — Relés

![tanque relés](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/relay/tanque.png)

### Placas geradas (`tanque` nas famílias RTL, DTL, CTL e CDL)

O mesmo módulo [`tanque`](https://github.com/VictorGerin/pcbflow/tree/main/examples/tanque) passado ao `pcbflow --top tanque --lib rtl` gera uma placa de 131 × 103 mm em 4 camadas com 7 fileiras, 70 transistores BC548 e 107 resistores, 100 % roteada em 7 iterações e com 0 erros no DRC do KiCad:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_3d.jpg" alt="Placa 3D da máquina de estados tanque na família RTL" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_top.jpg" alt="Vista superior da placa tanque_rtl" width="780">
</p>

Na família **DTL** (`pcbflow --top tanque --lib dtl`), usando diodos `1N4148` + transistores `BC548`, o controlador usa **apenas 36 transistores BC548** (metade dos 70 da RTL, graças às portas `NAND3` de 1 transistor e aos `DFFR` de 6 transistores), 147 diodos `1N4148` e 109 resistores numa placa de 171 × 131 mm em 4 camadas com 9 fileiras, 100 % roteada em 9 iterações (1 s) e com 0 erros no DRC do KiCad:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_dtl_3d.jpg" alt="Placa 3D da máquina de estados tanque na família DTL" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_dtl_top.jpg" alt="Vista superior da placa tanque_dtl" width="780">
</p>

Na família **CTL** (`pcbflow --top tanque --lib ctl`), o controlador vira uma placa de 148 × 103 mm em 4 camadas com 7 fileiras, **47 núcleos toroidais de ferrite**, 38 transistores BC548 e 116 resistores, 100 % roteada em 9 iterações e com 0 erros no DRC do KiCad:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_ctl_3d.jpg" alt="Placa 3D da máquina de estados tanque na família CTL" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_ctl_top.jpg" alt="Vista superior da placa tanque_ctl" width="780">
</p>

E na família **CDL** (`pcbflow --top tanque --lib cdl`), **sem nenhum transistor**, o controlador vira uma placa de 141 × 101 mm em 4 camadas com 7 fileiras, **33 núcleos toroidais de ferrite**, 69 diodos `1N4148` e 99 resistores, 100 % roteada em 10 iterações e com 0 erros no DRC do KiCad:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_cdl_3d.jpg" alt="Placa 3D da máquina de estados tanque na família CDL" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_cdl_top.jpg" alt="Vista superior da placa tanque_cdl" width="780">
</p>

E na família de **válvulas termiônicas a vácuo** (`pcbflow --top tanque --lib tube`), **sem nenhum semicondutor**, o controlador vira uma placa de 172 × 125 mm em 4 camadas com 8 fileiras, **75 válvulas subminiatura a vácuo Raytheon `JAN-6418`** e 113 resistores, 100 % roteada em 7 iterações (2 s) e com 0 erros no DRC do KiCad:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_tube_3d.jpg" alt="Placa 3D da máquina de estados tanque na família de válvulas a vácuo" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_tube_top.jpg" alt="Vista superior da placa tanque_tube" width="780">
</p>

## Reproduzir

Cada `<CÉLULA>.cir` (assim como `add4.cir` e `tanque.cir`) em `docs/cellsim/<família>` é um netlist do ngspice completo: os modelos dos componentes, os subcircuitos das células e das cargas, as fontes com os vetores de teste e as medidas. O cabeçalho explica cada vetor e o valor esperado da medida:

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

Os netlists publicados são o teste funcional no canto típico. Os outros cantos, os arquivos `.csv` com todos os vetores e as varreduras de período, hold e setup saem do `pcbflow-cellsim`.

## Formas de onda (canto típico)

Saídas em vermelho, com as faixas de 0 e 1 tracejadas. Todas as células estão nos READMEs de [`docs/cellsim/rtl`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/rtl), [`docs/cellsim/cmos`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/cmos) e [`docs/cellsim/relay`](https://github.com/VictorGerin/pcbflow/tree/main/docs/cellsim/relay).

Nos flip-flops com clear, o fim do teste mostra que o clear é assíncrono e vence o clock e o dado: com Q em 1, o clear chega no meio de um ciclo e Q cai na hora; numa borda de subida com D = 1, Q continua em 0; ao soltar, Q volta a 1 na borda seguinte.

### RTL: DFFR

![DFFR RTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/DFFR.png)

### RTL: NAND2

![NAND2 RTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/NAND2.png)

### RTL: TBUF (driver de barramento, com a terminação)

![TBUF RTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/rtl/TBUF.png)

### DTL: DFFR (estilo 7474 com 2 NAND2 + 4 NAND3 = 6 NPNs)

![DFFR DTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/dtl/DFFR.png)

### DTL: NAND3 (3 diodos de entrada + 2 diodos de level-shift + 1 NPN)

![NAND3 DTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/dtl/NAND3.png)

### CMOS: DFFR

![DFFR CMOS](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cmos/DFFR.png)

### CMOS: NOR3 (a mais lenta)

![NOR3 CMOS](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cmos/NOR3.png)

### CMOS: AOI21

![AOI21 CMOS](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cmos/AOI21.png)

### Relés: DFFR

![DFFR relés](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/relay/DFFR.png)

### Relés: XOR2 (dois relés; o contato de um deles passa a entrada A adiante)

![XOR2 relés](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/relay/XOR2.png)

### Relés: MUX2 (um relé só: o contato é uma chave bidirecional)

![MUX2 relés](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/relay/MUX2.png)

### CTL: DFFR

![DFFR CTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/ctl/DFFR.png)

### CTL: NAND2 (1 núcleo toroidal com inibição de bias + 1 NPN)

![NAND2 CTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/ctl/NAND2.png)

### CTL: XOR2

![XOR2 CTL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/ctl/XOR2.png)

### CDL: DFFR (8 núcleos toroidais + diodos 1N4148, sem transistores)

![DFFR CDL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cdl/DFFR.png)

### CDL: AND2 (coincidência de corrente em 1 único núcleo + 2 diodos)

![AND2 CDL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cdl/AND2.png)

### CDL: NOR3 (inibição de fluxo em 1 único núcleo + 3 diodos)

![NOR3 CDL](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/cdl/NOR3.png)

### Válvulas (`tube`): DFFR (17 válvulas subminiatura JAN-6418)

![DFFR tube](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/tube/DFFR.png)

### Válvulas (`tube`): NOR3 (3 válvulas JAN-6418 em paralelo)

![NOR3 tube](https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/cellsim/tube/NOR3.png)

## Limites

- **Modelos com variação simplificada.** Os cantos mudam o β (RTL), o limiar (CMOS) ou a bobina (relés); o resto do modelo é o mesmo. Outro fabricante pode ter capacitâncias e tempos diferentes.
- **Relé comportamental.** Os números vêm da ficha (corrente de atracamento e liberação, atraso de 5 ms e repique dos contatos); o intervalo em que os dois contatos ficam simultaneamente abertos (*break-before-make*) não entra.
- **Sem parasitas da placa.** As trilhas e a capacitância entre elas ficam de fora; a carga é só a das entradas das portas.
- **Hold e setup em grade.** A varredura usa uma grade de tempos, e o resultado é um intervalo.
- **A prova final é física.** Montar uma célula de verdade e comparar com estas formas de onda.

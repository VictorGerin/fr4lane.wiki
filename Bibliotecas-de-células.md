Cada família fica numa pasta, e cada célula numa subpasta com três arquivos:

```
pcbflow/lib/                     (dentro do pacote)
  footprints.json              geometria dos footprints (compartilhada pelas famílias)
  cmos/                        CMOS estático, 2N7002 + BSS84 (SOT-23)
  rtl/                         RTL, BC548 (TO-92) + resistores de 1/4 W
  relay/                       relés SPDT de 5 V + diodo 1N4148 de supressão em cada bobina
    library.json               dados gerais: alimentação, cabeçalho Liberty, desacoplamento, folgas
    parts.json                 componentes reais: modelo SPICE -> peça, footprint, pinagem
    cells/NOR2/
      NOR2.lib                 o que a célula faz (Liberty) — é o que o Yosys vê
      NOR2.sp                  como a célula é montada (.subckt SPICE)
      NOR2.json                metadados: descrição, layout na placa, max_fanout, dont_use
```

Cada arquivo tem um papel, sem repetir informação dos outros:

- **`.lib`:** pinos, função e área (o custo que o ABC minimiza). Não diz nada sobre a montagem, então a mesma interface vale para qualquer família.
- **`.sp`:** só a parte elétrica, isto é, quais componentes e ligados como:
  ```spice
  .subckt NOR2 A B Y VDD GND
  RL VDD Y  1k            ; pull-up do coletor
  R1 A   b1 10k           ; resistores de base
  R2 B   b2 10k
  Q1 Y   b1 GND NPN       ; Q<nome> coletor base emissor modelo
  Q2 Y   b2 GND NPN
  .ends NOR2
  ```
  São aceitos `M` (MOSFET: dreno gate fonte corpo modelo), `Q` (BJT: coletor base emissor modelo), `R`, `C`, `D` (diodo: anodo catodo modelo), `K` (relé SPDT: bobina+ bobina- comum NA NF modelo; convenção do pcbflow, com a bobina- no GND), `T` (núcleo toroidal de ferrite CTL/CDL: enrolamentos de entrada `w1` `w2`, inibição/bias `wb`, saída `s` e retorno `gnd`), `V` (válvula termiônica a vácuo: placa `p`, grade de controle `g` e catodo `k`) e `X` (instância de outro subcircuito). Flip-flops e buffers são montados com `X`, a partir das portas.
- **`.json`:** o que nem o `.lib` nem o `.sp` comportam. Por exemplo, `"layout": {"rows": [["RL","R1","R2"], ["Q1","Q2"]]}` arruma resistores numa fileira e transistores na outra dentro do bloco.
- **`parts.json`:** liga o modelo do `.sp` ao componente físico, por exemplo `"NPN": BC548, footprint TO-92_Inline_Wide, pinos C=1 B=2 E=3`. Para trocar o transistor de uma família inteira, basta mudar este arquivo.
- **`footprints.json`:** geometria neutra (pads, furos, courtyard). O `kicad.py` traduz para o formato do KiCad ao escrever a placa.

Uma subpasta sem `.lib` vira um subcircuito auxiliar: outras células podem usá-lo, mas o Yosys não o enxerga. `"dont_use": true` no JSON tira a célula da síntese sem impedir que ela seja usada dentro de outras.

## Fan-out: drive em pior caso, variantes e buffers

Cada saída aguenta um número finito de entradas. O fluxo controla isso em dois níveis:

- **`max_fanout`** no `.json`: quantas entradas cada saída da célula pode alimentar (é a "faixa" da célula).
- **Drive elétrico em pior caso**, para famílias que declaram `"electrical"` no `library.json` (hoje a RTL). Com a saída em 1, o pull-up (RL) alimenta as bases das cargas pelos resistores de base (RB). O `drive.py` calcula o nível alto com VDD mínimo, RL no máximo e RB no mínimo da tolerância, e confere se cada carga recebe corrente de base para saturar: `Ib ≥ folga · Ic / β mín.`. NPNs empilhados (NAND) entram com o Vce(sat) de cada um. β mín., Vbe e Vce(sat) ficam no NPN do `parts.json`; VDD, tolerância, folga e `voh_min` ficam em `"electrical"`. Nets internas das células também são conferidas: uma montagem subdimensionada é barrada antes da síntese.

`python -m pcbflow.drive rtl` mostra a capacidade de cada saída (em cargas de `reference_load`, ex.: `INV.A`), o `max_fanout` e a corrente estática.

**Variantes.** Uma célula com `"variant_of": "<BASE>"` faz a mesma função da base com outra montagem, para outra faixa de fan-out. O Yosys só vê a base. Depois da síntese o fluxo troca cada instância pela variante **mais econômica** (menor corrente estática, depois menor área) em que todas as saídas passam nos dois critérios acima. Uma variante pode ter várias saídas no lugar de uma da base, cada uma com uma parte das cargas:

```json
{ "variant_of": "AND2", "outputs": {"Y": ["Y0", "Y1"]}, "max_fanout": 10 }
```

As entradas são divididas em fatias contíguas (por módulo e instância), de peso elétrico parecido. `Y0` fica com o nome da net original; as outras saídas ganham nets novas (`<net>.y1`...). A verificação confere que as saídas da variante fazem a mesma função que a da base, e a simulação de componentes (`--tb`) roda sobre a placa já dimensionada. O `report.md` lista as trocas e as nets que nem a variante mais forte atende. `--no-size` desliga as trocas.

**Buffers.** O ABC escolhe células por função e área, sem saber de fan-out, e pode montar a lógica com portas que não têm variante mais forte (ex.: NAND2 + NOR2 em vez de AND2), ou uma net pode ter cargas demais para qualquer variante. Depois das trocas, cada net que ainda estoura vira uma **árvore de buffers** (`buffering.py`), como nas ferramentas de chip:

- as cargas são ordenadas por módulo e instância e cortadas em grupos que um buffer da família alimenta (o mesmo critério: `max_fanout` e drive em pior caso); cargas vizinhas ficam no mesmo buffer;
- se quem dirige a net não alimenta todos esses buffers, eles mesmos ganham outro nível de buffers, até caber. A árvore é **balanceada**: toda carga fica à mesma profundidade, com o mesmo atraso, o que importa no clock (é uma árvore de clock simples);
- as **entradas do topo** também são conferidas, como se fossem dirigidas por uma saída da família (numa placa por estágio, quem as dirige é uma porta da placa anterior): um clock que chega por um pino e vai a 40 flip-flops ganha a sua árvore;
- cada buffer fica no módulo que contém quem o alimenta e as cargas dele; dentro de um macro, todas as cópias ganham os mesmos buffers e continuam com o mesmo molde.

A simulação de componentes roda com os buffers no lugar. O log diz quantos foram (`buffers: 31 BUF em 7 nets`), e o `report.md` lista cada árvore (net, quem dirige, cargas, buffers, níveis). `--no-buffer` desliga a inserção, e o fluxo só avisa.

## Verificações automáticas da biblioteca

A cada execução, antes da síntese:

1. **Consistência:**
   - os pinos do `.lib` e do `.sp` são os mesmos;
   - todo modelo usado existe no `parts.json`;
   - todo footprint existe;
   - o layout cita exatamente os componentes do `.sp`.
2. **Função:** cada `.sp` é simulado em nível de componente contra o comportamento do `.lib`. Células combinacionais são testadas em todas as combinações de entrada; flip-flops, com uma sequência aleatória de dados, clock e reset; latches, com dados e enable mudando em passos separados (transparente e travado). Uma montagem errada é barrada antes de chegar à placa.

## Famílias incluídas

| Célula | CMOS (componentes) | RTL (componentes) |
|---|---:|---:|
| INV | 2 | 3 (1 NPN + 2 R) |
| NAND2 / NAND3 | 4 / 6 | 5 (NPNs em série) / — |
| AND2 (NAND2 + INV, até 10 entradas) | — | 8 |
| AND2_X2 (variante: NAND2 + 2 INV, até 2×10 entradas) | — | 11 |
| NOR2 / NOR3 | 4 / 6 | 5 / 7 |
| AOI21 / OAI21 | 6 | — |
| BUF | 4 | 6 |
| DFF | 26 (6 NANDs) | 35 (6 NORs + inversor de clock) |
| DFFR (clear assíncrono ativo baixo) | 32 | 42 |
| DLAT (latch D, transparente com E = 1) | 16 (4 NANDs) | 23 (4 NORs + inversor) |

A família de relés (`lib/relay`) tem INV, BUF, AND2, NAND2, OR2, NOR2, XOR2, XNOR2 e MUX2 com 1 ou 2 relés (o contato é uma chave bidirecional: o MUX2 sai com 1 relé e o XOR2 com 2), DFF com 4, DFFR com 6 e DLAT com 2, cada bobina com seu diodo. O relé é genérico (5 pinos em grade de 2,54 mm): troque a geometria e a pinagem em `footprints.json` e `parts.json` pelas do relé escolhido antes de fabricar.

A família **CTL** (*Core-Transistor Logic*, `lib/ctl`) combina núcleos toroidais de ferrite de laço retangular (`T`) com transistores NPN BC548 (`Q`) e resistores (`R`). Cada toroide tem dois enrolamentos de entrada positivos (`W1` e `W2`, $+N$ espiras), um enrolamento de inibição/polarização em sentido oposto (`WB`, $-N$ espiras) e um enrolamento secundário (`S`) que excita a base do NPN. Assim, tanto a porta `NOR2` (soma de fluxo: qualquer entrada alta vence a coercividade) quanto a `NAND2` (coincidência de corrente: o enrolamento `WB` recebe uma corrente de bias que cancela o fluxo de uma única entrada alta, exigindo `A=1` e `B=1` para comutar o núcleo) usam **1 único núcleo toroidal e 1 único transistor NPN**. Inclui `INV`, `BUF`, `NOR2`, `NOR3`, `OR2`, `NAND2`, `AND2`, `XOR2`, `XNOR2`, `DLAT`, `DFF` e `DFFR`.

A família **CDL** (*Core-Diode Logic*, `lib/cdl`) realiza toda a lógica combinacional e sequencial **sem nenhum transistor e sem relés**, usando exclusivamente núcleos toroidais de ferrite (`T`), diodos de chaveamento `1N4148` (`D`) e resistores (`R`). Os diodos garantem isolamento unidirecional entre as entradas e os enrolamentos do núcleo (impedindo correntes reversas de *sneak path*), enquanto o núcleo opera como comparador de fluxo magnético e amplificador magnético: `OR2` e `BUF` excitam o enrolamento positivo `W1` em 1 único núcleo; `INV`, `NOR2` e `NOR3` usam polarização positiva constante em `W1` e inibição magnética por diodos no enrolamento reverso `WB` (também 1 único núcleo até 3 entradas); e `AND2` usa coincidência de corrente em `W1` e `W2` contra polarização de inibição em `WB` (1 único núcleo). Inclui `INV`, `BUF`, `OR2`, `NOR2`, `NOR3`, `AND2`, `NAND2`, `XOR2`, `XNOR2`, `DLAT`, `DFF` e `DFFR`.

A família **DTL** (*Diode-Transistor Logic*, `lib/dtl`, estilo IBM 1401 / série 930) usa diodos rápidos `1N4148` (`D`), transistores NPN `BC548` (`Q`) e resistores (`R`). As redes de entrada `E` (`NAND2`, `NAND3`) são formadas por diodos de entrada seguidos de dois diodos de deslocamento de nível (*level-shift*, que elevam o limiar de condução da base para ~2,0 V), um resistor de descarga rápida de base (`RB`) para `GND` e **apenas 1 único transistor NPN inversor por porta** — permitindo inclusive `NAND3` de 1 transistor e `DFF`/`DFFR` estilo 7474 com apenas **6 transistores NPN** (contra 15 na RTL). As portas `NOR2` e `NOR3` também usam apenas 1 transistor NPN precedido por OU a diodos. Inclui `INV`, `NAND2`, `NAND3`, `NOR2`, `NOR3`, `AND2`, `OR2`, `BUF`, `XOR2`, `XNOR2`, `DLAT`, `DFF` e `DFFR`.

A família de **válvulas termiônicas a vácuo** (`lib/tube`, 1ª geração de computadores, estilo ENIAC / IBM 604) usa válvulas subminiatura Raytheon `JAN-6418` (`V`, footprint oficial do KiCad `Valve:Valve_Mini_Pentode_Linear` com 5 terminais em linha THT) e resistores (`R`). Cada válvula tem placa/anodo (`P`), grade de controle (`G`, via resistor de grade de 47 kΩ) e catodo (`K`, no `GND`). As portas `NOR2` e `NOR3` ligam 2 ou 3 válvulas em paralelo compartilhando o resistor de placa (`RL = 10 kΩ`), e a `NAND2` empilha 2 válvulas em série (*cascode*). Inclui `INV`, `NOR2`, `NOR3`, `OR2`, `NAND2`, `AND2`, `BUF`, `XOR2`, `XNOR2`, `DLAT`, `DFF` e `DFFR`.

Notas:
- **CMOS sem portas de transmissão:** o diodo de corpo do MOSFET discreto impede que ele funcione como chave bidirecional.
- **NOR e NAND no RTL:** a NOR é a porta natural dessa família, com transistores em paralelo. A NAND2 empilha dois NPNs em série: a saída só vai a 0 com os dois saturados, e o nível baixo fica em ~2 Vce(sat) (~0,2–0,3 V), ainda abaixo do Vbe que liga a porta seguinte. Não há NAND3: com três NPNs empilhados a margem de ruído no 0 fica pequena demais.
- **Valores do RTL:** pull-up de 1 kΩ e resistor de base de 10 kΩ, a 5 V. Cada porta com saída em 0 consome cerca de 5 mA, e o fan-out fica limitado a 8 (`max_fanout`); pelo cálculo de pior caso (β ≥ 110, folga 3×) o limite elétrico seria 15 cargas de inversor. O fluxo avisa no relatório as nets que passam do limite.

## Latches

Um `always @*` que não atribui a saída em todos os caminhos vira latch no Yosys. A célula de latch declara um grupo `latch()` no `.lib`:

```
latch(IQ, IQN) { enable : "E"; data_in : "D"; }
```

O `dfflibmap` do Yosys só mapeia flip-flops, então o fluxo gera um `latch_map.v` a partir dessas células e roda `dfflegalize` + `techmap` antes do ABC. Enable ativo baixo vira inversor + DLAT; clear e preset viram lógica na entrada. Sem célula de latch na família, um latch inferido fica sem mapear e o fluxo para com erro logo depois da síntese.

Na simulação de componentes, uma entrada de bloco que passa por contato de relé (XOR, MUX, latch) entra por um buffer: com a bobina ainda em X, o Icarus deixaria o X voltar pelo contato até a fonte da entrada, o que pode travar um laço em X. No relé real o contato abre antes de fechar e a entrada não é dirigida de volta.

## Criar uma família nova

Copie uma das famílias de `pcbflow/lib/` para uma pasta sua (ex.: `minha_familia/`) e ajuste três coisas:
- o `parts.json`, com os componentes;
- os `.sp`, com a montagem de cada célula;
- os números do `.lib` (área, e no futuro tempos), se mudarem.

Depois é só `pcbflow --lib minha_familia/ ...`: a verificação da etapa 0 diz o que estiver inconsistente e simula cada célula. A chave `"footprints"` do `library.json` aponta o arquivo de geometria, relativo à pasta da família: as famílias CMOS e RTL usam o `../footprints.json` compartilhado, e a de relés tem o seu (`"footprints": "footprints.json"`). Numa cópia fora do pacote, copie também o arquivo de footprints e ajuste essa chave. O roteador exige que o menor lado de cada pad seja ≥ 0,5 mm, o passo da grade.

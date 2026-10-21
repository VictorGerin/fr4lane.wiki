A pasta [`examples/demo`](https://github.com/VictorGerin/pcbflow/tree/main/examples/demo) tem um projeto pronto: o `demo_top` junta um somador de 8 bits (dois `add4`, cada um com quatro somadores completos `fa`), um contador de 4 bits com reset assíncrono e um registrador de 4 bits, sem fios em comum, de modo que cada bloco ganha a sua área na placa. O `pcbflow.json` aponta os fontes e o floorplan, então basta:

```sh
cd examples/demo
pcbflow --top demo_top --lib rtl                      # placa completa em build/pcb/demo_top_rtl/
pcbflow-fpedit demo_top.floorplan.json --lib rtl      # abre o floorplan no editor visual
```

**Floorplan no editor.** O somador fica numa *region* em cima, o contador e o registrador em *fences* lado a lado embaixo, e um keepout (hachurado em vermelho) reserva o lugar de um furo de fixação. Por baixo das áreas aparecem as fileiras e os componentes da última rodada; à direita, quanto cada módulo precisa e quanto a área oferece:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/fpedit.png" alt="Editor de floorplan (pcbflow-fpedit) com o demo_top: region do somador, fences do contador e do registrador e um keepout" width="900">
</p>

**Roteamento.** As camadas de cobre de sinal no KiCad: trilhas horizontais na F.Cu (vermelho) e verticais na B.Cu (azul); VDD e GND ficam nos planos internos. Os contornos tracejados são as áreas dos módulos, com o nome da instância:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/pcb_cobre.png" alt="Camadas F.Cu e B.Cu da placa do demo_top, com as áreas dos módulos" width="820">
</p>

**Montagem.** Cada porta RTL é um ou mais BC548 com resistores de base (10k) e um resistor de coletor (1k), arrumados em fileiras; os modelos 3D são os oficiais do KiCad:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/pcb_3d_detalhe.jpg" alt="Detalhe 3D das portas montadas com transistores BC548 e resistores" width="820">
</p>

## Outro exemplo: máquina de estados de controle de tanque (`examples/tanque`)

A pasta [`examples/tanque`](https://github.com/VictorGerin/pcbflow/tree/main/examples/tanque) traz uma máquina de estados de 4 estados em ciclo (`VAZIO`, `ENCHENDO`, `CHEIO` e `ESVAZIANDO`) que controla uma bomba d'água a partir de dois sensores de nível (`nivel_baixo` e `nivel_alto`). Na família RTL, vira uma placa de 131 × 103 mm com 70 transistores BC548 e 107 resistores, 100 % roteada em 4 camadas e com 0 erros no DRC do KiCad:

```sh
cd examples/tanque
pcbflow --top tanque --lib rtl
```

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_3d.jpg" alt="Placa 3D da máquina de estados tanque na família RTL" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_top.jpg" alt="Vista superior da placa tanque_rtl" width="780">
</p>

E na família **CTL** (`pcbflow --top tanque --lib ctl`), usando núcleos toroidais de ferrite + transistores BC548 (47 núcleos toroidais, 38 BC548 e 116 resistores em 148 × 103 mm, 0 erros de DRC):

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_ctl_3d.jpg" alt="Placa 3D da máquina de estados tanque na família CTL" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_ctl_top.jpg" alt="Vista superior da placa tanque_ctl" width="780">
</p>

E na família **CDL** (`pcbflow --top tanque --lib cdl`), **sem nenhum transistor**, usando exclusivamente núcleos toroidais de ferrite + diodos `1N4148` + resistores (33 núcleos toroidais, 69 diodos `1N4148` e 99 resistores em 141 × 101 mm, 0 erros de DRC):

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_cdl_3d.jpg" alt="Placa 3D da máquina de estados tanque na família CDL (33 núcleos de ferrite, 69 diodos 1N4148 e 99 resistores, zero transistores)" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_cdl_top.jpg" alt="Vista superior da placa tanque_cdl" width="780">
</p>

E na família **DTL** (`pcbflow --top tanque --lib dtl`), usando diodos `1N4148` + transistores NPN `BC548` (apenas **36 transistores BC548** — metade dos 70 da RTL —, 147 diodos `1N4148` e 109 resistores em 171 × 131 mm, 0 erros de DRC):

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_dtl_3d.jpg" alt="Placa 3D da máquina de estados tanque na família DTL (36 BC548, 147 diodos 1N4148 e 109 resistores)" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_dtl_top.jpg" alt="Vista superior da placa tanque_dtl" width="780">
</p>

E na família de **válvulas termiônicas a vácuo** (`pcbflow --top tanque --lib tube`), usando 75 válvulas subminiatura Raytheon `JAN-6418` e 113 resistores (zero semicondutores!) em 172 × 125 mm, 8 fileiras e 0 erros de DRC:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_tube_3d.jpg" alt="Placa 3D da máquina de estados tanque na família de válvulas a vácuo (75 válvulas JAN-6418 e 113 resistores)" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_tube_top.jpg" alt="Vista superior da placa tanque_tube" width="780">
</p>

E na família **CMOS discreta** (`pcbflow --top tanque --lib cmos`), usando 76 NMOS `2N7002` e 76 PMOS `BSS84` em encapsulamento SOT-23 (152 MOSFETs ao todo, zero resistores) em 115 × 74 mm, 5 fileiras e 0 erros de DRC:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_cmos_3d.jpg" alt="Placa 3D da máquina de estados tanque na família CMOS discreta (76 2N7002 e 76 BSS84 em SOT-23)" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_cmos_top.jpg" alt="Vista superior da placa tanque_cmos" width="780">
</p>

E na família de **relés eletromecânicos** (`pcbflow --top tanque --lib relay`), usando 34 relés SPDT `Omron G5V-1` e 30 diodos de roda-livre `1N4148` em 140 × 100 mm, 5 fileiras e 0 erros de DRC:

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_relay_3d.jpg" alt="Placa 3D da máquina de estados tanque na família de relés (34 relés SPDT Omron G5V-1 e 30 diodos 1N4148)" width="780">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/pcbflow/main/docs/img/tanque_relay_top.jpg" alt="Vista superior da placa tanque_relay" width="780">
</p>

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

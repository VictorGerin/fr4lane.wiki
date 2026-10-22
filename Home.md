O fr4lane transforma um módulo Verilog numa placa de circuito impresso feita só de componentes discretos: transistores MOSFET, transistores bipolares com resistores (lógica RTL) ou relés. Ele sintetiza o circuito com o Yosys, mapeia o resultado para uma biblioteca de portas montadas com esses componentes, confere por simulação que a placa faz o mesmo que o Verilog, posiciona e roteia tudo e entrega um projeto KiCad pronto para revisão e fabricação.

```
Verilog ──Yosys/ABC──▶ células (.lib) ──expansão (.sp)──▶ componentes ──placement──▶ roteamento ──▶ KiCad
                            │                                 │
                            └── simulação gate-level ─────────┴── simulação em nível de componente
```

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/fr4lane/main/docs/img/pcb_3d.jpg" alt="Placa do exemplo demo_top na família RTL, no visualizador 3D do KiCad" width="820">
</p>

Esta Wiki é o manual do fr4lane. A visão geral e a instalação rápida estão no [README](https://github.com/VictorGerin/fr4lane#readme).

## Primeiros passos

- [Instalação](Instalação): pré-requisitos, `pip install` e Docker.
- [Uso](Uso): linha de comando, o `fr4lane.json` de um projeto, placement reaproveitado e roteamento retomável.
- [Exemplo completo](Exemplo-completo): o `demo_top` e a máquina de estados `tanque`, do floorplan à placa montada.

## Processadores e Sistemas

- [SERV RISC-V em Relés](SERV-RISC‐V-em-Relés): o processador RISC-V RV32I bit-serial completo em 4 placas empilháveis usando 2.139 relés eletromecânicos SPDT de 5 V, com simulação, validação multi-board e renderização 3D.

## Manual

- [Como funciona](Como-funciona): as seis etapas do fluxo, a simulação em nível de componente, o placement e o roteador.
- [Bibliotecas de células](Bibliotecas-de-células): formato das famílias, fan-out (variantes e buffers), verificações, as famílias CMOS, RTL e de relés, latches e como criar uma família nova.
- [Simulação analógica das células](Simulação-analógica-das-células): cada célula das famílias RTL, CMOS e de relés no ngspice, nos cantos de pior caso, e circuitos inteiros (`add4` e a máquina de estados `tanque`) com netlists, CSVs e gráficos em [`docs/cellsim`](https://github.com/VictorGerin/fr4lane/tree/main/docs/cellsim).
- [Saídas e KiCad](Saídas-e-KiCad): os arquivos de cada rodada e como revisar a placa no KiCad.
- [Módulos e macros](Módulos-e-macros): a hierarquia do Verilog na placa e o fluxo hierárquico com macros.
- [Floorplan](Floorplan): fences, regions, guides, keepouts, conectores de E/S e densidade.
- [Editor visual](Editor-visual): o `fr4lane-fpedit`, com conectores e macros.
- [Placa de 2 camadas](Placa-de-2-camadas): alimentação por trilhos em vez de planos.
- [Escala e limitações](Escala-e-limitações): o tamanho dos circuitos que o fluxo aguenta e o que ele ainda não faz.

## Para contribuir

- [Desenvolvimento](Desenvolvimento): a suíte de testes e a arquitetura do código.

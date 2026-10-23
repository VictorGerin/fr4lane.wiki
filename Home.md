O **fr4lane** transforma um módulo Verilog ou SystemVerilog numa placa de circuito impresso feita exclusivamente de componentes discretos: transistores MOSFET (CMOS), transistores bipolares com resistores (lógica RTL), diodos com transistores (DTL), relés eletromecânicos, toróides de ferrite magnéticos (CTL/CDL) ou válvulas termiônicas subminiatura (tubos a vácuo).

Ele sintetiza o circuito com o Yosys, mapeia o resultado para uma biblioteca de portas lógicas montadas com esses componentes, confere por simulação em múltiplos níveis que a placa faz exatamente o mesmo que a especificação Verilog, posiciona e roteia tudo automaticamente e entrega um projeto KiCad completo com renderização 3D fotorrealista pronto para fabricação.

```
Verilog ──Yosys/ABC──► células (.lib) ──expansão (.sp)──► componentes ──placement──► roteamento ────► KiCad
                             │                                  │
                             ▼ simulação gate-level             ▼ simulação em nível de componente
```

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/fr4lane/main/docs/img/pcb_3d.jpg" alt="Placa do exemplo demo_top na família RTL, no visualizador 3D do KiCad" width="820">
</p>

Esta Wiki é o manual completo de referência do fr4lane. A visão geral e a instalação rápida também estão resumidas no [README do Repositório](https://github.com/VictorGerin/fr4lane#readme).

---

## 1. Primeiros Passos

- [Instalação](Instalação): pré-requisitos (Python, Yosys, Icarus Verilog, KiCad), instalação via `pip install -e ".[fast]"` e suporte a Docker.
- [Uso](Uso): linha de comando do compilador, configuração de projetos via `fr4lane.json`, reaproveitamento de placement em cache e roteamento retomável.
- [Exemplo completo](Exemplo-completo): o exemplo `demo_top` (somador de 8 bits + contador) e a máquina de estados `tanque`, do floorplan à placa gerada.

---

## 2. Processadores e Computadores Completos

- [Processador SERV RISC-V](Processador-SERV-RISC-V): visão geral da implementação do menor processador RISC-V RV32I do mundo, arquitetura bit-serial, barramento estruturado `serv_pkg.sv` e testes bare-metal em C.
  - [SERV em Relés Eletromecânicos](SERV-em-Reles): CPU modular em 4 placas empilháveis com 2.139 relés SPDT de 5 V e Backplane dedicado de 4 camadas.
  - [SERV em CMOS com Card Edge](SERV-em-CMOS-Card-Edge): 4 placas filhas com **dedos de ouro (*Gold Fingers*) alinhados na borda inferior a 20 mm**, sem pinos laterais, encaixe em gaiola de cartões e Backplane CMOS de 4 camadas.
  - [SERV em Transistores RTL Discretos](SERV-em-RTL-Discreto): CPU particionada em 10 PCBs individuais, 11.177 componentes físicos (BC548B + resistores) e caracterização analógica SPICE sob 4 cantos PVT.
- [Computador SAP-1](Computador-SAP-1): o clássico computador Simple-As-Possible 1 de 8 bits em 6 placas empilháveis (Clock, PC, IR, ALU, Registradores e Controle).
- [Gerador de Backplanes](Gerador-de-Backplanes): o comando `fr4lane-backplane` para sintetizar placas-mãe de 4 camadas com planos internos maciços de GND/VDD, resolução automática de conectores receptores e roteador A* adaptativo.
- [Verificação de Sistemas](Verificacao-de-Sistemas): o comando `fr4lane-system` para conferência estática de conectividade multi-board, checagem elétrica de fan-out inter-placas e simulação gate-level do sistema integrado.

---

## 3. Famílias de Células e Simulação Elétrica

- [Bibliotecas de células](Bibliotecas-de-células): formato das bibliotecas (`.lib`, `.sp`, `.json`, `parts.json`), controle elétrico de fan-out, variantes econômicas, árvores de buffers balanceadas e as 7 famílias de tecnologia incluídas:
  - **`cmos`**: MOSFETs discretos 2N7002 / BSS84 (SOT-23)
  - **`rtl`**: Resistor-Transistor Logic com BC548B (TO-92)
  - **`relay`**: Relés eletromecânicos SPDT 5V (Omron G5V-1) com diodos 1N4148
  - **`dtl`**: Diode-Transistor Logic com diodos 1N4148 e BJT NPN
  - **`cdl`**: Core-Diode Logic com toróides de ferrite e diodos (sem transistores)
  - **`ctl`**: Core-Transistor Logic com toróides de ferrite e transistores
  - **`tube`**: Válvulas termiônicas subminiatura a vácuo (Raytheon JAN-6418)
- [Simulação analógica das células](Simulação-analógica-das-células): caracterização transitória de cada porta no ngspice em cantos PVT de pior caso e exemplos completos com netlists, CSVs e formas de onda em [`docs/cellsim`](https://github.com/VictorGerin/fr4lane/tree/main/docs/cellsim).

---

## 4. Manual do Usuário e Ferramentas

- [Como funciona](Como-funciona): as etapas do fluxo de síntese, placement analítico e roteador adaptativo.
- [Floorplan](Floorplan): definição de áreas (`fence`, `region`, `guide`), keepouts de posicionamento e roteamento, densidade e novos tipos de conectores de E/S (`card_edge`, `pin_header`, `screw_terminal`, `idc_box_header`) e furos de fixação mecânica `mounting_holes`.
- [Editor visual](Editor-visual): o editor gráfico interativo local `fr4lane-fpedit` para arrastar módulos, dimensionar áreas e posicionar conectores.
- [Módulos e macros](Módulos-e-macros): fluxo hierárquico com macros independentes para reaproveitamento de módulos idênticos.
- [Placa de 2 camadas](Placa-de-2-camadas): distribuição de alimentação por troncos e trilhos interdigitados para placas econômicas de dupla face.
- [Saídas e KiCad](Saídas-e-KiCad): estrutura de arquivos de saída (`.kicad_pcb`, `report.md`, BOM) e como revisar o projeto no KiCad.

---

## 5. Engenharia e Desenvolvimento

- [Escala e limitações](Escala-e-limitações): contagem de componentes suportada, tempos típicos de roteamento e limitações conhecidas.
- [Desenvolvimento](Desenvolvimento): arquitetura interna dos módulos Python, suíte de testes automatizada `pytest` e como contribuir com o projeto.

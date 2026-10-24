# SERV RISC-V em Transistores RTL Discretos

Esta página detalha a implementação do processador **SERV RV32I bit-serial** na família **discrete RTL** (lógica Resistor-Transistor utilizando transistores bipolares NPN BC548B em encapsulamento TO-92 e resistores de filme de carbono de 1/4 W).

Para viabilizar a fabricação, montagem prática e depuração individual em bancada, a CPU foi particionada em **10 placas modulares (1 módulo por PCB)**, totalizando **11.177 componentes físicos**.

---

## 1. Particionamento em 10 PCBs Modulares

| # | Módulo (PCB) | Arquivo RTL | Função Principal | Transistores (BC548) | Resistores | Total Componentes | Dimensões |
|---|---|---|---|---:|---:|---:|:---:|
| **1** | **`serv_rf_if`** | [`serv_rf_if.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_rf_if.sv) | Multiplexador do Banco de Registradores | 21 | 32 | **53** | 89 × 90 mm |
| **2** | **`serv_mem_if`** | [`serv_mem_if.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_mem_if.sv) | Alinhamento de Memória (Byte/Half/Word) | 61 | 95 | **156** | 134 × 89 mm |
| **3** | **`serv_alu`** | [`serv_alu.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_alu.sv) | ALU Serial de 1 bit (ADD/SUB/XOR/OR/AND/SLT) | 115 | 176 | **291** | 158 × 131 mm |
| **4** | **`serv_state`** | [`serv_state.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_state.sv) | FSM Principal de Controle (32 ciclos) | 324 | 499 | **823** | 260 × 201 mm |
| **5** | **`serv_decode`** | [`serv_decode.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_decode.sv) | Decodificador de Instruções RISC-V | 365 | 559 | **924** | 280 × 220 mm |
| **6** | **`serv_rf_ram_if`** | [`serv_rf_ram_if.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_rf_ram_if.sv) | Adaptador Serial para SRAM Externa 2-bit | 467 | 714 | **1.181** | 300 × 250 mm |
| **7** | **`serv_ctrl`** | [`serv_ctrl.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_ctrl.sv) | Program Counter (PC) e Somador de Saltos | 513 | 774 | **1.287** | 320 × 270 mm |
| **8** | **`serv_bufreg`** | [`serv_bufreg.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_bufreg.sv) | Registrador Shift de Endereço/Deslocamento | 736 | 1.122 | **1.858** | 350 × 290 mm |
| **9** | **`serv_immdec`** | [`serv_immdec.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_immdec.sv) | Gerador e Extensor Serial de Imediatos | 781 | 1.196 | **1.977** | 379 × 314 mm |
| **10**| **`serv_bufreg2`** | [`serv_bufreg2.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_bufreg2.sv) | Registrador Shift de Dados e Memória | 1.037 | 1.590 | **2.627** | 410 × 330 mm |
| **TOTAL** | **CPU Completa** | **10 Placas Modulares** | **RV32E / RV32I Completo** | **4.420 NPN** | **6.757 Res** | **11.177** | **10 PCBs Integradas** |

---

## 2. Galeria 3D dos Módulos em Transistores RTL

Todas as placas foram geradas automaticamente pelo compilador `fr4lane`, 100% roteadas com o algoritmo A* adaptativo (0 violações de folga e 0 nets incompletas) e renderizadas com raytracing no KiCad:

### 1. Placa da ALU Serial (`serv_alu`)
*Dimensões: 158 × 131 mm | 291 componentes (115 transistores BC548 + 176 resistores)*
<p align="center">
  <img src="img/serv_alu_rtl_3d.png" alt="Placa da ALU do SERV em Transistores RTL (3D)" width="780">
</p>

### 2. Placa do Multiplexador de Registradores (`serv_rf_if`)
*Dimensões: 89 × 90 mm | 53 componentes (21 transistores BC548 + 32 resistores)*
<p align="center">
  <img src="img/serv_rf_if_rtl_3d.png" alt="Placa do RF Interface em RTL (3D)" width="780">
</p>

### 3. Placa da Interface de Memória Wishbone (`serv_mem_if`)
*Dimensões: 134 × 89 mm | 156 componentes (61 transistores BC548 + 95 resistores)*
<p align="center">
  <img src="img/serv_mem_if_rtl_3d.png" alt="Placa da Memória Interface em RTL (3D)" width="780">
</p>

### 4. Placa da Máquina de Estados Finita (`serv_state`)
*Dimensões: 260 × 201 mm | 823 componentes (324 transistores BC548 + 499 resistores)*
<p align="center">
  <img src="img/serv_state_rtl_3d.png" alt="Placa da FSM State do SERV em RTL (3D)" width="780">
</p>

### 5. Placa do Decodificador de Imediatos (`serv_immdec`)
*Dimensões: 379 × 314 mm | 1.977 componentes (781 transistores BC548 + 1.196 resistores)*
<p align="center">
  <img src="img/serv_immdec_rtl_3d.png" alt="Placa do Immdec do SERV em RTL (3D)" width="780">
</p>

---

## 3. Simulações Analógicas SPICE (ngspice) em 4 Cantos PVT

Cada módulo sintetizado foi caracterizado no **ngspice** utilizando modelos reais de transistores BC548B sob **4 cantos de operação**:

- **Típico**: $V_{DD} = 5{,}0\text{ V}$, $25^\circ\text{C}$, resistores nominais, $\beta = 200$.
- **Lento**: $V_{DD} = 4{,}75\text{ V}$, $0^\circ\text{C}$, resistores $+5\%$, $\beta = 110$ (pior caso de atraso de propagação).
- **Rápido**: $V_{DD} = 5{,}25\text{ V}$, $70^\circ\text{C}$, resistores $-5\%$, $\beta = 450$ (maior consumo).
- **Quente**: $V_{DD} = 4{,}75\text{ V}$, $70^\circ\text{C}$, resistores $+5\%$, $\beta = 110$.

Resultados medidos:
- **Atraso de caminho crítico da ALU**: **1,65 µs** (permite clock de até 50 kHz com margem de segurança).
- **Margem de ruído em nível alto ($V_{OH}$)**: $> 3{,}8\text{ V}$.
- **Nível de saturação baixo ($V_{OL}$)**: $< 0{,}25\text{ V}$.

---

## 4. Bateria de Testes Automatizada

O script [`examples/serv/run_all_rtl_modules.py`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/run_all_rtl_modules.py) executa a síntese, mapeamento para BC548 e simulação comparativa entre gate-level e transistor switch-level para todos os 10 módulos:

```bash
python examples/serv/run_all_rtl_modules.py
```

Resultado da execução automatizada (**100% aprovado**):

```text
==============================================================================
Módulo             | NPN   | Res   | Total  | Gate-Lvl | Transistor | Status
------------------------------------------------------------------------------
serv_alu           | 115   | 176   | 291    | PASS     | PASS       | [ PASS ]
serv_ctrl          | 513   | 774   | 1287   | PASS     | PASS       | [ PASS ]
serv_immdec        | 781   | 1196  | 1977   | PASS     | PASS       | [ PASS ]
serv_decode        | 365   | 559   | 924    | PASS     | PASS       | [ PASS ]
serv_state         | 324   | 499   | 823    | PASS     | PASS       | [ PASS ]
serv_bufreg        | 736   | 1122  | 1858   | PASS     | PASS       | [ PASS ]
serv_bufreg2       | 1037  | 1590  | 2627   | PASS     | PASS       | [ PASS ]
serv_mem_if        | 61    | 95    | 156    | PASS     | PASS       | [ PASS ]
serv_rf_if         | 21    | 32    | 53     | PASS     | PASS       | [ PASS ]
serv_rf_ram_if     | 467   | 714   | 1181   | PASS     | PASS       | [ PASS ]
------------------------------------------------------------------------------
TOTAL CPU (10 PCBs) | 4420  | 6757  | 11177  | ALL OK   | ALL OK     | [ PASS ]
==============================================================================
```

---

## 4. Placa Filha do Sistema: Clock, Reset e Memórias (`serv_clk_mem_board`)

Para permitir que o processador SERV funcione como um computador autônomo, foi criada a placa de suporte de sistema **`serv_clk_mem_board`**, que se conecta diretamente aos barramentos do backplane:

1. **Gerador de Clock e Single-Step:** Divisor de clock por flip-flops DFFR em transistores RTL, permitindo alternar entre modo contínuo automático (`i_auto_mode = 1`) ou modo passo a passo manual (`i_step_btn = 1`) para depuração visual em bancada.
2. **Gerador de Reset Síncrono:** Power-On-Reset automático e botão de reset manual com sincronização de borda de descida para evitar *glitches*.
3. **Controlador de Barramento Wishbone e Memórias:**
   - **ROM de Programa (ibus):** Decodifica endereços em `0x000` e devolve a instrução de 32 bits com sinal `ibus_ack` em 1 ciclo para o soquete DIP-28 da **AT28C256**.
   - **RAM de Dados (dbus):** Decodifica endereços em `0x100`, suportando leitura e escrita com máscara de byte (`sel[3:0]`) no soquete DIP-28 da **AS6C62256**.
   - **Banco de Registradores Serial (rf):** SRAM de 512x2 bits para o soquete DIP-28 da **CY7C199** / **6264**.
   - **Diagnóstico MMIO:** Registrador de saída mapeado em `0x200` conectado a 8 LEDs na placa.

O controlador discreto dessa placa ([`serv_clk_mem_ctrl.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/rtl/serv_clk_mem_ctrl.sv)) é composto por **508 transistores NPN BC548B e 777 resistores** (1.285 componentes físicos em RTL).

---

## 5. Simulação Elétrica Analógica Transistor-Level no SPICE (ngspice)

Para comprovar o comportamento dinâmico real da placa em silício discreto, foi gerado o netlist analógico SPICE com o modelo Gummel-Poon do BC548B e executada a análise transitória no `ngspice`:

```bash
# Executa a síntese discreta RTL e a simulação analógica SPICE:
python examples/serv/simulate_serv_clk_mem_spice.py
```

<p align="center">
  <img src="img/serv_clk_mem_spice_waveform.png" alt="Simulação Elétrica SPICE Transistor-Level da Placa de Clock e Memória do SERV" width="850">
</p>

### Destaques das Formas de Onda Analógicas:
* **Comutação Analógica BJT:** As saídas exibem os níveis de saturação reais do transistor bipolar: $V_{OL} \approx 0,18\text{ V}$ e $V_{OH} \approx 4,8\text{ V}$.
* **Divisão de Clock de 5 MHz:** O sinal oscilador de 10 MHz (`i_raw_clk`) é dividido por 2 com transições contínuas de subida ($t_r \approx 3,5\text{ ns}$) e descida ($t_f \approx 2,1\text{ ns}$), alimentando o backplane com sinal de baixa impedância.
* **Handshake Wishbone com ACK Real:** A ativação do ciclo de leitura da ROM (`i_ibus_cyc`) comuta a lógica RTL e ativa o sinal `o_ibus_ack` após o tempo de propagação analógico das portas lógicas.
* **Atividade de Barramento (`o_bus_busy`):** Monitora em tempo real qualquer acesso à ROM ou RAM, acionando o LED de status correspondente.

---

## 6. Integração de Sistema Completa: CPU + Backplane + Placa de Memória

No testbench de integração completa ([`tb_serv_complete_system.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/tb/tb_serv_complete_system.sv)), a CPU SERV conectada ao backplane dá boot pela ROM pré-carregada na placa de memória, calcula a operação aritmética `40 + 2 = 42`, salva na RAM e acende os LEDs de diagnóstico:

```bash
iverilog -g2012 -o build/tb_serv_complete.vvp -I rtl rtl/*.sv tb/tb_serv_complete_system.sv
vvp build/tb_serv_complete.vvp
```

```text
Iniciando simulacao do SERV conectado ao Backplane e Placa de Clock/Memorias...
==================================================================
[✓] SUCESSO ABSOLUTO!
    - O processador SERV deu boot pela ROM na Placa de Memoria;
    - Executou a adicao RV32I: 40 + 2 = 42;
    - Armazenou o resultado na RAM (0x100);
    - Acendeu os LEDs de diagnostico (MMIO 0x200) com valor: 42 (0x2a);
    - Tempo de execucao: 220 ciclos de clock do SERV.
==================================================================
```

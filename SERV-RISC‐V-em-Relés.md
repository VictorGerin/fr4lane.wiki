# Processador RISC-V RV32I em Relés (SERV Multi-Board)

Implementação modular do processador **RISC-V de 32 bits (RV32I)** bit-serial [SERV](https://github.com/olofk/serv) (de Olof Kindgren), reescrito em **SystemVerilog moderno** e sintetizado para **lógica a relés eletromecânicos SPDT de 5 V** ([Omron G5V-1](https://www.omron.com/)), com diodos 1N4148 de supressão de surto inductivo em cada bobina.

O circuito é dividido em **4 placas empilháveis** interligadas por um barramento comum e validado pelo `fr4lane-system`:

1. **`serv_ctrl_board`**: Decodificador de instruções, máquina de estados finitos (FSM) de temporização e geração de imediatos (`serv_immdec` como macro);
2. **`serv_pc_board`**: Registrador e cálculo de endereço do Program Counter com somador serial (`serv_ctrl` como macro);
3. **`serv_alu_board`**: Unidade Lógica e Aritmética serial de 1 bit com registrador acumulador e registrador de deslocamento (`serv_alu` como macro);
4. **`serv_rf_mem_board`**: Interface com o Banco de Registradores (RF), SRAM externa de 512×2 e alinhamento de memória para acessos de 8/16/32 bits (`serv_mem_if` como macro).

---

## 1. Estatísticas da CPU e das Placas

| Placa | Função | Relés (SPDT) | Diodos (1N4148) | Dimensões (mm) | Conflitos de Roteamento |
|---|---|---:|---:|---:|---:|
| **`serv_ctrl_board`** | Controle, decodificador e imediatos (`serv_immdec` macro) | 741 | 692 | 520 × 660 | 0 (12 iterações) |
| **`serv_pc_board`** | Program Counter e somador branch (`serv_ctrl` macro) | 403 | 369 | 400 × 420 | 0 (7 iterações) |
| **`serv_alu_board`** | ALU serial 1-bit e deslocador (`serv_alu` macro) | 738 | 671 | 520 × 750 | 0 (10 iterações) |
| **`serv_rf_mem_board`** | Interface de RF e alinhamento de memória (`serv_mem_if` macro) | 257 | 237 | 320 × 400 | 0 (8 iterações) |
| **Total da CPU** | **Processador RV32I Completo** | **2.139 relés** | **1.969 diodos** | **4 placas modulares** | **100% Roteado** |

---

## 2. Galeria 3D das Placas

### Placa da ALU (`serv_alu_board`)
ALU serial de 1 bit (soma, subtração, operações lógicas, comparações com e sem sinal) e registradores de buffer/deslocamento `bufreg` e `bufreg2`.
<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/fr4lane/main/docs/img/serv_alu_board_relay_3d.png" alt="Placa da ALU do SERV em Relés (3D)" width="780">
</p>

### Placa de Controle (`serv_ctrl_board`)
Decodificador de instruções RV32I, máquina de estados de múltiplos ciclos seriais e cálculo de imediatos tipo I, S, B, U e J.
<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/fr4lane/main/docs/img/serv_ctrl_board_relay_3d.png" alt="Placa de Controle do SERV em Relés (3D)" width="780">
</p>

### Placa do Program Counter (`serv_pc_board`)
Gerenciamento do contador de programa (PC), cálculo de branch condicional relativo e saltos incondicionais `JAL`/`JALR`.
<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/fr4lane/main/docs/img/serv_pc_board_relay_3d.png" alt="Placa do Program Counter do SERV em Relés (3D)" width="780">
</p>

### Placa do Register File e Memória (`serv_rf_mem_board`)
Interface do banco de registradores seriais (x0 a x31), barramento Wishbone e alinhamento/sinalização de bytes e meias-palavras.
<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/fr4lane/main/docs/img/serv_rf_mem_board_relay_3d.png" alt="Placa de RF e Memória do SERV em Relés (3D)" width="780">
</p>

---

## 3. Como Reproduzir e Gerar

Na pasta [`examples/serv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv):

### 1. Síntese e Validação do Sistema Multi-Placa
```sh
# Síntese das 4 placas com a biblioteca de relés
python -m fr4lane --top serv_ctrl_board --lib relay --synth-only
python -m fr4lane --top serv_pc_board --lib relay --synth-only
python -m fr4lane --top serv_alu_board --lib relay --synth-only
python -m fr4lane --top serv_rf_mem_board --lib relay --synth-only

# Validação elétrica, fan-out e simulação gate-level do backplane
python -m fr4lane.system --top serv_system \
  --boards serv_ctrl_board serv_pc_board serv_alu_board serv_rf_mem_board \
  --lib relay
```

### 2. Geração Completa do Layout KiCad das Placas
```sh
python -m fr4lane --top serv_ctrl_board --lib relay --no-drc
python -m fr4lane --top serv_pc_board --lib relay --no-drc
python -m fr4lane --top serv_alu_board --lib relay --no-drc
python -m fr4lane --top serv_rf_mem_board --lib relay --no-drc
```

### 3. Renderização 3D Fotorrealista
Utilizando o `kicad-cli pcb render` (KiCad 8 ou 10):
```sh
kicad-cli pcb render \
  --output build/pcb/serv_alu_board_relay/render_3d.png \
  --rotate -30,0,45 --perspective --floor --width 1920 --height 1080 \
  build/pcb/serv_alu_board_relay/serv_alu_board_relay.kicad_pcb
```

---

## 4. Testbench e Verificação Funcional

O testbench [`tb_serv_system.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/tb/tb_serv_system.sv) executa uma sequência real de instruções RV32I compilada para bare-metal:
- `ADDI x1, x0, 40` (carrega 40 no registrador x1)
- `ADDI x2, x0, 2` (carrega 2 no registrador x2)
- `ADD  x3, x1, x2` (soma 40 + 2 = 42 no registrador x3)
- `SW   x3, 0(x0)` (grava 42 na memória de dados Wishbone)

Tanto a simulação RTL quanto a simulação em nível de portas lógicas sintetizadas passam com sucesso:
```
OK: serv_system: 40 + 2 = 42 em 146 ciclos de clock
```

---

## 5. Backplane PCB Automatizado (`fr4lane-backplane`)

Para integrar fisicamente as 4 placas filhas em um único chassi / rack Eurocard sem cabos soltos, o `fr4lane` possui um subsistema dedicado à geração de placas-mãe (**Backplane PCBs**):

```sh
fr4lane-backplane \
  --top serv_system \
  --boards serv_ctrl_board serv_pc_board serv_alu_board serv_rf_mem_board \
  --lib relay \
  --sources "rtl/*.sv"
```

### Características Técnicas do Backplane do SERV
- **4 Slots Mecânicos de Alta Densidade**: Barras de soquetes fêmea de 2,54 mm (`PinSocket_1xN_P2.54mm_Vertical`) alinhadas em colunas paralelas para encaixe vertical das placas filhas.
- **Distribuição Robusta de Energia**:
  - Borne parafuso Phoenix MKDS de 5,08 mm para entrada de 5 V DC e terra;
  - Capacitor bulk eletrolítico de 1000 µF (16 V);
  - Capacitores cerâmicos de desacoplamento de 100 nF dedicados por slot;
  - Stackup de 4 camadas: planos maciços internos `In1.Cu` (GND) e `In2.Cu` (VDD) capazes de alimentar a corrente total de chaveamento das bobinas dos relés.
- **Conectores de E/S Externa (`J_EXT1` a `J_EXT6`)**: 195 sinais externos roteados para barramentos de memória Wishbone, barramento de registradores, clock e reset.
- **Roteamento 100% Automático**: 266 nets de sinal roteadas pelo algoritmo A* adaptativo (3.633 segmentos de trilha, 863 vias, 0 nets incompletas).
- **Furos M3**: 4 furos de montagem nos cantos para fixação no chassi.

<p align="center">
  <img src="img/serv_system_backplane_relay_3d.png" alt="Backplane PCB do SERV em Tecnologia Relay (3D)" width="820">
</p>

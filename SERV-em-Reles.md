# SERV RISC-V em Relés Eletromecânicos

Esta página detalha a implementação do processador **SERV RV32I bit-serial** utilizando **2.139 relés eletromecânicos miniatura de 5 V** (modelo Omron G5V-1 SPDT) e **1.969 diodos de supressão 1N4148**.

O processador foi particionado em **4 placas filhas modulares** que se conectam a uma placa-mãe (**Backplane de Relés**) através de barras de soquetes fêmea de 2,54 mm.

---

## 1. Estatísticas da CPU em Relés

| Placa | Função | Relés (SPDT) | Diodos (1N4148) | Dimensões (mm) | Conflitos de Roteamento |
|---|---|---:|---:|---:|---:|
| **`serv_ctrl_board`** | Controle, decodificador e imediatos (`serv_immdec` como macro) | 741 | 692 | 520 × 660 | 0 (12 iterações) |
| **`serv_pc_board`** | Program Counter e somador branch (`serv_ctrl` como macro) | 403 | 369 | 400 × 420 | 0 (7 iterações) |
| **`serv_alu_board`** | ALU serial 1-bit e deslocador (`serv_alu` como macro) | 738 | 671 | 520 × 750 | 0 (10 iterações) |
| **`serv_rf_mem_board`** | Interface de RF e alinhamento de memória (`serv_mem_if` como macro) | 257 | 237 | 320 × 400 | 0 (8 iterações) |
| **Total da CPU** | **Processador RV32I Completo** | **2.139 relés** | **1.969 diodos** | **4 placas filhas** | **100% Roteado** |

---

## 2. Galeria 3D das Placas Filhas

### 1. Placa da ALU (`serv_alu_board`)
ALU serial de 1 bit (soma, subtração, operações lógicas, comparações com e sem sinal) e registradores de deslocamento `bufreg` e `bufreg2`.
<p align="center">
  <img src="img/serv_alu_board_relay_3d.png" alt="Placa da ALU do SERV em Relés (3D)" width="780">
</p>

### 2. Placa de Controle e Decodificação (`serv_ctrl_board`)
Decodificador combinacional de instruções RV32I, máquina de estados finitos (FSM) de 32 ciclos seriais e gerador de imediatos tipo I, S, B, U e J.
<p align="center">
  <img src="img/serv_ctrl_board_relay_3d.png" alt="Placa de Controle do SERV em Relés (3D)" width="780">
</p>

### 3. Placa do Program Counter (`serv_pc_board`)
Gerenciamento do contador de programa (PC), cálculo de branch condicional relativo e saltos incondicionais `JAL`/`JALR`.
<p align="center">
  <img src="img/serv_pc_board_relay_3d.png" alt="Placa do Program Counter do SERV em Relés (3D)" width="780">
</p>

### 4. Placa do Register File e Memória (`serv_rf_mem_board`)
Interface com o banco de registradores seriais (x0 a x31), adaptador de SRAM externa síncrona 512×2 e lógica de alinhamento Wishbone (byte enables `sel[3:0]`).
<p align="center">
  <img src="img/serv_rf_mem_board_relay_3d.png" alt="Placa de RF e Memória do SERV em Relés (3D)" width="780">
</p>

---

## 3. Backplane Dedicado para a Versão em Relés

Devido à alta corrente instantânea exigida pelas bobinas dos relés (cada bobina consome ~30 mA a 5 V; com dezenas de relés comutando simultaneamente, a corrente de pico ultrapassa 30 A), o backplane utiliza uma topologia especial de 4 camadas:

- **Plano In1.Cu**: Plano contínuo de terra (`GND`) de cobre maciço para retorno de corrente de baixa impedância.
- **Plano In2.Cu**: Plano contínuo de alimentação (`VDD` 5V) para eliminar ruído induzido por chaveamento indutivo.
- **Filtragem Bulk e Desacoplamento**: Borne de parafuso Phoenix MKDS de 5,08 mm na entrada de alimentação, capacitor eletrolítico bulk de 1000 µF e capacitores cerâmicos de 100 nF dedicados junto a cada slot.
- **Conectores de E/S Externa**: 6 barras de pinos (`J_EXT1` a `J_EXT6`) na borda da placa com 195 sinais externos para barramento Wishbone e depuração.
- **Roteamento**: 266 nets inter-placas 100% roteadas com o algoritmo A* adaptativo (3.633 segmentos de trilha, 863 vias).

<p align="center">
  <img src="img/serv_system_backplane_relay_3d.png" alt="Backplane PCB do SERV em Tecnologia Relay (3D)" width="820">
</p>

---

## 4. Como Compilar e Reproduzir

Na pasta [`examples/serv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv):

```bash
# 1. Síntese e verificação estrutural das 4 placas
fr4lane --top serv_ctrl_board   --lib relay --synth-only
fr4lane --top serv_pc_board     --lib relay --synth-only
fr4lane --top serv_alu_board    --lib relay --synth-only
fr4lane --top serv_rf_mem_board --lib relay --synth-only

# 2. Roteamento completo das 4 placas filhas
fr4lane --top serv_ctrl_board   --lib relay --no-drc
fr4lane --top serv_pc_board     --lib relay --no-drc
fr4lane --top serv_alu_board    --lib relay --no-drc
fr4lane --top serv_rf_mem_board --lib relay --no-drc

# 3. Geração e roteamento da placa-mãe (Backplane)
fr4lane-backplane --top serv_system \
  --boards serv_ctrl_board serv_pc_board serv_alu_board serv_rf_mem_board \
  --lib relay \
  --sources "rtl/*.sv"
```

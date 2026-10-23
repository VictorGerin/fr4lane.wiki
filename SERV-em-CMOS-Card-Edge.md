# SERV RISC-V em CMOS com Conectores Card Edge

Esta página descreve a implementação do processador **SERV RV32I bit-serial** na família **discrete CMOS** (utilizando transistores MOSFET discretos 2N7002 canal N e BSS84 canal P em encapsulamento SMD SOT-23) e uma arquitetura mecânica de **inserção vertical em gaiola de cartões (*card cage*)** usando **Dedos de Ouro (*Gold Fingers* / Card Edge)**.

---

## 1. Conceito Mecânico: Conexões 100% Alinhadas na Borda Inferior

Nas versões anteriores de PCBs modulares, os conectores de E/S ficavam espalhados pelas bordas laterais (`left` e `right`). Para viabilizar a montagem em um chassi industrial padrão (estilo Eurocard / VME / CompactPCI), todas as 4 placas filhas foram reprojetadas com as seguintes diretrizes:

1. **Zero Conectores Laterais**: 100% dos sinais (alimentação, clocks, barramentos de memória e controle) foram movidos exclusivamente para a borda inferior (`side: "bottom"`).
2. **Ponto Zero de Alinhamento ($at = 20.0$ mm)**: O primeiro pino do conector Card Edge (`J_EDGE1`) inicia rigorosamente a $20.0$ mm da borda frontal do cartão em **todas** as 4 placas. Isso assegura que, ao serem inseridas nos trilhos da gaiola, todos os painéis frontais e bordas fiquem perfeitamente alinhados e nivelados.
3. **Entalhes de Chaveamento Padronizados (*Keying Notches*)**: Placas com maior quantidade de sinais dividem seus pinos em seções de contato com entalhes mecânicos de $6.0$ mm. A progressão de cada seção segue a fórmula:
   $$at_{k+1} = at_k + (n_{\text{pins}, k} - 1) \times 2{,}54\text{ mm} + 6{,}0\text{ mm}$$
   Essa folga de $6.0$ mm casa milimetricamente com os batentes plásticos dos soquetes fêmea receptores na placa-mãe.

```
       ================ ALINHAMENTO NA GAIOLA DE CARTÕES (FRENTE) ================
Slot 1 (serv_ctrl_board):   [ 20mm |--- J_EDGE1 ---| notch |--- J_EDGE2 ---| notch |--- J_EDGE3 ---| ]
Slot 2 (serv_pc_board):     [ 20mm |--------------------- J_EDGE ---------------------| ]
Slot 3 (serv_alu_board):    [ 20mm |--- J_EDGE1 ---| notch |--- J_EDGE2 ---| notch |--- J_EDGE3 ---| notch |--- J_EDGE4 ---| ]
Slot 4 (serv_rf_mem_board): [ 20mm |------------- J_EDGE1 -------------| notch |---------- J_EDGE2 ----------| ]
                            ▲
                   Frente Nivelada
```

---

## 2. Especificação das Placas Filhas em CMOS

| Placa Filha | Módulos Integrados | Seções Card Edge (`bottom`) | Total Pinos | Posições $at$ dos Conectores | Dimensões da Placa |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`serv_pc_board`** | PC, somador serial de PC e branch | 1 seção contínua | 49 pinos | `J_EDGE` em $at = 20.00$ mm | 242 × 204 mm |
| **`serv_rf_mem_board`** | Interface de RF e alinhamento Wishbone | 2 seções entalhadas | 69 pinos | `J_EDGE1`: $20.00$ mm<br>`J_EDGE2`: $127.60$ mm | 245 × 204 mm |
| **`serv_ctrl_board`** | FSM 32 ciclos, decodificador e imediatos | 3 seções entalhadas | 108 pinos | `J_EDGE1`: $20.00$ mm<br>`J_EDGE2`: $114.90$ mm<br>`J_EDGE3`: $219.96$ mm | 367 × 332 mm |
| **`serv_alu_board`** | ALU 1-bit, shifters `bufreg` e `bufreg2` | 4 seções entalhadas | 140 pinos | `J_EDGE1`: $20.00$ mm<br>`J_EDGE2`: $119.98$ mm<br>`J_EDGE3`: $209.80$ mm<br>`J_EDGE4`: $299.62$ mm | 416 × 374 mm |

---

## 3. Galeria 3D (KiCad Raytracing)

### Placa do Program Counter (`serv_pc_board_cmos`)
986 componentes discretos (MOSFETs SOT-23), 100% roteada em 2 camadas com 0 nets incompletas e 0 violações de DRC. Os 49 dedos de ouro chanfrados com acabamento em ouro (ENIG) aparecem alinhados na borda inferior da placa.

<p align="center">
  <img src="img/serv_pc_board_cmos_3d.png" alt="Placa do PC em CMOS com Dedos de Ouro (3D)" width="780">
</p>

### Backplane CMOS com Soquetes Fêmea Card Edge
Placa-mãe de 4 camadas ($250 \times 425$ mm) com 4 slots paralelos. Os soquetes fêmea receptores com corpo plástico preto e contatos metálicos foram gerados e roteados automaticamente pelo `fr4lane-backplane`, com 100% das 266 nets inter-placas concluídas (3.014 trilhas, 747 vias passantes).

<p align="center">
  <img src="img/serv_system_backplane_cmos_3d.png" alt="Backplane CMOS com Soquetes Fêmea Card Edge (3D)" width="820">
</p>

---

## 4. Como Compilar e Gerar

Na pasta [`examples/serv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv):

```bash
# 1. Roteamento da placa filha em CMOS com o floorplan Card Edge
fr4lane --top serv_pc_board --lib cmos --src "rtl/*.sv" \
  --floorplan floorplan/serv_pc_board.floorplan.json

# 2. Geração e Roteamento do Backplane CMOS com Card Edge
fr4lane-backplane --top serv_system \
  --boards serv_ctrl_board serv_pc_board serv_alu_board serv_rf_mem_board \
  --lib cmos \
  --sources "rtl/*.sv"
```

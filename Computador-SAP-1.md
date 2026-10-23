# Computador SAP-1 (Simple-As-Possible 1)

O **SAP-1** (*Simple-As-Possible 1*) é a arquitetura clássica de computador educacional de 8 bits apresentada por Albert Paul Malvino em *Digital Computer Electronics* e popularizada internacionalmente pelos tutoriais em breadboard de Ben Eater.

No **fr4lane**, o SAP-1 foi implementado em Verilog e dividido em **6 placas de circuito impresso empilháveis** que se comunicam através de um barramento comum (W-bus de 8 bits) e sinais de controle:

<p align="center">
  <img src="img/sap1_pilha.jpg" alt="Pilha das 6 Placas do SAP-1 Montadas" width="820">
</p>

---

## 1. Arquitetura Modular em 6 Placas

Cada placa do SAP-1 representa um bloco funcional independente com LEDs de monitoramento e conectores padronizados nas bordas:

| Placa | Função | Descrição |
| :--- | :--- | :--- |
| **`clock`** | Gerador de Clock | Oscilador ajustável com modos automático (555) e passo-a-passo manual com debounce |
| **`pc`** | Program Counter | Contador síncrono de 4 bits para endereçamento da memória RAM |
| **`ir`** | Instruction Register | Registrador de instrução com decodificador para opcode (4 bits) e endereço de operando (4 bits) |
| **`alu`** | Unidade Lógica e Aritmética | Somador/subtrator de 8 bits com flags de Zero e Carry |
| **`regs`** | Registrador A & Registrador B | Acumulador principal e registrador temporário de operando |
| **`ctrl`** | Sequenciador e Controle | Microcódigo de controle gerando os pulsos de habilitação (Halt, Load, Enable) |

<p align="center">
  <img src="img/sap1_placas.jpg" alt="Conjunto das 6 Placas do SAP-1" width="820">
</p>

---

## 2. Fotos de Detalhes da Montagem

As placas utilizam conectores de barra de pinos de 2,54 mm para empilhamento vertical direto (*mezzanine stack*) com espaçadores de latão:

<p align="center">
  <img src="img/sap1_detalhe.jpg" alt="Detalhe dos componentes e serigrafia do SAP-1" width="820">
</p>

---

## 3. Como Reproduzir em Componentes Discretos (RTL)

Na pasta [`examples/sap1`](https://github.com/VictorGerin/fr4lane/tree/main/examples/sap1):

```bash
# Síntese e roteamento das placas individuais em lógica discreta de resistores e transistores (RTL)
fr4lane --top clock --lib rtl
fr4lane --top pc    --lib rtl
fr4lane --top ir    --lib rtl
fr4lane --top alu   --lib rtl
fr4lane --top regs  --lib rtl
fr4lane --top ctrl  --lib rtl
```

---

## 4. Implementação em Dispositivos GAL (Generic Array Logic)

O SAP-1 também possui implementação de altíssima densidade mapeada para circuitos integrados reprogramáveis **GAL22V10 / ATF22V10C** através do compilador PLD integrado do fr4lane (`fr4lane-pld`).

Em vez de centenas de transistores discretos ou dezenas de CIs TTL da série 7400, o processador completo é dividido em apenas **duas placas compactas**:

### 4.1 Placa da ALU (`sap1_alu_board`)
- **Arquitetura:** Registradores A, B, OUT (display), Flags de Carry/Zero e somador/subtrator de 8 bits.
- **Hardware:** **4x GAL22V10** (ocupação média de **85,0%**, com 3 chips em 100% de aproveitamento de macrocélulas).
- **Entradas/Saídas:** Barramento de 8 bits (W-bus) e linhas de controle com conectores padrão KiCad.

<p align="center">
  <img src="img/sap1_alu_board_gal_3d.png" alt="Placa ALU do SAP-1 em 4x GAL22V10" width="820">
</p>

### 4.2 Placa de Controle e Microcódigo (`sap1_ctrl_board`)
- **Arquitetura:** Program Counter (PC), Memory Address Register (MAR), Instruction Register (IR), sequenciador de passos e matriz de microcódigo.
- **Hardware:** **5x GAL22V10** (ocupação média de **84,0%**).

<p align="center">
  <img src="img/sap1_ctrl_board_gal_3d.png" alt="Placa de Controle do SAP-1 em 5x GAL22V10" width="820">
</p>

Para mais detalhes sobre o particionamento, equações booleanas geradas e queima dos arquivos JEDEC, consulte a página [Tecnologia GAL](Tecnologia-GAL.md).

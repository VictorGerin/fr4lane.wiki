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

## 3. Como Reproduzir

Na pasta [`examples/sap1`](https://github.com/VictorGerin/fr4lane/tree/main/examples/sap1):

```bash
# Síntese e roteamento das placas individuais
fr4lane --top clock --lib rtl
fr4lane --top pc    --lib rtl
fr4lane --top ir    --lib rtl
fr4lane --top alu   --lib rtl
fr4lane --top regs  --lib rtl
fr4lane --top ctrl  --lib rtl
```

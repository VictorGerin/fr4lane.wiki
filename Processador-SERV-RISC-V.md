# Processador SERV RISC-V (RV32I / RV32E Bit-Serial)

O **SERV** é o menor processador RISC-V do mundo em número de portas lógicas, criado originalmente por [Olof Kindgren](https://github.com/olofk/serv) e vencedor do prêmio *World's Smallest RISC-V CPU*. Ele adota uma arquitetura **bit-serial**, processando dados de 32 bits bit a bit ao longo de 32 ciclos de clock por instrução, o que reduz drasticamente a contagem de portas e componentes em troca de menor área e menor consumo.

No **fr4lane**, o núcleo SERV foi totalmente reescrito em **SystemVerilog moderno estruturado** e implementado em **três tecnologias físicas completas**, desde relés mecânicos até transistores discretos:

```
                          ┌─────────────────────────────────────┐
                          │    SERV RISC-V RV32I Bit-Serial     │
                          │   SystemVerilog + serv_pkg.sv       │
                          └──────────────────┬──────────────────┘
                                             │
             ┌───────────────────────────────┼───────────────────────────────┐
             ▼                               ▼                               ▼
    ┌─────────────────┐             ┌─────────────────┐             ┌─────────────────┐
    │  Versão Relés   │             │   Versão CMOS   │             │   Versão RTL    │
    │ (Relay SPDT 5V) │             │ (MOSFET SOT-23) │             │ (BJT NPN BC548) │
    ├─────────────────┤             ├─────────────────┤             ├─────────────────┤
    │ 4 Placas filhas │             │ 4 Placas filhas │             │ 10 PCBs modulares│
    │ 2.139 relés 5V  │             │ 7.908 MOSFETs   │             │ 11.177 comps    │
    │ Backplane 4-lay │             │ Dedos de Ouro   │             │ SPICE 4 cantos  │
    │ Soquetes vert.  │             │ Backplane 4-lay │             │ Formas de onda  │
    └─────────────────┘             └─────────────────┘             └─────────────────┘
```

---

## 1. Comparativo das Três Implementações

| Característica | [Versão em Relés](SERV-em-Reles) | [Versão CMOS (Card Edge)](SERV-em-CMOS-Card-Edge) | [Versão RTL Discreta](SERV-em-RTL-Discreto) |
|---|:---:|:---:|:---:|
| **Tecnologia Ativa** | Relés eletromecânicos SPDT 5V (Omron G5V-1) | MOSFETs discretos (2N7002 N-ch / BSS84 P-ch) | Transistores BJT NPN (BC548B) + Resistores 1/4W |
| **Topologia Física** | 4 placas filhas + Backplane dedicado | 4 placas filhas + Backplane dedicado | 10 placas individuais (1 módulo por PCB) |
| **Interconexão** | Barras de soquetes fêmea verticais | **Dedos de Ouro (Card Edge)** alinhados a 20 mm | Barras de pinos padrão 2,54 mm |
| **Total Componentes Ativos** | 2.139 relés + 1.969 diodos 1N4148 | ~7.900 MOSFETs SOT-23 | 4.420 NPN + 6.757 resistores (**11.177 comps**) |
| **Consumo Elétrico Típico** | ~35 A de pico (bobinas comutando) | ~50 mA estático | ~18 A contínuo (pull-ups RTL) |
| **Frequência de Operação** | 20 Hz a 50 Hz (limite mecânico dos relés) | 100 kHz a 1 MHz | 10 kHz a 50 kHz |
| **Roteamento de Placas** | 100% roteado (A* adaptativo) | 100% roteado (A* adaptativo) | 100% roteado (A* adaptativo) |
| **Status do Projeto** | Fabricável, 3D e Testbench OK | Fabricável, 3D e Testbench OK | Simulação SPICE analógica e Testbench OK |

---

## 2. Documentação Detalhada por Tecnologia

Para entender os detalhes de montagem, fiação, esquemáticos e fotos 3D de cada tecnologia, consulte as páginas dedicadas:

1. **[SERV em Relés Eletromecânicos](SERV-em-Reles)**:
   - Divisão em 4 placas empilháveis (`serv_ctrl_board`, `serv_pc_board`, `serv_alu_board`, `serv_rf_mem_board`).
   - Backplane de 4 camadas para distribuição de corrente das bobinas.
   - Galeria 3D dos 2.139 relés e do painel de interconexão.

2. **[SERV em CMOS com Conectores Card Edge](SERV-em-CMOS-Card-Edge)**:
   - Conexão 100% na borda inferior via **dedos de ouro (*Gold Fingers*)**, sem nenhum pino lateral.
   - Alinhamento mecânico frontal rigoroso ($at = 20.0$ mm) para inserção em gaiola de cartões (*card cage*).
   - Entalhes de chaveamento (*keying notches*) de 6.0 mm casando com os soquetes fêmea do backplane.
   - Backplane CMOS de 4 camadas roteado automaticamente pelo `fr4lane-backplane`.

3. **[SERV em Transistores RTL Discretos](SERV-em-RTL-Discreto)**:
   - Particionamento em 10 PCBs individuais correspondentes aos submódulos lógicos.
   - 11.177 componentes físicos (BC548B e resistores).
   - Caracterização elétrica completa no ngspice sob 4 cantos PVT (Típico, Lento, Rápido, Quente).
   - Bateria de testes automatizada `run_all_rtl_modules.py`.

---

## 3. Barramento Estruturado em SystemVerilog (`serv_pkg.sv`)

Todas as versões compartilham a mesma arquitetura de barramentos estruturados em SystemVerilog:

```systemverilog
package serv_pkg;

   // Barramento de memória externo unificado (Wishbone I-Bus + D-Bus + SRAM de RF)
   typedef struct packed {
      ibus_req_t ibus;  // adr[31:0], cyc
      dbus_req_t dbus;  // adr[31:0], dat[31:0], sel[3:0], we, cyc
      rf_req_t   rf;    // waddr[8:0], wdata[1:0], wen, raddr[8:0], ren
   } sys_req_t;

   // Barramento de empilhamento inter-placas (J_STACK: 70 sinais de controle e dados)
   typedef union packed {
      logic [69:0] raw_pins;
      struct packed {
         ctrl_signals_t   ctrl;    // pc_en, jump, jal_or_jalr, utype, rd_en, mret...
         timing_signals_t timing;  // init, cnt_en, cnt0..cnt31, cnt_done...
         alu_signals_t    alu;     // sub, bool_op[1:0], cmp_eq, cmp_sig, rd_sel...
         bufreg_signals_t bufreg;  // en, rs1_en, imm_en, clr_lsb, sh_signed...
         mem_signals_t    mem;     // bytecnt[1:0], signed_op, word_op, half_op...
         rf_signals_t     rf;      // rd_addr[4:0], rs1_addr[4:0], rs2_addr[4:0]...
         data_signals_t   data;    // imm, rs1, rs2, alu_rd, alu_cmp, sh_done, lsb...
      } signals;
   } j_stack_t;

endpackage
```

Graças à `union packed`, as conexões entre as placas filhas podem ser acessadas simbolicamente no código RTL (`stack.signals.timing.cnt_en`) ou roteadas como pinos brutos nos conectores físicos do backplane (`stack.raw_pins`).

---

## 4. Compilação Bare-Metal e Suíte de Testes em C

O processador suporta a execução de código compilado por compiladores padrão C (Clang/LLVM ou GCC para `riscv32-unknown-elf` com conjunto `rv32i` ou `rv32e`):

```bash
# Executa todos os testes em C na suíte de testes
python examples/serv/run_c_test.py --all

# Executa teste específico em modo RV32I padrão
python examples/serv/run_c_test.py --rv32i --test fibonacci
```

Testes inclusos na suíte:
- **`test_simple.c`**: Operações aritméticas básicas, saltos e retorno de função.
- **`test_fibonacci.c`**: Cálculo iterativo da sequência de Fibonacci até o 10º termo.
- **`test_fibonacci_rec.c`**: Fibonacci recursivo (testa chamadas de função, manipulação de ponteiro de pilha e frames no Register File).
- **`test_array.c`**: Manipulação de vetores na memória de dados Wishbone e ordenação de elementos.

---

## 5. Verificação e Testbench do Sistema Completo

O testbench [`examples/serv/tb/tb_serv_system.sv`](https://github.com/VictorGerin/fr4lane/tree/main/examples/serv/tb/tb_serv_system.sv) conecta a CPU a uma memória RAM Wishbone simulada contendo o programa binário. Ao resetar, a CPU busca, decodifica e executa cada instrução serialmente.

Resultado da execução funcional:
```
Iniciando simulação de serv_system...
[RESET] Liberado reset da CPU
[EXEC] Instruções executando: ADDI, ADD, SW...
OK: serv_system: 40 + 2 = 42 em 146 ciclos de clock
Simulação concluída com sucesso!
```

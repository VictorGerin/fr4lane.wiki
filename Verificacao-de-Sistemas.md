# Verificação de Sistemas Multi-Placa (`fr4lane-system`)

Quando um projeto complexo é dividido em várias placas filhas interligadas por um backplane ou conectores de empilhamento, é essencial validar que a integração física entre elas continua funcionando logicamente antes de mandar fabricar os circuitos.

O comando **`fr4lane-system`** realiza essa verificação automatizada em três etapas:

1. **Extração de Conectividade**: O Yosys sintetiza o módulo de topo (que descreve as interconexões) e mapeia cada porta de cada placa filha para uma net física global.
2. **Checagem Elétrica de Fan-Out Inter-Placas**: Confere se as saídas de uma placa filha têm capacidade de corrente suficiente para alimentar todas as entradas das outras placas conectadas à mesma net.
3. **Simulação Gate-Level do Sistema Integrado**: Executa o testbench do sistema contra o netlist completo de portas conectadas.

---

## 1. Como Executar

```bash
fr4lane-system \
  --top serv_system \
  --boards serv_ctrl_board serv_pc_board serv_alu_board serv_rf_mem_board \
  --lib cmos \
  --sources "rtl/*.sv"
```

### Argumentos:
- **`--top`**: O módulo Verilog/SystemVerilog que interliga as instâncias das placas filhas.
- **`--boards`**: Lista dos nomes dos módulos correspondentes a cada placa filha.
- **`--lib`**: Família de células utilizada (`cmos`, `relay`, `rtl`, etc.).
- **`--sources`**: Padrão de busca dos arquivos fonte.

---

## 2. Relatório de Conectividade

O `fr4lane-system` emite um diagnóstico completo no terminal e grava o arquivo de hierarquia JSON:

```text
=======================================================
  fr4lane System Verification: serv_system
=======================================================
[1/3] Sintetizando conectividade multi-placa com Yosys...
  Instâncias instanciadas no serv_system: 4
  Ligações inter-placas: 343
  Portas externas do sistema: 195

[2/3] Verificação Elétrica de Fan-Out e Cargas Inter-Placas...
  Net 'stack_signals_timing_cnt_en': 1 driver (u_ctrl) -> 3 cargas (u_pc, u_alu, u_rf_mem) [OK]
  Net 'stack_signals_ctrl_jump': 1 driver (u_ctrl) -> 1 carga (u_pc) [OK]
  Nenhum estouro de fan-out detectado entre as placas filhas.

[3/3] Simulação do Sistema Integrado...
  Testbench: tb/tb_serv_system.sv
  OK: serv_system: 40 + 2 = 42 em 146 ciclos de clock
=======================================================
  Sistema 100% validado para geração de Backplane!
=======================================================
```

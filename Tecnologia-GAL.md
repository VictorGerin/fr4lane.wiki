# Síntese e Empacotamento para Chips GAL (Generic Array Logic)

O `fr4lane` inclui suporte nativo à compilação de circuitos digitais escritos em Verilog/SystemVerilog diretamente para arranjos de circuitos integrados reprogramáveis da família **GAL** (Generic Array Logic), como o **GAL22V10 / ATF22V10C** e o **GAL16V8 / ATF16V8B**.

O objetivo central do fluxo PLD/GAL é **aproveitar ao máximo cada célula GAL**:
1. **Minimização de Chips:** Agrupa cones de lógica booleana maximizando o compartilhamento de pinos de entrada (*input sharing*).
2. **Reuso de Feedback Interno:** Sinais intermediários e registradores de estado usam as linhas de feedback interno da matriz AND da macrocélula (OLMC), consumindo **0 pinos externos**.
3. **Casamento de Capacidade de Termos (Bin-Packing):** Cones com equações complexas (até 16 termos de produto) são mapeados cirurgicamente nos pinos centrais (18 e 19 no 22V10), preservando os pinos de 8 e 10 termos para funções menores.
4. **Conversão Dinâmica de Pinos:** Macrocélulas não utilizadas como saída têm seus buffers tri-state desabilitados e seus pinos externos convertidos automaticamente em entradas adicionais dedicadas.
5. **Saídas Prontas para Produção:** Gera tanto os arquivos binários JEDEC (`.jed`) prontos para queima em gravadores universais (TL866 / T48), quanto o projeto de placa de circuito impresso KiCad (`.kicad_pcb`).

---

## 1. Dispositivos Suportados

| Chip | Encapsulamento | Macrocélulas (OLMCs) | Entradas Máx. | Capacidade por OLMC (P-Terms) | Total de Fusíveis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GAL22V10 / ATF22V10C** | DIP-24 / PLCC-28 | 10 | 22 | Variável: 8, 10, 12, 14, 16, 16, 14, 12, 10, 8 | 5.892 fusíveis |
| **GAL16V8 / ATF16V8B** | DIP-20 / PLCC-20 | 8 | 16 | Fixo: 8 termos por OLMC | 2.194 fusíveis |

### Arquitetura da Macrocélula (OLMC) do GAL22V10
Cada uma das 10 OLMCs possui:
- **Termo dedicado de Output Enable (OE):** Controla o buffer de saída (ativo contínuo, tri-state ou entrada dedicada).
- **OR de Termos de Produto:** Soma de 8 a 16 termos AND.
- **Porta XOR Programável:** Inversão de polaridade a custo zero de silício (permite escolher entre a forma direta ou a forma De Morgan invertida para obter a menor quantidade de termos).
- **Flip-Flop Tipo D Síncrono:** Registrador opcional com clock no Pino 1 (CLK).
- **Feedback Interno para a Matriz AND:** Mesmo quando o pino é uma saída ou entrada, seu estado é retroalimentado para os 44 barramentos verticais da matriz AND.

---

## 2. Como Usar

### Pelo `fr4lane` convencional:
Basta passar a opção `--lib gal22v10` ou `--lib gal16v8`:
```bash
fr4lane --top sap1_alu --src rtl/sap1_pkg.sv rtl/sap1_alu.sv --lib gal22v10
```

### Pelo utilitário dedicado `fr4lane-pld`:
```bash
fr4lane-pld --top sap1_pc --src rtl/sap1_pkg.sv rtl/sap1_pc.sv --device GAL22V10 --out build/pc_gal
```

---

## 3. Arquivos Gerados

Ao término da compilação, o diretório de saída contém:
1. **Arquivos de Queima JEDEC (`U1_*.jed`, `U2_*.jed`...):**
   Arquivos conforme o padrão JESD3-C com contagem de fusíveis (`QF5892`), fusíveis de arquitetura (`XOR` e `S1`), assinatura eletrônica (`UES`) e soma de verificação (`Cxxxx`).
2. **Equações Lógicas Humanamente Legíveis (`U1_*.pld`):**
   Código em sintaxe padrão CUPL/ABEL documentando exatamente a equação booleana e a pinagem física de cada chip.
3. **Relatório Detalhado (`gal_packing_report.md`):**
   Tabela de ocupação de macrocélulas, termos consumidos, eficiência de reuso de entradas e diagramas ASCII do chip.
4. **Projeto de Placa KiCad (`*_gal22v10.kicad_pcb`):**
   Placa completa com os soquetes DIP-24, capacitores de desacoplamento de 100nF dedicados a cada chip, conector de E/S externa e trilhos de alimentação (+5V e GND).

---

## 4. Gravando os Chips Físicos

Os arquivos `.jed` gerados podem ser gravados diretamente utilizando o software de código aberto `minipro` com gravadores XGecu T48 ou TL866II Plus:

```bash
# Para gravar um chip ATF22V10C no soquete ZIF do gravador:
minipro -p ATF22V10C -w U1_sap1_pc_GAL22V10.jed

# Para verificar a gravação:
minipro -p ATF22V10C -v U1_sap1_pc_GAL22V10.jed
```
Também é compatível com o software oficial **Xgpro**, **Wellon**, **LabTool** ou simuladores como o **MAME jedutil** (`jedutil -view U1.jed`).


---

## 5. Implementação Completa: Processador SAP-1 em Chips GAL

Em vez de circuitos combinacionais simples, o `fr4lane` permite mapear computadores completos para arranjos de GALs. O computador **SAP-1** (*Simple As Possible 1* de Ben Eater / Malvino) foi totalmente compilado e particionado nas seguintes placas:

### 5.1 Placa da ALU (`sap1_alu_board`)

Contém a Unidade Lógica e Aritmética somadora/subtratora de 8 bits, o Registrador Acumulador (A), o Registrador de Operando (B), o Registrador de Saída (OUT/Display) e os Flags de Carry e Zero (CF, ZF).

```bash
fr4lane-pld --top sap1_alu_board \
  --src rtl/sap1_pkg.sv rtl/sap1_alu_board.sv rtl/sap1_reg.sv rtl/sap1_alu.sv rtl/sap1_bus_driver.sv \
  --device GAL22V10 --out build/gal_alu
```

- **Chips Necessários:** Apenas **4x GAL22V10** (U1 a U4)
- **Aproveitamento Global:** **85,0%** (34 de 40 macrocélulas utilizadas)
- **Termos de Produto:** 71 pterms
- **Eficiência:** `U2`, `U3` e `U4` operam em **100% de ocupação** (10/10 OLMCs cada), aproveitando o feedback interno para reter os registradores de 8 bits sem consumir pinos externos adicionais.

<p align="center">
  <img src="img/sap1_alu_board_gal_3d.png" alt="Renderização 3D da Placa ALU do SAP-1 em 4x GAL22V10" width="820">
</p>

#### Pinagem e Alocação dos Chips da ALU

```text
       Chip U1 (ALU & Flags)                   Chip U2 (Regs A & B, Bus LSB)
        +-------\__/-------+                        +-------\__/-------+
   [CLK] clk |  1           24 | VCC           [CLK] clk |  1           24 | VCC
  [IN]  new1 |  2           23 | cf [OUT]        [IN] ai |  2           23 | b[1] [OUT]
  [IN]  new2 |  3           22 | bus[0] [OUT]    [IN] bi |  3           22 | out[2] [OUT]
  [IN]  new3 |  4           21 | oi [IN]         [IN] oi |  4           21 | a[2] [OUT]
  [IN]  new4 |  5           20 | n84 [IN]             NC |  5           20 | bus[1] [OUT]
  [IN]  new5 |  6           19 | n82 [IN]             NC |  6           19 | bus[3] [OUT]
  [IN]  new6 |  7           18 | n81 [IN]             NC |  7           18 | bus[2] [OUT]
  [IN]  new7 |  8           17 | n83 [IN]             NC |  8           17 | out[3] [OUT]
  [IN]  new8 |  9           16 | n90 [IN]             NC |  9           16 | b[2] [OUT]
  [IN]  new9 | 10           15 | out[0] [OUT]         NC | 10           15 | a[1] [OUT]
  [IN] new10 | 11           14 | zf [OUT]             NC | 11           14 | out[1] [OUT]
         GND | 12           13 | n80 [IN]            GND | 12           13 | NC
        +------------------+                        +------------------+
```

---

### 5.2 Placa de Controle e Microcódigo (`sap1_ctrl_board`)

Responsável pelo sequenciamento das instruções da CPU. Agrupa o Program Counter (PC de 4 bits com incremento e jump), o Registrador de Instrução (IR), o Memory Address Register (MAR), o contador de passos em anel (*ring counter*) e a matriz combinacional de microcódigo.

```bash
fr4lane-pld --top sap1_ctrl_board \
  --src rtl/sap1_pkg.sv rtl/sap1_ctrl_board.sv rtl/sap1_control.sv rtl/sap1_pc.sv rtl/sap1_reg.sv rtl/sap1_bus_driver.sv \
  --device GAL22V10 --out build/gal_ctrl
```

- **Chips Necessários:** **5x GAL22V10** (U1 a U5)
- **Aproveitamento Global:** **84,0%** (42 de 50 macrocélulas utilizadas)
- **Termos de Produto:** 126 pterms
- **Eficiência:** `U1`, `U2` e `U3` com **100% de ocupação** (10/10 macrocélulas ativas), absorvendo toda a decodificação de instruções e lógica de salto condicional em tempo real.

<p align="center">
  <img src="img/sap1_ctrl_board_gal_3d.png" alt="Renderização 3D da Placa de Controle do SAP-1 em 5x GAL22V10" width="820">
</p>

#### Pinagem do Sequenciador de Controle (`U1`)

```text
                +-------\__/-------+
           [CLK] clk |  1           24 | VCC               
        [IN]  bus[0] |  2           23 | u_ctrl.step[3] [OUT]
        [IN]  bus[4] |  3           22 | u_ctrl.step[1] [OUT]
        [IN]  bus[5] |  4           21 | ir[4] [OUT]       
        [IN]  bus[6] |  5           20 | ir[6] [OUT]       
         [IN]  ir[7] |  6           19 | ai [OUT]          
          [IN]  prog |  7           18 | u_ctrl.step[4] [OUT]
                  NC |  8           17 | ir[5] [OUT]       
                  NC |  9           16 | u_ctrl.step[2] [OUT]
                  NC | 10           15 | mar_q[0] [OUT]    
                  NC | 11           14 | flip_bits [OUT]   
                 GND | 12           13 | NC                
                +------------------+
```

---

## 6. Simulação Elétrica e de Temporização (Icarus Verilog + SPICE)

O `fr4lane-pld` oferece suporte duplo a simulações de verificação:

1. **Simulação de Temporização com Datasheet (Icarus Verilog):**
   - Gera um modelo Verilog formal de cada chip GAL programado contendo atrasos físicos de propagação reais ($t_{pd} = 10\text{ ns}$, $t_{co} = 7\text{ ns}$, $t_{su} = 6\text{ ns}$).
   - Gera automaticamente o módulo *wrapper* do circuito original conectando todos os chips GALs físicos e seus pinos.
   - Executa diretamente o seu testbench original com `iverilog` e `vvp`, gerando o arquivo de ondas `sim_gal_timing.vcd`.

2. **Simulação Analógica Transistor-Level no SPICE (ngspice):**
   - Converte a matriz de fusíveis programada e as OLMCs em um netlist elétrico SPICE completo (`.cir`).
   - Modela fisicamente no nível de silício:
     - **Buffers de Entrada Complementares:** Inversores CMOS gerando as linhas direta e barrada ($A$ e $\bar{A}$) com capacitâncias parasitas de barramento.
     - **Matriz AND (Wired-AND):** Linhas de produto puxadas por resistores de pull-up ($4,7\text{ k}\Omega$) e comutadas para GND por transistores NMOS submicron acionados conforme os fusíveis programados.
     - **Portas OR Rail-to-Rail:** Estágio de somatório NOR por pull-down NMOS seguido de inversor CMOS push-pull, garantindo excursão completa de $0,00\text{V} \leftrightarrow 5,00\text{V}$ sem perdas de tensão de limiar ($V_{th}$).
     - **Flip-Flops Tipo D Estáticos com Reset Assíncrono:** Mestre-escravo baseado em chaves analógicas de transmissão CMOS, realimentação de retenção estática e transistores de clamp assíncrono acionados diretamente pelo pino `rst_n`.
     - **Buffers de Saída e Cargas Parasitas:** Dois inversores CMOS em cascata formando driver não-inversor push-pull de baixa impedância acoplado à capacitância real de pino e trilha de PCB ($15\text{ pF}$).
   - Executa a análise transitória `.tran` no `ngspice` e gera tanto os gráficos automáticos em alta resolução quanto arquivos de dados `.dat` para inspeção.

```bash
# Executa compilação GAL completa com simulação Icarus Verilog e SPICE:
fr4lane-pld --top tanque --src examples/tanque/tanque.v --device GAL22V10 \
  --sim-iverilog --sim-spice --tb examples/tanque/tb_tanque.v --out build/tanque_gal22v10
```

### 6.1 Comprovação de Todos os Estados da Máquina de Estados (Tanque)

Na simulação estendida de 300 ns com clock de 10 MHz e transições sincronizadas dos sensores, todos os 4 estados da FSM são percorridos e decodificados com fidelidade:

<p align="center">
  <img src="img/tanque_fsm_4_estados_completo_300ns.png" alt="Simulação SPICE completa dos 4 Estados do Tanque em GAL22V10" width="850">
</p>

*Comportamento elétrico completo: O canal decodificado (degrau vermelho) e as faixas coloridas comprovam a sequência exata de estados `VAZIO (00)` $\rightarrow$ `ENCHENDO (01)` $\rightarrow$ `CHEIO (10)` $\rightarrow$ `ESVAZIANDO (11)`, com desligamento automático do motor no estado CHEIO.*

### 6.2 Comportamento Analógico Real: Transições Não-Instantâneas

Ao contrário de uma simulação puramente digital idealizada, o netlist SPICE do GAL22V10 revela a dinâmica física analógica do silício:

<p align="center">
  <img src="img/tanque_spice_macro_real_e_zoom_transicoes.png" alt="Comparação Macro e Zoom Analógico das Transições no GAL22V10" width="850">
</p>

* **Tempos de Subida e Descida ($t_r, t_f$):** As transições não são degraus verticais; duram aproximadamente $1,8\text{ ns}$ (subida) e $1,2\text{ ns}$ (descida) devido à resistência finita dos canais MOS e à carga capacitiva dos nós.
* **Atraso Clock-to-Output ($t_{co}$):** Medido em $4,1\text{ ns}$ entre o cruzamento de 2,5V do clock e a comutação do registrador `estado[0]`.
* **Atraso de Propagação Combinacional ($t_{pd}$):** A saída `motor` (lógica combinacional `!estado[1]`) responde $1,5\text{ ns}$ após a comutação do registrador interno.

### 6.3 Simulação Analógica da Placa da ULA do SAP-1

A mesma infraestrutura SPICE simula placas completas de múltiplos chips, como a ALU do SAP-1:

<p align="center">
  <img src="img/sap1_alu_gal_spice_waveform.png" alt="Formas de Onda Elétricas Analógicas SPICE - SAP-1 ALU GAL22V10" width="850">
</p>

*Simulação transistor-level da ALU em chip GAL22V10 executando operações lógicas e aritméticas com monitoramento de barramento e flags.*

---

### 6.4 Como Inspecionar e Executar os Arquivos `.cir`

Os arquivos netlist SPICE (`.cir`) gerados pelo `fr4lane-pld` são totalmente independentes e compatíveis com qualquer simulador SPICE moderno:

* **Pelo Editor de Texto (VS Code):**
  ```powershell
  code build/tanque_gal22v10/U1_tanque_spice.cir
  ```
* **Simulação Interativa com Gráficos no ngspice:**
  ```powershell
  ngspice build/tanque_gal22v10/U1_tanque_spice.cir
  # No console interativo do ngspice:
  run
  plot v(clk) v(motor) v(estado_0) v(estado_1)
  ```
* **No Qucs-S ou LTspice:** Basta abrir o arquivo `.cir` via menu *File* $\rightarrow$ *Open* e pressionar *Run / Simulate*.

---

## 7. Resumo das Vantagens da Tecnologia GAL no fr4lane

1. **Densidade e Redução Drástica de Área:** Um computador clássico que necessitava de dezenas de circuitos integrados TTL 74LS cabe em apenas **9 chips GAL22V10** divididos em 2 placas compactas.
2. **Facilidade de Manutenção e Reprogramação:** Como as GALs (ATF22V10C) são memórias EEPROM com mais de 10.000 ciclos de regravação, correções de bugs em microcódigo ou alterações de arquitetura levam segundos no gravador USB (TL866/T48), sem necessidade de retrabalho na PCB física.
3. **Placas Prontas no KiCad:** O compilador gera automaticamente todo o roteamento, footprint dos chips com alinhamento 3D perfeito, furos de fixação M3 e conectores padronizados.

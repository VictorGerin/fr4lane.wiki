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

## 5. Exemplo Prático: Máquina de Estados do Tanque

O circuito [`tanque.v`](https://github.com/VictorGerin/fr4lane/tree/main/examples/tanque) implementa a máquina de estados de 4 estados para controle de nível de um reservatório d'água (`VAZIO`, `ENCHENDO`, `CHEIO`, `ESVAZIANDO`).

```sh
fr4lane --top tanque --src examples/tanque/tanque.v --lib gal22v10
```

<p align="center">
  <img src="https://raw.githubusercontent.com/VictorGerin/fr4lane/main/docs/img/tanque_gal_3d.png" alt="Placa 3D da máquina de estados tanque na tecnologia GAL (1x GAL22V10 em soquete DIP-24 e 1 capacitor 100nF)" width="780">
</p>

### Relatório de Ocupação e Pinagem do Chip (`U1`)

```text
               +-------\__/-------+
          [CLK] clk |  1           24 | VCC               
   [IN]  nivel_alto |  2           23 | estado[1] [OUT]   
  [IN]  nivel_baixo |  3           22 | NC                
                 NC |  4           21 | NC                
                 NC |  5           20 | NC                
                 NC |  6           19 | NC                
                 NC |  7           18 | NC                
                 NC |  8           17 | NC                
                 NC |  9           16 | NC                
                 NC | 10           15 | motor [OUT]       
                 NC | 11           14 | estado[0] [OUT]   
                GND | 12           13 | NC                
               +------------------+
```

- **Economia de Pinos por Feedback Interno:** Os sinais `estado[0]` e `estado[1]` são consumidos internamente para o cálculo do próximo estado sem necessidade de trilhas na placa.
- **Equações Lógicas Mapeadas no JEDEC:**
  - `!estado[0].D = estado[0] & !nivel_alto # !estado[1] & !estado[0] & !nivel_baixo ;`
  - `!estado[1].D = estado[1] & nivel_baixo # estado[1] & !estado[0] # !estado[0] & nivel_alto ;`
  - `motor = !estado[1] ;` (combinacional direta).
- **Comparativo:** Substitui de 70 a 152 componentes discretos por **apenas 1 CI integrado DIP-24 e 1 capacitor de desacoplamento**.

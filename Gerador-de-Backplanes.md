# Gerador de Backplanes (`fr4lane-backplane`)

O comando **`fr4lane-backplane`** é o subsistema do fr4lane especializado em projetar e rotear automaticamente **placas-mãe (Backplanes)** para conectar sistemas modulares com múltiplas placas filhas (como o processador [SERV RISC-V](Processador-SERV-RISC-V) e o computador [SAP-1](Computador-SAP-1)).

Em vez de exigir cabeamento manual e placas auxiliares com fios soltos, o `fr4lane-backplane` lê a conectividade do módulo de topo Verilog/SystemVerilog, consulta os footprints e posições das placas filhas geradas anteriormente e sintetiza uma PCB rígida de alta densidade em **4 camadas** com slots mecânicos perfeitamente casados.

```
                    ┌──────────────────────────────────────────┐
                    │  Módulo de Topo (ex: serv_system.sv)     │
                    │  Instancia: u_ctrl, u_pc, u_alu, u_rf... │
                    └────────────────────┬─────────────────────┘
                                         │  Síntese de conectividade (Yosys)
                                         ▼
 ┌──────────────────────┐      ┌──────────────────┐      ┌───────────────────────────┐
 │ placement.json das   │ ───► │ fr4lane-         │ ───► │ serv_system_backplane     │
 │ placas filhas        │      │ backplane        │      │ .kicad_pcb (4 camadas)    │
 │ (conectores e lados) │      │ (A* Router)      │      │ Render 3D fotorrealista   │
 └──────────────────────┘      └──────────────────┘      └───────────────────────────┘
```

---

## 1. Como Usar

```bash
fr4lane-backplane \
  --top serv_system \
  --boards serv_ctrl_board serv_pc_board serv_alu_board serv_rf_mem_board \
  --lib cmos \
  --sources "rtl/*.sv"
```

### Argumentos Principais:
- **`--top`**: Nome do módulo Verilog/SystemVerilog de nível superior que interliga as instâncias.
- **`--boards`**: Lista ordenada dos nomes dos módulos das placas filhas que ocuparão os slots no chassi.
- **`--lib`**: Família de tecnologia das placas filhas (`cmos`, `relay`, `rtl`, etc.). O fluxo localiza os arquivos `placement.json` gerados na rodada anterior de cada placa.
- **`--sources`**: Fontes RTL (`rtl/*.sv`, `rtl/*.v`). Se omitido, busca automaticamente na pasta atual.
- **`--slot-pitch`**: Espaçamento mecânico entre os centros de cada slot (padrão: `45.0` mm, ideal para gaiolas de cartões).
- **`--col-gap`**: Espaçamento entre colunas caso a placa filha tenha conectores em bordas opostas (padrão: `7.62` mm).
- **`--layers`**: Número de camadas da placa (padrão: `4`).
- **`--no-route`**: Executa apenas o posicionamento mecânico dos slots sem rodar o roteador A*.
- **`--no-render`**: Não executa o `kicad-cli` para renderizar a imagem 3D.

---

## 2. Resolução Automática de Conectores Receptores (*Mating Map*)

O gerador inspeciona o campo `"type"` de cada conector nas placas filhas e instancia o conector fêmea ou receptáculo complementar correspondente:

| Conector na Placa Filha (`type`) | Receptáculo no Backplane | Descrição Física |
| :--- | :--- | :--- |
| **`card_edge`** | **`card_edge_socket`** | Slot fêmea com guia de inserção vertical para dedos de ouro |
| **`pin_header`** | **`pin_socket`** | Barra de soquetes fêmea vertical de 2,54 mm |
| **`pin_socket`** | **`pin_header`** | Barra de pinos macho vertical de 2,54 mm |
| **`screw_terminal`** | **`screw_terminal`** | Borne de parafuso industrial (Phoenix MKDS 5,08 mm) |
| **`idc_box_header`** | **`idc_box_header`** | Conector IDC shrouded com trava para cabo flat |

Para conectores do tipo **`card_edge`**, se a placa filha possuir todos os conectores na borda inferior (`side: "bottom"`), o backplane organiza os soquetes em uma única coluna vertical contínua alinhada a $Y = 30.0$ mm, casando milimetricamente com os contatos das placas inseridas perpendicularmente.

---

## 3. Distribuição de Potência e Stackup de 4 Camadas

Backplanes de sistemas modulares frequentemente alimentam dezenas de placas simultaneamente. Para garantir estabilidade e imunidade a ruídos:

```
 Camada 1: F.Cu   (Cobre Top)     ───► Trilhas de sinais horizontais inter-placas
 Camada 2: In1.Cu (Plano Interno) ───► Plano maciço contínuo de Terra (GND)
 Camada 3: In2.Cu (Plano Interno) ───► Plano maciço contínuo de Alimentação (VDD 5V)
 Camada 4: B.Cu   (Cobre Bottom)  ───► Trilhas de sinais verticais de distribuição
```

- **Alimentação Industrial**: Borne de parafuso Phoenix MKDS de 2 pinos com passo de 5,08 mm suportando fios de até 15 A.
- **Capacitor Bulk**: Capacitor eletrolítico radial de 1000 µF (16 V) na entrada de energia para absorver surtos de corrente.
- **Capacitores de Desacoplamento**: Cada slot recebe um capacitor cerâmico de 100 nF dedicado posicionado logo ao lado dos pinos de alimentação do conector.
- **Furação M3**: 4 furos metalizados nos cantos da placa para montagem em espaçadores ou trilhos DIN.

---

## 4. Conectores de E/S Externa Automáticos (`J_EXT`)

As portas que não são estritamente interconexões internas (por exemplo: clocks de sistema, reset externo, barramentos de depuração Wishbone de memória) são detectadas pelo Yosys e roteadas automaticamente para barras de pinos na borda do backplane:

- Pinos agrupados em conectores de até 40 pinos (`J_EXT1`, `J_EXT2`...);
- Cada conector externo inclui pinos dedicados de `VDD` e `GND` para alimentação de periféricos ou sondas de analisador lógico.

---

## 5. Roteamento de Alta Densidade com A* Adaptativo

O roteamento das conexões inter-placas é executado pelo motor de busca em grade A* em Python compilado pelo **Numba**:
- **Grade Fina**: Resolução de 0,5 mm com matrizes 3D multidimensionais em NumPy.
- **Negociação de Conflitos (PathFinder)**: Nets que competem pelo mesmo espaço de cobre negociam custos de disputa em sucessivas iterações até zerar todos os nós em conflito.
- **Taxa de Sucesso**: O backplane do SERV CMOS roteou **100% das 266 nets físicas (3.014 trilhas e 747 vias)** sem nenhuma desconexão.

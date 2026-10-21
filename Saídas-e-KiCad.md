## Saídas

Cada rodada grava numa pasta `build/pcb/<top>_<família>[_2l]/` (ex.: `adder_cmos`, `adder_rtl_2l`; a base muda com `out` no `fr4lane.json` ou `--out`):

| Arquivo | Conteúdo |
|---|---|
| `<top>_<família>[_2l].kicad_pro`, `.kicad_pcb` | projeto KiCad: placa de 4 (ou 2) camadas já posicionada e roteada |
| `report.md` | células, módulos (com a faixa de referências de cada um), componentes, fan-out, pendências e mapa das instâncias do Yosys para a placa |
| `<top>_<família>[_2l]_bom.csv` | lista de materiais |
| `<top>_gates.v` | netlist gate-level (saída do Yosys) |
| `<top>_switch.v` | netlist em nível de componente, com a mesma interface do módulo |
| `sim_gates.log`, `sim_switch.log` | resultado do testbench contra cada netlist |
| `cells.lib`, `cells_models.v`, `cellcheck/` | Liberty unificado, modelos e verificação das células |
| `synth.ys`, `yosys.log`, `yosys_stat.txt`, `latch_map.v` | script, log e estatísticas do Yosys; mapeamento dos latches |
| `<top>_gates.json`, `<top>_hier.json` | netlists do Yosys (achatado e por módulo) |
| `placement.json` | grade de fileiras, medidas dos módulos e dos macros e posição dos componentes, para o editor de floorplan |
| `place_cache.pkl`, `route_state.pkl` | placement reaproveitável e ponto de controle do roteamento (veja [Uso](Uso)) |
| `drc.json` | relatório do DRC do KiCad, quando roda |

## Como revisar no KiCad

1. Abra o `.kicad_pro` e, no editor de PCB, pressione **B** para preencher os planos (In1.Cu = GND, In2.Cu = VDD). A placa de 2 camadas não tem planos.
2. Rode o DRC. O fr4lane já verifica folgas e conectividade por conta própria (passo 5/6) e, se achar o `kicad-cli`, roda o DRC do KiCad no fim (`--no-drc` pula). O DRC do KiCad é a referência; para rodá-lo de novo sobre uma placa já gerada: `fr4lane-drc build/pcb/<rodada>/<rodada>.kicad_pcb`. Antes do DRC os planos são preenchidos e a placa é salva preenchida: pelo próprio `kicad-cli` no KiCad 10 (`--refill-zones --save-board`) ou, no 8 e no 9, pela API Python do KiCad (`pcbnew`), usando o Python que vem com ele (no Windows, o `python.exe` ao lado do `kicad-cli`; no Linux, o do sistema; ou o de `FR4LANE_KICAD_PYTHON`). Sem nenhum dos dois, o DRC roda com os planos vazios e avisa que a ligação de VDD/GND pelos planos não foi conferida.
3. Cada célula lógica é um **grupo** com o nome da instância (`U12 (NOR2)`, `FF3 (DFFR)`…), dentro do grupo do seu módulo (`u_fa (full_adder)`). O `report.md` liga esses nomes aos do Yosys.
4. Nets que o roteador não fechou, se houver, aparecem no ratsnest e em *Pendências* no relatório.

O projeto não tem esquemático: a referência lógica é o `_switch.v`, que é simulado com o testbench. A geometria dos footprints é aproximada e vem embutida no arquivo. *Update Footprints from Library* troca pelos footprints oficiais. Cada footprint aponta para o modelo 3D oficial (`${KICAD<versão>_3DMODEL_DIR}/<lib>.3dshapes/<nome>.step`), então o visualizador 3D (**Alt+3**) funciona sem ajuste. O fr4lane usa a variável da versão mais nova do KiCad instalada; para forçar outra, defina `FR4LANE_3DMODEL_VAR` (ex.: `KICAD9_3DMODEL_DIR`).

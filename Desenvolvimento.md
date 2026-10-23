## Testes

A suíte em `tests/` (pytest) confere o próprio fr4lane. A validação de cada placa (verificação das células, simulações, folgas, conectividade e DRC) diz que *aquela* placa está certa; os testes dizem que uma mudança no código não quebrou o que funcionava.

```sh
pip install -e ".[fast,test]"     # uma vez: pytest e selenium
python -m pytest                  # tudo o que as ferramentas instaladas permitem (~2 min)
python -m pytest -m "not slow"    # só os de unidade, sem o fluxo completo (~10 s)
python -m pytest -k fpedit -x     # um grupo, parando no primeiro erro
```

| Arquivo | O que confere |
|---|---|
| `test_liberty.py` | expressões booleanas (operadores, precedência, `to_verilog`) e leitura de células, flip-flops e latches; o que o leitor recusa |
| `test_floorplan.py` | formato do floorplan: o que é aceito e cada mensagem de recusa |
| `test_library.py` | as três famílias: consistência `.sp` x `.lib` x `parts.json`, drive em pior caso, latches, `.lib` gerado; leitor SPICE; `cellcheck` de cada família e de montagens sabotadas de propósito (tem de acusar) |
| `test_cellsim.py` | simulação analógica no ngspice (`fr4lane-cellsim`): modelos e cantos das famílias (`cmos`, `rtl`, `relay`), geração de subcircuitos SPICE, simulação de células e circuitos (`add4`, `tanque`), exportação de `.cir`, `.png` e `.csv` e detecção de montagens sabotadas |
| `test_buffering.py` | buffers nas três famílias (o fan-out some e a simulação de componentes continua certa), `--no-buffer` só avisa, árvore de dois níveis, entradas do topo, e as cópias de um macro com os mesmos buffers (o mesmo molde) |
| `test_check_cache_misc.py` | folgas, conectividade e keepouts numa placa feita à mão; cache do placement; valores SPICE, tempos, escopos |
| `test_project.py` | `fr4lane.json`: fontes com exclusões, testbench e floorplan por top, procura nas pastas de cima, o que é recusado, e o fluxo pegando tudo do projeto (e `--no-tb`/`--no-floorplan`) |
| `test_connectors.py` | pinagem dos conectores (barramentos, faixas, VDD/GND/NC), conectores automáticos, posição em cada borda, sobreposição, placa pequena e o espaço que a grade abre em cima e embaixo |
| `test_hier_geom.py` | posição dos macros (com e sem floorplan, área pequena, macros dentro da área do pai) e o floorplan da lógica solta |
| `test_flow.py` | fluxo completo: `counter4` nas três famílias (simulações OK, 0 violações, 0 nets incompletas, arquivos do KiCad), 2 e 4 camadas, latches, testbench que falha, reaproveitamento do placement, determinismo, macros (um molde para cópias iguais, cópias idênticas), previsão do editor igual ao placement real, conectores nas quatro bordas em 4 e 2 camadas (com macros e com DRC) e os recusados, erros de entrada e DRC do KiCad (com o `kicad-cli` preenchendo os planos, com o `pcbnew` e sem nenhum dos dois) |
| `test_fpedit.py` | validação do editor (capacidade, macros medidos e estimados, avisos), o comando que cada botão monta, uma execução de verdade pelo menu e o cancelamento dela (a árvore de processos termina), e a API HTTP com um servidor de verdade: salvar e conflito, Host não permitido, navegação presa ao projeto, execução só com valores conhecidos |
| `test_fpedit_ui.py` | a página no Chrome (ou Chromium): macros do arquivo, marcar/desmarcar tipos, clicar e arrastar macros, área pequena e *Ajustar ao macro*, avisos, salvar, barra de progresso, conectores (arrastar, fixar, criar, editar a pinagem, mover com as setas) |

Os testes são marcados por dependência (`pytest.ini`): `tools` (Yosys e Icarus), `spice` (ngspice), `slow` (fluxo completo), `kicad` (`kicad-cli`) e `ui` (Selenium e Chrome). O que não está instalado é pulado, com o motivo no resumo. Os projetos de teste ficam em `tests/data/` (`hier8.v`: somador de 8 bits feito de 2 `add4` de 4 `fa`; `latch_demo.v`; `fan40.v` e `fan2.v`: fan-out alto no clock, numa entrada e numa net interna), e cada rodada do fluxo vai para uma pasta temporária do pytest.

## Arquitetura do código

```
fr4lane/
  __main__.py     linha de comando: encadeia as etapas, simulação, report.md, placement.json
  project.py      fr4lane.json: fontes, testbench, floorplan e pasta de saída de um projeto
  library.py      família de células: leitura, consistência, Liberty unificado, modelos Verilog
  liberty.py      leitor de Liberty (.lib) e das expressões booleanas
  spice.py        leitor dos .subckt (.sp)
  cellcheck.py    simula cada montagem contra a função do .lib
  cellsim.py      simulação analógica no ngspice (fr4lane-cellsim) de células e circuitos (--design)
  drive.py        drive elétrico em pior caso (níveis, corrente de base, capacidade de fan-out)
  synth.py        script e execução do Yosys (mapeamento por módulo, latches)
  netlist.py      netlist do Yosys -> células -> componentes; escreve o netlist de componentes
  sizing.py       troca células por variantes conforme o fan-out
  buffering.py    árvores de buffers balanceadas nas nets que ainda estouram o fan-out
  floorplan.py    formato e validação do floorplan
  connectors.py   conectores de E/S: pinagem, conectores automáticos, posição nas bordas
  place.py        blocos, fileiras, áreas do floorplan e placement
  anneal.py       anelamento simulado do placement (numba)
  hier.py         fluxo hierárquico: moldes de macro, cópias e posição dos macros
  route.py        roteamento por negociação, passada final, rip-up, ponto de controle (numba)
  jit.py          numba opcional: compila se instalado, Python puro se não
  check.py        verificação de folgas, conectividade e floorplan sobre o cobre
  layout.py       modelo da placa: footprints, pads, trilhas, vias, regras
  kicad.py        escreve .kicad_pcb, .kicad_pro e a lista de materiais
  drc.py          DRC pelo kicad-cli (fr4lane-drc)
  system.py       verificação e simulação de sistemas multi-placa (fr4lane-system)
  backplane.py    gerador de placas-mãe (backplanes) 4 camadas com roteamento A* (fr4lane-backplane)
  pld/            compilador GAL/PLD: packer, síntese SOP, JEDEC, timing Verilog e simulação SPICE (fr4lane-pld)
  cache.py        reaproveitamento do placement entre rodadas
  progress.py     linhas de progresso no terminal e no editor
  fpedit.py       editor de floorplan: servidor HTTP local e validação
  fpedit.html     a página do editor (sem dependências externas)
  lib/            famílias de células: cmos, rtl, relay, dtl, cdl, ctl, tube e footprints.json
examples/         counter4.v; tanque/ (máquina de estados); demo/ (macros e floorplan); sap1/ (computador 6 placas); serv/ (processador RISC-V RV32I)
docs/cellsim/     netlists (.cir), dados (.csv), gráficos (.png) e relatórios da simulação analógica (cmos, rtl, relay, dtl, cdl, ctl, tube)
tests/            suíte pytest (veja Testes)
```

Os dados passam de uma etapa para outra assim: o Yosys devolve um netlist JSON de células; `netlist.py` o transforma num `Design` (instâncias lógicas e, para cada uma, os blocos e componentes da sua montagem); `place.py` (ou `hier.py`, com macros) produz um `Board` com footprints posicionados; `route.py` acrescenta trilhas e vias ao mesmo `Board`; `check.py` e `kicad.py` leem esse `Board`. O `Design` e o `Board` são guardados em `place_cache.pkl` para a rodada seguinte.

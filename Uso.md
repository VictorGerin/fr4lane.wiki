```sh
pcbflow --top counter4 --src examples/counter4.v --tb examples/tb_counter4.v   # família CMOS (padrão)
pcbflow --top counter4 --src examples/counter4.v --lib rtl                     # família RTL com BC548
pcbflow --top counter4 --src examples/counter4.v --lib relay --layers 2       # relés, placa de 2 camadas
pcbflow --top counter4 --src examples/counter4.v --synth-only                 # só síntese + contagem
pcbflow --top counter4 --src examples/counter4.v --place-only                 # síntese + placement, sem rotear
```

Com `--tb`, o testbench roda contra o netlist de portas e contra o de componentes; uma falha é reconhecida pelas marcas `[ERRO`, `ERROR`, `FAILED` ou `FALHOU` na saída (veja [Simulação](Como-funciona#simulação-em-nível-de-componente)).

`--lib` aceita o nome de uma família incluída (`cmos`, `rtl`, `relay`) ou a pasta de uma família própria (veja [Criar uma família nova](Bibliotecas-de-células#criar-uma-família-nova)). A rodada vai para `build/pcb/<top>_<família>[_2l]/` (veja [Saídas](Saídas-e-KiCad)).

## Projeto (`pcbflow.json`)

Num projeto com vários módulos, um `pcbflow.json` na raiz diz onde estão os fontes, os testbenches e os floorplans, e o comando fica só `pcbflow --top <módulo>`:

```json
{
  "src":       ["rtl/**/*.v"],
  "exclude":   ["rtl/**/sva/**"],
  "tb":        "sim/testbenches/tb_{top}.v",
  "floorplan": ["rtl/**/{top}.floorplan.json"],
  "out":       "build/pcb"
}
```

O pcbflow procura o `pcbflow.json` na pasta atual e nas de cima (ou em `--project`). `src` e `exclude` são globs a partir da raiz; `{top}` é trocado pelo nome do módulo. Só `src` é obrigatório. Sem `--src`, entram os fontes do projeto; sem `--tb`, o testbench do top, se existir (`--no-tb` desliga); sem `--floorplan`, o primeiro que casar (`--no-floorplan` desliga); sem `--out`, `<out>/<top>_<família>[_2l]/`. O log diz o testbench e o floorplan que vieram do projeto.

Opções úteis: `--effort` (esforço do placement), `--row-gap`/`--part-gap` (densidade, em mm), `--route-iter`, `--max-parts`, `--seed`, `--floorplan arquivo.json` (veja [Floorplan](Floorplan)), `--layers 2|4` (veja [Placa de 2 camadas](Placa-de-2-camadas)), `--synth-only`/`--place-only` (param depois da síntese ou do placement), `--density` (ocupação das fileiras fora das fences/regions, veja [Densidade](Floorplan#densidade)), `--flatten` e `--module-weight` (veja [Módulos na placa](Módulos-e-macros)), `--macro` (veja [Macros](Módulos-e-macros#macros-fluxo-hierárquico)), `--fresh` (veja abaixo).

**Placement reaproveitado.** Ao fim do placement o fluxo grava `place_cache.pkl` na pasta da rodada: o design sintetizado e dimensionado, a placa posicionada e as simulações que já rodaram. Na rodada seguinte (ex.: `pcbflow --place-only` e depois `pcbflow`), se nada que influencia esse resultado mudou, as etapas 0 a 3 são puladas e o fluxo vai direto ao roteamento: `[0-3/6] ... reaproveitados da rodada de <data>`. A impressão digital cobre o conteúdo dos fontes Verilog, os arquivos da família de células (e o `footprints.json`), o floorplan, as opções que mudam a placa (`--layers`, `--effort`, `--seed`, `--density`, `--row-gap`, `--part-gap`, `--module-weight`, `--flatten`, `--no-size`) e o código do pcbflow que roda até o placement; se algo mudou, o log diz o quê e o fluxo refaz tudo. Uma simulação que já rodou com o mesmo testbench não roda de novo. `--fresh` ignora o cache.

**Roteamento retomável.** Ao fim de cada iteração o roteador grava um ponto de controle (`route_state.pkl`: os caminhos de cada net e o histórico de disputa). Se a rodada for interrompida (Ctrl+C, o *Cancelar* do editor, queda), rodar de novo com as mesmas entradas reaproveita o placement e **continua da última iteração completa** (`retomado do ponto de controle: 3 iteração(ões) já feita(s)`), com o mesmo resultado de uma rodada sem interrupção. Com o roteamento já concluído (ex.: o DRC falhou depois), a rodada seguinte o reaproveita inteiro. O ponto de controle só vale para a mesma placa e a mesma versão do roteador; `--fresh` começa do zero. A retomada é entre iterações: uma iteração interrompida no meio é refeita.

**Progresso.** As etapas longas mostram o andamento: no terminal, uma linha reescrita no lugar; num arquivo ou pipe, uma linha a cada ~30 s. O anelamento do placement e cada iteração do roteamento têm porcentagem e estimativa do que falta (no roteamento, cada net pesa pelo tamanho, porque as maiores ficam por último); a síntese mostra o passo do Yosys (ex.: `passo 16/25: ABC`) e a simulação, a última linha do testbench. Cada etapa termina com o seu tempo (`etapa: 2 min 10 s`).

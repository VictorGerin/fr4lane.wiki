```sh
fr4lane-fpedit examples/demo/demo_top.floorplan.json           # abre um floorplan (criado ao salvar se não existir)
fr4lane-fpedit examples/demo/demo_top.floorplan.json --lib rtl # já com a família RTL no menu
fr4lane-fpedit                                                # sem arquivo: escolhe o top pelo Abrir…
```

Abre um servidor local (só em `127.0.0.1`; `--host`/`--port` mudam isso) e o navegador padrão com o arquivo carregado. Se ele não existir, o editor começa vazio e o cria ao salvar. O projeto é o do `fr4lane.json` acima do arquivo aberto (ou da pasta atual; `--project` escolhe outro): é nele que o editor procura fontes, testbenches e rodadas. Arraste as áreas para mover, os cantos para redimensionar; as setas movem 0,5 mm (Shift: 5 mm), Delete apaga, Ctrl+Z/Ctrl+Y desfazem/refazem e Ctrl+S salva. Os campos `_comment` do arquivo são preservados.

**Menu do fluxo.** A barra de cima roda o fluxo sem sair do navegador:

- **Abrir…** navega pelas pastas do projeto, mostra os `.v`/`.sv` e, ao escolher um arquivo, os módulos declarados nele; o escolhido vira o top. O floorplan fica em `<top>.floorplan.json` ao lado do fonte (ou o que o `floorplan` do `fr4lane.json` achar). Os botões passam ao fr4lane os fontes do projeto; um top fora deles entra junto. Sem `fr4lane.json`, entram os `.v`/`.sv` da pasta do top e das de baixo.
- **Família** e **Camadas** escolhem a rodada (`<out>/<top>_<família>[_2l]/`, `build/pcb` por padrão) que o editor desenha e que os botões geram.
- **Simulação** (marcada por padrão) roda o testbench do top (`tb` do `fr4lane.json`), se existir; desmarcada, o editor passa `--no-tb` e a etapa é pulada.
- **① Síntese** roda `fr4lane --synth-only`: mede os módulos e a grade de fileiras.
- **② Placement** roda `fr4lane --place-only`: síntese + placement com o floorplan, sem rotear. É o ciclo rápido para ajustar as áreas vendo os componentes no lugar.
- **③ Gerar PCB** roda o `fr4lane` completo: placa roteada e projeto KiCad; no fim, o link *report.md* abre o relatório.

Antes de rodar, o editor salva o floorplan. Ao lado do estado da execução, uma barra mostra a etapa em andamento, com porcentagem e estimativa quando a etapa as tem. Depois de um ② Placement, o ③ Gerar PCB reaproveita o placement se o floorplan e o resto não mudaram. O log aparece ao vivo no painel de baixo (clique para abrir), e uma execução por vez pode ser cancelada: o cancelamento derruba a árvore inteira de processos (`python`, `yosys`, `iverilog`, `vvp`), e ela também morre se o editor for fechado. O comando é montado pelo servidor a partir de listas fechadas (ação, família, camadas), nunca de texto vindo da página.

Para desenhar as fileiras, o placement e a capacidade de cada área, o editor lê o `placement.json` que toda rodada grava. A grade e o quanto cada módulo precisa vêm da síntese e não dependem do floorplan, então basta a ① Síntese para começar; o placement por baixo aparece depois da ② ou da ③ (veja a [imagem do editor](Exemplo-completo) no exemplo). Pelo terminal, dentro de `examples/demo`, o mesmo ciclo é:

```sh
fr4lane --top demo_top --lib rtl --synth-only               # síntese: mede os módulos
fr4lane-fpedit demo_top.floorplan.json                      # desenha vendo o tamanho mínimo
fr4lane --top demo_top --lib rtl --place-only               # placement com o floorplan, sem rotear
fr4lane --top demo_top --lib rtl                            # fluxo completo com o floorplan
```

As três rodadas gravam na mesma pasta, então cada um substitui o `placement.json` do anterior; a rodada só de síntese mostra fileiras e capacidade, sem o placement por baixo. O editor avisa quando um fonte Verilog mudou depois da rodada. A verificação usa as mesmas funções do fluxo: o que o editor aprova o `fr4lane` aceita. Sem rodada, ele só confere o formato.

## Conectores no editor

A seção **Conectores** do painel lista os conectores do floorplan e os automáticos, que aparecem tracejados no desenho com os rótulos de cada pino. Arraste um conector ao longo da borda para mudar o pino 1 (passos de 1,27 mm; as setas fazem o mesmo, Shift anda 2,54 mm); arrastar um automático o fixa no floorplan. **+ Conector** cria um novo, e o painel edita o nome, a borda, a posição e os pinos (separados por vírgula). A verificação usa as mesmas funções do fluxo (`connectors.py`): o que o editor desenha é onde o conector fica na placa.

## Macros no editor

A seção **Macros** do painel lista os tipos de módulo do projeto, com o número de instâncias. Marcar um tipo grava `"macros": [...]` no floorplan, e o fluxo passa a montar cada instância dele como macro (posicionada e roteada sozinha e copiada pronta na placa, veja [Macros](Módulos-e-macros#macros-fluxo-hierárquico)). Não é preciso passar `--macro`: os botões do menu usam o floorplan.

- **Tamanho:** o de um macro só existe depois que ele é montado. Depois de um ② Placement com o tipo marcado, o painel mostra o tamanho medido de cada molde; antes disso, o editor usa uma estimativa pela largura de fileira do módulo (≈ 1,25 vez a área das fileiras, mais a borda), marcada como *estimado* e com contorno tracejado no desenho.
- **Onde fica:** o desenho mostra cada macro do topo onde o fluxo o porá, com o canal de acesso aos pinos em volta (tracejado). O cálculo é a mesma função do `hier.py` (`macro_spots`), então a posição bate com a da placa: com uma fence com o caminho da instância, no canto superior esquerdo dela; sem isso, empacotado na área do módulo que o contém ou numa faixa abaixo das áreas declaradas.
- **Controlar a posição:** clique num macro no desenho, ou na instância em *Módulos do projeto* (marcada com a etiqueta *macro*), para criar uma fence do tamanho exato dele (macro + canal), no lugar onde ele está; depois arraste a fence. Com uma área de macro selecionada, o painel mostra o tamanho necessário e o botão **Ajustar ao macro**.
- **Verificação:** com macros, as fileiras e a capacidade são calculadas só para a lógica solta, com os macros como keepout, como no fluxo. Uma área pequena demais para o macro, macros que não cabem na área do módulo que os contém, ou um macro fora de uma placa de tamanho fixo viram erro. Uma área dentro de outro macro (ex.: a de um `adder` quando o `adder_16bit` que o contém também é macro) vira aviso, porque o fluxo a ignora.

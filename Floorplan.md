Por padrão o fr4lane decide sozinho onde cada módulo fica. Com `--floorplan arquivo.json` você fixa áreas em **coordenadas absolutas**, em mm, a partir do canto superior esquerdo da placa. Num projeto com `fr4lane.json`, o fluxo usa o floorplan que a chave `floorplan` achar para o top (veja [Projeto](Uso#projeto-fr4lanejson)); `--no-floorplan` desliga. Exemplo:

```json
{
  "board":   { "width": 230, "height": 150 },
  "modules": {
    "u_fa":   { "type": "fence",  "rect": [17, 5, 78, 42] },
    "u_mux4": { "type": "region", "rect": [101, 5, 88, 42] },
    "u_dff":  { "type": "guide",  "near": [150, 95] }
  },
  "keepouts": [
    { "name": "furo_fixacao", "rect": [120, 52, 10, 10], "what": ["place", "route"] },
    { "name": "area_livre",   "rect": [150, 52, 25, 20], "what": ["place"], "layers": ["F.Cu"] }
  ]
}
```

`rect` é `[x, y, largura, altura]`. `board` é opcional: sem ele, a placa cresce até caber tudo e conter as áreas.

| Tipo | Componentes do módulo | Componentes de outros módulos |
|---|---|---|
| `fence` | obrigatoriamente dentro | não entram |
| `region` | obrigatoriamente dentro | podem usar o espaço que sobrar |
| `guide` (`rect` ou `near`) | preferem ficar perto; cada bloco paga a distância até a área | — |

Keepouts: `"place"` proíbe componentes; `"route"` proíbe trilhas e vias nas camadas de `layers` (padrão: as duas). As regras de módulo valem só para o **posicionamento**, como nas ferramentas de chip: fios de outros módulos podem atravessar uma fence. Para impedir, use um keepout de roteamento.

Os módulos são caminhos de instância (`u_fa`, `u0.u2`), os mesmos da seção *Módulos* do `report.md`. Uma regra vale para os submódulos do caminho, e a mais específica prevalece.

**Fileiras.** Os componentes ficam em fileiras de uma grade fixa, e uma área de fence/region só usa as fileiras que couberem **inteiras** dentro dela. O passo da grade depende da família e do número de camadas: o RTL usa 13,05 mm em 4 camadas e 15,55 mm em 2. A seção *Floorplan* do `report.md` lista a área de lógica e a faixa de y de cada fileira, e mostra quanto de fileira cada área usa e oferece. Se uma área não comportar o módulo, o fluxo para antes do roteamento e diz quanto falta e onde ficam as fileiras próximas.

## Conectores

Por padrão as entradas ficam numa barra de pinos de 2,54 mm na borda esquerda (depois de VDD e GND) e as saídas na direita (antes de um GND), na ordem das portas do Verilog. `"connectors"` no floorplan escolhe a borda, a posição e a pinagem de cada barra:

```json
"connectors": [
  {"name": "J_A",   "side": "left",   "at": 30, "pins": ["VDD", "GND", "a[*]", "GND"]},
  {"name": "J_B",   "side": "top",              "pins": ["b[7:0]", "GND", "VDD"]},
  {"name": "J_S",   "side": "right",  "at": 40, "pins": ["s[*]", "GND"]},
  {"name": "J_CTL", "side": "bottom", "at": 40, "pins": ["ci", "co", "NC", "GND", "VDD"]}
]
```

- **`side`:** `left`, `right`, `top` ou `bottom`. Em cima e embaixo a barra fica deitada (o footprint da biblioteca girado 90°), e a lógica abre uma faixa para ela.
- **`at`:** posição do pino 1 em mm, medida da borda de cima da placa (conectores das laterais) ou da esquerda (em cima e embaixo). A posição não depende do tamanho da placa, e a distância até a borda é sempre a mesma (margem + 1,27 mm): o mesmo `at` em duas placas dá conectores alinhados. Sem `at`, o conector entra depois dos outros da mesma borda.
- **`pins`:** a ordem física dos pinos (até 40 por conector): uma porta (`ci`, `a[3]`), um barramento inteiro (`a[*]`, do bit 0 para cima), uma faixa na ordem escrita (`a[7:0]`), `VDD`, `GND` ou `NC` (pino sem ligação, para manter a pinagem de um conector padrão).
- **`type` (opcional):** o estilo físico do conector (padrão: `pin_header`):
  - `pin_header`: barra de pinos macho de 2,54 mm;
  - `card_edge`: dedos de ouro (*Gold Fingers*) chanfrados na borda da placa (estilo cartucho/ISA/PCI);
  - `pin_socket`: barra de soquetes fêmea de 2,54 mm;
  - `screw_terminal`: bloco de terminais com borne a parafuso (Phoenix MKDS 5,08 mm);
  - `idc_box_header`: conector IDC protegido com trava para cabo flat.
  
  Ao gerar um **Backplane** com `fr4lane-backplane`, o fluxo consulta o `type` de cada conector da filha e resolve automaticamente o conector fêmea receptor correspondente (ex: filha com `card_edge` ganha slot fêmea Card Edge no backplane; filha com `pin_header` ganha `pin_socket`).
- **O resto:** as portas que nenhum conector lista vão para os conectores automáticos (`IN` à esquerda, `OUT` à direita), que sempre levam VDD e GND junto.

O fluxo recusa porta inexistente, porta em dois conectores, conectores sobrepostos e conector fora de uma placa de tamanho fixo. Os pinos puxam a lógica ligada a eles no placement, então pôr cada barramento perto de quem o usa também encurta os fios.

**Alimentação pelo conector.** `VDD` e `GND` podem aparecer quantas vezes for preciso. Um pino de barra de 2,54 mm leva uns 2 a 3 A, e uma placa RTL grande consome mais que isso (cerca de 5 mA por porta com saída em 0): vários pinos dividem a corrente e a queda de tensão. Um `GND` entre grupos de sinais também dá à corrente de cada sinal um caminho de volta curto, o que reduz o acoplamento entre sinais vizinhos e a oscilação da referência quando muitas saídas comutam juntas, principalmente entre placas ligadas por cabo. Na placa de 4 camadas cada pino de VDD/GND liga direto ao plano pelo furo; na de 2 camadas, os das laterais vão direto aos troncos de alimentação e os de cima e de baixo o roteador liga ao trilho mais próximo.

**Placas por estágio.** Para dividir um circuito em placas ligadas por conectores (ex.: um processador, um estágio por placa), gere a primeira placa, fixe os conectores dela no editor (*Fixar* copia posição e pinagem para o floorplan) e use o mesmo `at` e a mesma ordem de sinais no conector correspondente da placa seguinte, na borda oposta. Com o tamanho da placa fixo (`"board"`), os conectores da direita e de baixo também ficam em posições absolutas.

## Densidade

**O tamanho da área é o controle.** Uma fence/region espalha o módulo por igual pela área toda: as fileiras recebem a mesma carga, e a sobra de cada fileira é repartida entre os blocos (os vãos viram canais para as trilhas verticais). A densidade da área é calculada, não digitada:

> densidade = o que o módulo precisa ÷ o que a área oferece (em mm de fileira)

Área maior = densidade menor = módulo mais espalhado; área menor = mais compacto (até ~90%, acima disso a verificação acusa que não cabe). O editor recalcula a densidade enquanto você arrasta ou redimensiona a área.

**Desacoplamento:** cada fileira livre (fora das áreas) leva um capacitor de desacoplamento (`decoupling.row` do `library.json`), mesmo quando uma fence/region a corta em vários trechos: o trilho de alimentação é o mesmo. Dentro de uma fence/region não há capacitor por padrão. `"decoupling": true` na área põe um no fim de cada trecho dela, e o espaço dele é reservado. No editor é a caixa *Desacoplamento* da área.

Ajuste avançado: `"density"` numa fence/region fixa uma densidade **acima** da calculada. O módulo então se agrupa até essa ocupação onde a fiação o puxa, deixando o resto da área livre, como o *target density* das ferramentas de chip (`global_placement -density` no OpenROAD). `"density": 1` reproduz o comportamento antigo: blocos encostados à esquerda e nas primeiras fileiras. O editor mostra quando uma área tem densidade fixa e oferece um botão para voltar a calculá-la.

Fora das fences/regions, os módulos sem área se agrupam a 80% das fileiras livres (`--density` muda isso; 1 = compacto). Sem floorplan, as regiões automáticas já saem justas (8% de folga), e a densidade só reparte essa folga dentro das fileiras.

No [`demo_top`](Exemplo-completo) em RTL (com o floorplan do exemplo), as duas formas saem 100% roteadas:

| | HPWL | Trilhas / vias |
|---|---:|---:|
| densidade calculada (padrão) | 15 019 mm | 5272 / 346 |
| `"density": 1` em todas as áreas e `--density 1` (comportamento antigo) | 14 072 mm | 5210 / 357 |

**Verificação.** O passo 5/6 confere por conta própria que todo componente de um módulo está na sua fence/region, que nenhum de fora invadiu uma fence e que nada caiu num keepout.

**No KiCad:** os keepouts viram *Rule Areas* (o DRC do KiCad passa a aplicá-los se você editar a placa). As áreas dos módulos são desenhadas em *User.Drawings*: fence com linha cheia, region tracejada, guide pontilhada (ou um círculo, para `near`).

## Furos de Fixação Mecânica (`mounting_holes`)

Para fixar a placa mecanicamente em espaçadores, chassis ou racks com parafusos, você pode declarar furos de fixação com coordenadas exatas em milímetros:

```json
"mounting_holes": [
  {"ref": "H1", "at": [5.0, 5.0], "size": "M3"},
  {"ref": "H2", "at": [95.0, 5.0], "size": "M3"},
  {"ref": "H3", "at": [5.0, 95.0], "size": "M3"},
  {"ref": "H4", "at": [95.0, 95.0], "size": "M3"}
]
```

- **`at`:** coordenadas `[x, y]` do centro do furo em mm;
- **`size`:** tamanho métrico do parafuso (`M2.5`, `M3` ou `M4`). O fr4lane calcula o diâmetro da broca (drill) e do anel de isolamento/terra automaticamente.

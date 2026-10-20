## As seis etapas

Cada rodada passa por seis etapas, que aparecem no log com o tempo de cada uma:

| Etapa | O que faz | Onde |
|---|---|---|
| **[0/6] Biblioteca** | lê a família de células, confere a consistência dos arquivos, simula cada montagem (`.sp`) contra a função declarada (`.lib`) e confere o drive em pior caso | `library.py`, `cellcheck.py`, `drive.py` |
| **[1/6] Síntese** | o Yosys sintetiza o Verilog e mapeia para as células da família (cada módulo à parte, para a hierarquia chegar à placa); o pcbflow expande cada célula nos seus componentes, troca as que estouram o fan-out por variantes mais fortes e põe árvores de buffers nas nets que ainda estouram | `synth.py`, `netlist.py`, `sizing.py`, `buffering.py` |
| **[2/6] Simulação** | roda o seu testbench duas vezes: contra o netlist de portas e contra o netlist de componentes (transistores, resistores, relés) | `__main__.py`, `netlist.py` |
| **[3/6] Placement** | arruma os componentes de cada célula num bloco, distribui os blocos em fileiras (respeitando o floorplan) e minimiza o comprimento de fio por anelamento simulado; com macros, monta e roteia cada bloco repetido à parte | `place.py`, `anneal.py`, `hier.py` |
| **[4/6] Roteamento** | liga VDD/GND aos planos e roteia os sinais numa grade de 0,5 mm, por negociação entre as nets | `route.py` |
| **[5/6] Verificação** | confere folgas, conectividade e as regras do floorplan sobre o cobre gerado, independentemente do roteador | `check.py` |
| **[6/6] KiCad** | escreve o projeto, a lista de materiais e o `report.md`; com o `kicad-cli` instalado, roda o DRC do KiCad | `kicad.py`, `drc.py` |

`--synth-only` para depois da etapa 2 e `--place-only` depois da 3. Com as mesmas entradas, uma nova rodada reaproveita o placement e retoma o roteamento de onde parou (veja abaixo).

## Como a placa é montada

### Simulação em nível de componente

O netlist de componentes (`<top>_switch.v`) é Verilog estrutural que o Icarus simula com o mesmo testbench do RTL:

- MOSFETs viram as primitivas `nmos`/`pmos`; um NPN saturado vira uma chave `nmos` entre coletor e emissor (e um PNP, `pmos`);
- resistores viram `rtran`, uma ligação resistiva: um transistor conduzindo vence o pull-up, como no circuito real;
- o contato de um relé vira duas chaves bidirecionais comandadas pela bobina (`tranif1` entre comum e NA, `tranif0` entre comum e NF). Como no relé real, só uma bobina em 1 puxa o contato: em X ou Z (no início da simulação, nada dirigindo) ele fica em repouso, o que também deixa o resultado igual em qualquer versão do Icarus. Uma entrada de bloco que passa por contato entra por um buffer, para o X de uma bobina ainda indefinida não voltar pelo contato até a fonte;
- capacitores e diodos (desacoplamento, supressão da bobina) não afetam a lógica e ficam de fora;
- cada saída de bloco tem um atraso de transporte de 10 ps; com atraso inercial, o Icarus prenderia glitches como X.

O pcbflow considera que o testbench falhou se a saída tiver `[ERRO`, `ERROR`, `FAILED` ou `FALHOU` (o `vvp` não devolve o código do `$finish`).

### Placement

Cada instância de célula vira um bloco desenhado conforme o `"layout"` do seu `.json` (ex.: resistores numa fileira, transistores na outra). Os blocos vão para fileiras de uma grade fixa, dentro da região do seu módulo ou da área do floorplan, e um anelamento simulado troca blocos de lugar ou leva um bloco para outra posição permitida, minimizando o comprimento de fio (HPWL), com uma força que mantém cada módulo agrupado (`--module-weight`). O anelamento roda compilado pelo numba (`anneal.py`) e é reprodutível: a mesma semente (`--seed`) dá o mesmo placement, com ou sem numba; `--effort` aumenta o número de passos.

Os conectores de 2,54 mm ficam nas bordas (entradas e alimentação à esquerda, saídas à direita). Cada fileira livre leva um capacitor de desacoplamento, e a placa tem um de bulk (veja [Densidade](Floorplan#densidade) para as áreas).

### Roteamento

O roteador (`route.py`) trabalha numa grade de 0,5 mm com duas camadas de sinal: F.Cu só com trilhas horizontais e B.Cu só com verticais, trocando de camada por via. Trilha de 0,25 mm, folga de 0,2 mm, via de 0,6/0,3 mm.

1. **Alimentação.** Na placa de 4 camadas, VDD e GND são planos internos: cada pad SMD de alimentação ganha uma via curta até o plano, e os pads com furo ligam-se a ele direto. Na de 2 camadas, veja [Placa de 2 camadas](Placa-de-2-camadas).
2. **Negociação (PathFinder).** Cada net é roteada com uma busca A* (compilada pelo numba) que pode, no início, passar por pontos já usados por outras. A cada iteração, o custo dos pontos disputados sobe (1,6× por iteração) e o histórico de disputa de cada ponto acumula (+0,4 por iteração em conflito), até nenhuma net dividir espaço com outra. O limite de pontos explorados por busca acompanha o tamanho da net (20 vezes a área do seu retângulo, entre 400 mil e 8 milhões); se mesmo assim ela não acha caminho, tenta de novo ignorando a disputa, para toda net participar da negociação.
3. **Teto adaptativo.** O custo de disputa tem teto de 300 vezes o custo de um passo: sem teto, a estimativa do A* deixa de orientar a busca e as nets que precisam contornar congestionamento estouram o limite. Quando a negociação estaciona (as nets em conflito param de cair por 4 iterações, tipicamente nets trocando de lugar sem nenhuma desistir), o teto sobe 3× (até 100 mil); se isso faz o número de conflitos disparar, ele volta um passo. O log mostra cada mudança (`negociação estacionada: teto ... sobe para 900`).
4. **Melhor iteração.** O roteador guarda a iteração com menos conflitos. Se a última for pior, a etapa seguinte parte da melhor.
5. **Passada final.** Ao fim das iterações (`--route-iter`, padrão 40), as nets ainda em conflito são arrancadas, e cada uma tenta de novo contra a placa já roteada, sem cruzar ninguém e com o limite de busca máximo.
6. **Arrancar e rerrotear.** Para cada net que ainda não passa, o roteador acha um caminho que cruza poucas outras, arranca essas, coloca a net e rerroteia as arrancadas. Uma arrancada que não volta limpa pode arrancar outras por sua vez, numa cadeia de até 5 níveis. Se a cadeia não fecha, tudo volta como estava: só fica a troca que diminui as pendências.
7. **Limpeza e pendências.** Vias de sinal com cobre numa camada só são removidas. O que não fechou vai para *Pendências* no `report.md`, marcado como bloqueio físico (sem caminho nem com a placa vazia, ex.: um pad cercado) ou falta de espaço (resolva com `--row-gap`, densidade ou floorplan).

Ao fim de cada iteração o estado vai para o ponto de controle (`route_state.pkl`), com a melhor iteração junto, e uma rodada interrompida continua de onde parou.

A busca A* e o anelamento são os laços pesados e rodam compilados pelo [numba](https://numba.pydata.org/), com a grade em arrays numpy: de 10 a 20 vezes mais rápido que em Python puro, com o mesmo resultado. Sem o numba, o log avisa (`busca A*: Python puro`). A primeira rodada depois de mudar esses arquivos compila as funções (alguns segundos); depois elas ficam em cache em `__pycache__`.

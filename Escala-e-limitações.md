## Escala (família CMOS)

Módulos de um processador RISC-V de 32 bits com pipeline de 5 estágios:

| Módulo | Transistores |
|---|---:|
| adder (4 bits) | 144 |
| adder_32bit | 1 254 |
| pipeline_controller | 184 |
| wb_stage | 384 |
| mem_stage | 3 134 |
| if_stage | 4 210 |
| id_stage | 6 950 |
| ALU | 7 176 |
| ex_stage | 11 984 |
| register_file | 51 372 |

O somador de 4 bits sai em poucos segundos; a ALU em RTL, com macros, em cerca de 17 min (veja o exemplo no início). Todos saem 100% roteados. O processador completo passaria de 80 mil transistores, e o banco de registradores sozinho responde por 60% disso. O caminho viável é fazer uma placa por estágio, ligadas por conectores, e trocar o banco de registradores por SRAM — arquitetura demonstrada com sucesso no [Processador SERV RISC-V](Processador-SERV-RISC-V).

## Limitações conhecidas

- **Sem análise de tempo:** o `.lib` não tem atrasos; a frequência máxima da placa não é calculada. A simulação de componentes confere a lógica, não o tempo.
- **Footprints aproximados:** a geometria vem do `footprints.json` e é fiel o bastante para o roteamento; antes de fabricar, confira ou use *Update Footprints from Library* no KiCad. O relé é genérico.
- **Fan-out:** só a família RTL tem modelo elétrico; nas outras vale o `max_fanout` de cada célula. As árvores de buffers são montadas antes do placement, pela ordem lógica das cargas (módulo e instância), não pela posição delas na placa.
- **Macros:** só em placas de 4 camadas, e os pinos são escolhidos olhando só para dentro do macro.
- **Tamanho:** placas com dezenas de milhares de componentes levam horas para rotear; o `--max-parts` (padrão 20 000) para o fluxo antes do placement acima disso.
- **Editor:** o menu do fpedit lista só as famílias incluídas no fr4lane; uma família própria roda pela linha de comando.
- **Conectores e Backplanes:** suporta barras de pinos (`pin_header`), soquetes (`pin_socket`), bornes de parafuso (`screw_terminal`), IDC com trava (`idc_box_header`) e dedos de ouro (`card_edge`, até 120 pinos). Para sistemas modulares multi-placa, utilize o [Gerador de Backplanes](Gerador-de-Backplanes).

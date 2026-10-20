A hierarquia do Verilog é mantida até a placa:

- **Síntese:** o Yosys mapeia cada módulo separadamente e só achata o netlist no fim, de modo que cada célula sabe de que instância veio (`u_fa`, `u0.u2`…). O preço é que o ABC não otimiza através das fronteiras dos módulos; `--flatten` volta ao mapeamento achatado, que às vezes economiza células mas perde os módulos.
- **Floorplan:** cada módulo instanciado no topo ganha uma região retangular própria, e os blocos só se movem dentro dela. Submódulos dentro de uma região ficam juntos por uma força de agrupamento (`--module-weight`, padrão 2; 0 desliga).
- **KiCad:** grupos aninhados (módulo > submódulo > célula), um contorno tracejado com o nome do módulo na camada *User.Drawings* e a propriedade `Module` em cada componente.
- **Referências** numeradas por módulo: cada módulo tem uma faixa contínua (`u_and: Q1–Q4, R1–R7`), listada no `report.md`.

Para ver cada módulo isolado na placa, instancie-os num topo sem fios em comum (ex.: o [`demo_top`](Exemplo-completo), que junta um somador, um contador e um registrador).

## Macros (fluxo hierárquico)

Para circuitos grandes, módulos podem ser implementados à parte e copiados, no padrão da indústria: **o topo decide onde cada bloco fica (top-down) e cada bloco é feito de baixo para cima (bottom-up)**.

```sh
pcbflow --top adder_32bit --lib rtl --macro adder --macro adder_16bit
```

ou, no floorplan, `"macros": ["adder", "adder_16bit"]`. Um macro é um **tipo** de módulo (o nome do Verilog):

1. **Moldes:** as instâncias do tipo com a mesma estrutura (mesmas portas ligadas do mesmo jeito) compartilham um molde; uma instância diferente (ex.: o sizing trocou uma célula dela) ganha molde próprio. Cada molde é posicionado e roteado **uma vez**, sozinho, num retângulo com margem de 1,5 mm.
2. **Pinos:** cada net que sai do macro ganha um pino na borda: o lado mais perto dos terminais da net e, nele, o ponto livre mais perto (F.Cu nas laterais, B.Cu em cima e embaixo; pinos a 1 mm um do outro).
3. **Hierarquia e paralelismo:** um macro pode conter outros (o `adder_16bit` acima é feito de 4 `adder` prontos); os moldes do mesmo nível rodam em processos separados, em paralelo.
4. **Montagem:** cada instância recebe uma cópia do seu molde (componentes, trilhas e vias, com nets e instâncias renomeadas), num retângulo reservado com um canal livre de 1,5 mm em volta para chegar aos pinos. O resto do circuito ("cola") é posicionado normalmente, puxado pelos pinos dos macros, e o roteamento de cima só liga os pinos e os pads da cola: muito menos nets e buscas menores.
5. **Onde fica cada macro:** sem floorplan, os macros vão para o alto da placa, em prateleiras, e a cola vai para as fileiras de baixo. Com floorplan, uma fence/region com o caminho da instância (ex.: `add_comp_inst.main_adder`) diz onde ela fica (a área tem de comportar o macro mais o canal; o erro diz o tamanho necessário); sem isso, o macro vai para dentro da área do módulo que o contém (empacotado a partir do canto superior esquerdo) ou, se nenhum módulo acima dele tem área, para uma faixa abaixo das áreas declaradas. O log mostra o tamanho de cada molde para dimensionar as áreas.

Instâncias do mesmo tipo podem ganhar moldes diferentes: se uma instância `u_and2` alimenta 16 NOTs, o sizing a troca por `AND2_X2` e ela fica com molde próprio, maior. O cobre de um macro pronto é obstáculo para as rotas de fora (até da própria net, que só entra pelo pino), mas o espaço livre dentro dele continua disponível para elas.

A simulação de componentes, a verificação de conectividade e o DRC continuam sobre a placa inteira, então um erro de montagem aparece. O editor de floorplan escolhe os macros e mostra onde cada um fica (veja [Macros no editor](Editor-visual#macros-no-editor)). Limites: só placas de 4 camadas (VDD/GND nos planos internos); e os pinos são escolhidos só pelo lado de dentro do macro (o topo não opina).

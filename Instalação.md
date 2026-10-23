Pré-requisitos:

- Python ≥ 3.10;
- [Yosys](https://github.com/YosysHQ/yosys) e [Icarus Verilog](https://github.com/steveicarus/iverilog) no PATH;
- [KiCad](https://www.kicad.org/) 8 ou mais novo, para abrir o resultado e rodar o DRC (opcional para gerar a placa; testado com o 9 e o 10).

| Sistema | Yosys e Icarus Verilog |
|---|---|
| Windows (MSYS2) | `pacman -S mingw-w64-ucrt-x86_64-yosys mingw-w64-ucrt-x86_64-iverilog` |
| Debian / Ubuntu | `sudo apt install yosys iverilog` |
| macOS (Homebrew) | `brew install yosys icarus-verilog` |

```sh
git clone https://github.com/VictorGerin/fr4lane.git
cd fr4lane
pip install -e ".[fast]"        # editável; [fast] traz o numba, que compila o placement e o roteador
# ou, sem clonar:
pip install "fr4lane[fast] @ git+https://github.com/VictorGerin/fr4lane.git"
```

Sem o numba, o resultado é o mesmo, só que de 10 a 20 vezes mais devagar. A instalação cria os comandos: `fr4lane` (o fluxo principal), `fr4lane-backplane` (o [gerador de backplanes](Gerador-de-Backplanes)), `fr4lane-system` (a [verificação de sistemas](Verificacao-de-Sistemas)), `fr4lane-cellsim` (a [simulação analógica SPICE](Simulação-analógica-das-células)), `fr4lane-fpedit` (o [editor de floorplan](Editor-visual)) e `fr4lane-drc` (o [DRC do KiCad](Saídas-e-KiCad#como-revisar-no-kicad)); `python -m fr4lane` também funciona.

A suíte de testes passa inteira no Windows (Yosys 0.66, Icarus 13, KiCad 10) e no Linux (Debian 13: Yosys 0.52, Icarus 12, KiCad 9), incluindo os testes da página do editor no Chrome/Chromium e o DRC do KiCad.

## Docker

O `Dockerfile` monta o ambiente Linux de referência (Debian 13 com Yosys, Icarus Verilog, KiCad e Chromium) e roda os testes:

```sh
docker build -t fr4lane .
docker run --rm --shm-size=1g fr4lane                                        # a suíte de testes
docker run --rm -v "$PWD/meu_projeto:/proj" -w /proj fr4lane fr4lane --top meu_top   # um projeto seu
```

`--build-arg WITH_KICAD=0` deixa o KiCad de fora (imagem bem menor; o DRC fica pulado). Para rodar os testes contra o código da sua pasta, sem reconstruir a imagem: `docker run --rm -v "$PWD:/fr4lane" fr4lane`.

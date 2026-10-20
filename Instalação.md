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
git clone https://github.com/VictorGerin/pcbflow.git
cd pcbflow
pip install -e ".[fast]"        # editável; [fast] traz o numba, que compila o placement e o roteador
# ou, sem clonar:
pip install "pcbflow[fast] @ git+https://github.com/VictorGerin/pcbflow.git"
```

Sem o numba, o resultado é o mesmo, só que de 10 a 20 vezes mais devagar. A instalação cria três comandos: `pcbflow` (o fluxo), `pcbflow-fpedit` (o [editor de floorplan](Editor-visual)) e `pcbflow-drc` (o [DRC do KiCad](Saídas-e-KiCad#como-revisar-no-kicad)); `python -m pcbflow` também funciona.

A suíte de testes passa inteira no Windows (Yosys 0.66, Icarus 13, KiCad 10) e no Linux (Debian 13: Yosys 0.52, Icarus 12, KiCad 9), incluindo os testes da página do editor no Chrome/Chromium e o DRC do KiCad.

## Docker

O `Dockerfile` monta o ambiente Linux de referência (Debian 13 com Yosys, Icarus Verilog, KiCad e Chromium) e roda os testes:

```sh
docker build -t pcbflow .
docker run --rm --shm-size=1g pcbflow                                        # a suíte de testes
docker run --rm -v "$PWD/meu_projeto:/proj" -w /proj pcbflow pcbflow --top meu_top   # um projeto seu
```

`--build-arg WITH_KICAD=0` deixa o KiCad de fora (imagem bem menor; o DRC fica pulado). Para rodar os testes contra o código da sua pasta, sem reconstruir a imagem: `docker run --rm -v "$PWD:/pcbflow" pcbflow`.
